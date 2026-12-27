# Opto

Opto is a blockchain where computation happens off chain and only its result is checked on chain.

Someone computes a state change off-chain, by any means they like, and submits the result. The chain then answers one question: **is this change valid?** The answer comes from small, pure WASM functions called **validity predicates**, which are attached to the state itself.

This document specifies that execution model: what state looks like, how it changes, and how validity predicates decide which changes are allowed.

- [The model in one minute](#the-model-in-one-minute)
- [Objects](#objects)
- [State transitions](#state-transitions)
- [Validity predicates](#validity-predicates)
- [What makes a transition valid](#what-makes-a-transition-valid)
- [How predicates express common rules](#how-predicates-express-common-rules)
- [Applying transitions on chain](#applying-transitions-on-chain)
- [Standard predicates](#standard-predicates)
- [Writing a predicate](#writing-a-predicate)
- [The WASM interface](#the-wasm-interface)
- [Where to find it in the code](#where-to-find-it-in-the-code)

## The model in one minute

| Concept | What it is |
| --- | --- |
| **Object** | A unit of state: some data, the rules it must obey, and the condition for spending it. |
| **Predicate** | A pure function that looks at a proposed transition and returns `true` or `false`. |
| **Transition** | A proposal to consume some objects and create others. |
| **Environment** | Read-only facts about the current block, such as its number and time. |

Objects are never edited. A transition consumes existing objects and creates new ones, as in Bitcoin's UTXO model. It is accepted only if every predicate that applies to it returns `true`.

A contract in an account-based chain says *how* to compute the next state. A validity predicate only says *whether* a given next state is acceptable. That has three consequences:

- **Searching is free, checking is cheap.** Finding a good trade or route can take any amount of off-chain work in any language. The chain only checks the result.
- **Rules travel with the state.** An object carries its own predicates, so every transition that touches it must satisfy them, whoever wrote that transition.
- **Rules compose.** Each predicate checks one property. Independent predicates combine in one object, and independent objects combine in one transition.

## Objects

```rust
pub struct Object {
    pub policies: Vec<Predicate>, // what this object is
    pub unlock: Expression,       // who or what may consume it
    pub data: Vec<u8>,            // its contents
}

pub struct Predicate {
    pub id: PredicateId, // which installed WASM function to run
    pub params: Vec<u8>, // the configuration passed to it
}
```

- **Policies** define the object's type and invariants. *All* of them must hold. An object with the `COIN` policy is a coin because that policy enforces the rules of coins.
- **Unlock** is a boolean expression over predicates, built with `&`, `|` and `!`. It must be true for the object to be consumed.
- **Data** is opaque to the chain. Only the object's policies give it meaning. For a coin, it is the balance.

For example, 500 units of asset 1, owned by Alice:

```text
policies: [ COIN(1), NONCE(0x8f3a…) ]
unlock:   SR25519(alice)
data:     500
```

An object is identified by its digest, the BLAKE2b-256 hash of its SCALE encoding. Identical objects therefore share a digest, and the chain stores one copy with an instance count. Add a `NONCE` policy when two otherwise equal objects must stay distinct.

## State transitions

```rust
pub struct Transition {
    pub inputs: Vec<Digest>,     // consumed
    pub ephemerals: Vec<Object>, // exist only while the transition is evaluated
    pub outputs: Vec<Object>,    // created
}
```

- **Inputs** are live objects, referenced by digest. They are removed from the state.
- **Outputs** are new objects. They are added to the state.
- **Ephemerals** are never stored. They carry evidence that predicates need, such as signatures and hash preimages.

Transitions travel in this *compact* form. Before evaluation, the chain replaces each input digest with the full object to get the *expanded* form, `Transition<Expanded>`. That is the form predicates see.

## Validity predicates

A validity predicate is a function with this signature:

```rust
fn predicate(
    ctx: Context<'_, impl Environment>,
    transition: &Transition<Expanded>,
    params: &[u8],
) -> bool
```

It receives the *whole* transition, not only the object it is attached to. This is what lets a coin policy compare total inputs with total outputs, or an unlock demand a payment elsewhere in the same transition.

### Context: which question is being asked

The same predicate can be attached to many objects in different places. `Context` tells it which attachment is being evaluated:

| Field | Values | Meaning |
| --- | --- | --- |
| `ctx.location` | `Input`, `Ephemeral`, `Output` | Where the object is in the transition. |
| `ctx.role` | `Policy`, `Unlock` | Whether the predicate is one of the object's policies or part of its unlock. |
| `ctx.object` | `&Object` | The object that carries the predicate. |
| `ctx.env` | `Environment` | The block environment. |

A predicate usually means something different in each position, and should return `false` in positions it doesn't support. `SR25519` is a good example. As an unlock it asks "is there a signature from this key?". As a policy on an ephemeral object it asks "is this signature correct?". Anywhere else it is false.

### Properties of a predicate

- **Pure.** The result depends only on the context, transition, params and environment. A predicate has no storage, makes no external calls and keeps nothing between evaluations.
- **Deterministic.** Every node reaches the same answer. Off-chain code can evaluate the same predicates against the same environment and know the result before submitting.
- **Read-only.** A predicate can reject a transition. It can never change one.
- **Fail-closed.** Malformed params, undecodable data, a panic or a WASM trap all count as `false`.
- **Order-independent.** A predicate can't observe another predicate's result, so evaluation order never affects validity.
- **Immutable.** An installed predicate id always refers to the same code. An object's rules can't change after it is created.

### What a predicate can't see

- **The submitter.** The account that submits a transition pays for it, but gains no authority from that. Authorization must be part of the transition, normally as a signature in an ephemeral object. Anyone can therefore relay a transition signed by someone else.
- **The rest of the state.** Only objects included in the transition are visible. To depend on another object, a transition must include it.
- **Other transitions**, including those in the same batch.

### Policy or unlock?

|  | Policy | Unlock |
| --- | --- | --- |
| Answers | Is this object, and its use here, legitimate? | May this object be consumed now? |
| Combined with | AND over all policies | Any expression of `&`, `\|`, `!` |
| Checked on inputs | Yes | Yes |
| Checked on ephemerals | Yes | Yes |
| Checked on outputs | Yes | **No** |
| Typical use | Conservation, uniqueness, data format | Ownership, time locks, intents |

An output's unlock isn't evaluated because nobody is spending the object yet. Its predicates must still be installed, so an object can't be locked behind code that doesn't exist.

A stored object's policies are therefore checked **twice**: as an output when it is created, and as an input when it is consumed. Each check has its own job:

- **On the output**, establish the invariant. Is this object well formed, and is it a legal result of these inputs?
- **On the input**, constrain how the object may end. A policy that has nothing to add here returns `true`, because the object was already checked when it was created. A policy that must outlive the transition checks that its successor is among the outputs.

## What makes a transition valid

A transition `T` is valid in environment `env` when:

```text
for every object o in T.inputs and T.ephemerals:
    every policy of o is true, and
    the unlock expression of o is true

for every object o in T.outputs:
    every policy of o is true
```

If every predicate accepts, the transition is valid. A single rejection makes it invalid.

Unlock expressions follow ordinary boolean logic. They are stored in prefix order, so `a & (b | !c)` is `[And, a, Or, b, Not, c]`. `&` and `|` short-circuit, which is safe because predicates have no side effects.

```rust
// Alice can spend at any time. Bob can spend from block 1000.
let unlock = Expression::signature(&alice)
    | (Expression::signature(&bob) & AFTER_BLOCK.params(1000u32));
```

## How predicates express common rules

### Conservation: a policy that compares inputs with outputs

On every output, `COIN` sums all coins of the same asset on both sides and requires:

```text
sum(inputs) >= sum(outputs)
```

Splitting, merging and transferring coins need no dedicated logic. They are just transitions that satisfy this inequality. Destroying coins is allowed. Creating them is not, so coins enter the object system only when the chain [wraps an asset](#runtime-operations).

### Authorization: a question and its evidence

Ownership is an unlock that demands evidence, plus an ephemeral object that supplies it:

```text
inputs:     [ { COIN(1), data: 500, unlock: SR25519(alice) } ]     "show me Alice's signature"
ephemerals: [ { SR25519(alice), data: <signature> } ]              "here it is"
outputs:    [ { COIN(1), data: 500, unlock: SR25519(bob) } ]
```

The unlock only checks that a matching ephemeral exists. The ephemeral's own policy verifies the signature. One signature can therefore unlock any number of Alice's inputs and is verified once.

The signed message is the hash of all input digests followed by all output digests. It commits to the complete effect of the transition, so changing any input or output invalidates the signature. Ephemerals are excluded, which lets several parties sign the same transition independently.

`BLAKE2B_256` works the same way with a hash preimage in place of a signature.

### Intents: an unlock that describes an outcome

An unlock doesn't have to name an owner. It can describe what must be true of the transition that consumes the object. This NFT is for sale to anyone who pays Bob at least 350 units of asset 1:

```rust
let ask = ObjectsSetPattern::<Cold>::fuzzy().must_include(
    ObjectPattern::named("ask")
        .policies(COIN.with_params((..).equals(1u32)))
        .unlock(SR25519.with_params((..).equals(bob)))
        .data(DataPattern::new((..).greater_than_or_equals(350u64))),
);

let for_sale = Object {
    policies: nft.policies.clone(),
    unlock: OUTPUT.params(&ask).into(),
    data: nft.data.clone(),
};
```

Whoever builds a transition with a matching output may take the NFT. Bob doesn't need to be online or know the buyer, and there is no exchange contract. The payment and the NFT move in the same transition, so neither can happen without the other.

- `OUTPUT` matches a pattern against the outputs, `EPHEMERAL` against the ephemerals, and `TRANSITION` against the whole transition.
- A `fuzzy` pattern allows additional objects. An `exact` pattern doesn't.
- `Cold` patterns can be serialized, so they can be stored in params. `Hot` patterns are Rust closures, which solvers use off-chain to find intents worth fulfilling.

See [`examples/nft`](examples/nft) for a complete marketplace built this way.

### Continuity: a policy that requires a successor

`CONSTANT`, used as a policy, accepts an input only if the same object is also an output. The object can be used by any transition but never changed or removed. Any policy can use this technique to control how its object evolves.

### Global rules: intrinsic predicates

Some rules can't be decided from a single transition. Two standard policies are *intrinsic*: the predicate checks that the object is well formed, and the runtime enforces the global part.

- **`UNIQUE(tag)`**: at most one live object may carry a given tag. When a transition consumes the current holder, it can pass the tag to an output. This gives an object a stable identity while its contents change.
- **`RESERVE(terms)`**: an account can place a deposit to gain the exclusive right to consume the object for a limited time. Consuming the object returns the deposit. Letting the reservation expire forfeits it to the payee named in the terms.

## Applying transitions on chain

The `apply` extrinsic takes a list of compact transitions and processes them in order:

1. **Expand.** Load each input from the state and remove it. Fail if an input doesn't exist or is reserved by someone else.
2. **Instantiate.** Load the WASM code of every predicate in the transition. Fail if one isn't installed.
3. **Evaluate.** Check inputs, then ephemerals, then outputs. Stop at the first `false`.
4. **Commit.** Check size limits and `UNIQUE` tags, store the outputs and emit `StateTransitioned`.

The whole call is atomic. If any transition fails, none of them takes effect. Later transitions in a batch can consume outputs of earlier ones.

| Limit | Value |
| --- | --- |
| Encoded object | 512 KiB |
| Policies per object | 128 |
| Predicate code | 256 KiB |
| Predicate archive | 2.5 MiB |
| Block time and randomness history | 16,348 blocks |

### Runtime operations

These extrinsics are handled by the runtime itself and don't evaluate predicates:

| Extrinsic | Effect |
| --- | --- |
| `wrap` | Locks an asset in the system vault and creates a matching `COIN` object. |
| `unwrap` | Consumes a plain coin object owned by the caller and releases the asset. |
| `reserve` | Reserves an object that has a `RESERVE` policy. |
| `install` | Installs new predicates. |

## Standard predicates

These are installed at genesis, and their ids are constants in `stdpred::ids`. Ids up to 100,000 are reserved for the system.

| Id | Name | Use as | Params | True when |
| --- | --- | --- | --- | --- |
| 100 | `CONSTANT` | Unlock | `1` or `0` | The param is `1`. |
|  |  | Policy | any | Input: the same object is also an output. Elsewhere: always. |
| 101 | `NONCE` | Policy | 8 bytes | The nonce is correctly derived from the inputs and this output. |
| 102 | `UNIQUE` | Policy | 32-byte tag | The tag is well formed. The runtime enforces uniqueness. |
| 103 | `RESERVE` | Policy | `Reservation` | The terms meet the chain's minimum deposit and duration. |
| 201 | `SR25519` | Unlock | public key | An ephemeral answers for this key. |
|  |  | Ephemeral policy | public key | The data is this key's signature of the transition. |
| 202 | `BLAKE2B_256` | Unlock | hash | An ephemeral answers for this hash. |
|  |  | Ephemeral policy | hash | The data hashes to the param. |
| 300 | `OUTPUT` | Unlock | object set pattern | The outputs match. |
| 301 | `EPHEMERAL` | Unlock | object set pattern | The ephemerals match. |
| 302 | `TRANSITION` | Unlock | transition pattern | The transition matches. |
| 400 | `BEFORE_TIME` | Any | `Duration` since the Unix epoch | Block time is before the param. |
| 401 | `BEFORE_BLOCK` | Any | `u32` | Block number is below the param. |
| 402 | `AFTER_TIME` | Any | `Duration` since the Unix epoch | Block time is at or after the param. |
| 403 | `AFTER_BLOCK` | Any | `u32` | Block number is at or above the param. |
| 500 | `IPFS` | Policy | publisher, CID | Well formed. Metadata only. |
| 501 | `P2PTOPIC` | Policy | publisher, topic hash | Well formed. Metadata only. |
| 502 | `MULTIADDR` | Policy | 1 to 255 bytes | Well formed. Metadata only. |
| 503 | `MEMO` | Policy | 1 to 255 bytes | Well formed. Metadata only. |
| 504 | `APPID` | Policy | 1 to 32 bytes | Well formed. Metadata only. |
| 1000 | `COIN` | Policy | `u32` asset id | The balance is non-zero and no coins are created. |

`NONCE`, `UNIQUE`, `RESERVE` and `COIN` can't be used on ephemerals, and an object can carry each of them only once. The first three modify another policy, so none of them can be an object's only policy.

## Writing a predicate

Annotate a function with `#[predicate]` and choose an unused id above 100,000. This policy defines a counter that starts at zero and can only go up by one:

```rust
use {opto::*, scale::Decode};

#[predicate(id = 200100)]
pub fn counter(
    ctx: Context<'_, impl Environment>,
    transition: &Transition<Expanded>,
    params: &[u8],
) -> bool {
    // 1. Where may this predicate appear?
    ensure!(is_policy(&ctx));
    ensure!(!is_ephemeral(&ctx));
    ensure!(is_only_policy_of_this_type(&ctx));

    // 2. Is this object well formed? `params` is the counter's identity, and
    //    the UNIQUE policy guarantees that only one live object carries it.
    let Ok(id) = Digest::try_from(params) else {
        return false;
    };
    ensure!(uniqueness_equals(&ctx, &id));
    let Ok(value) = u64::decode(&mut ctx.object.data.as_slice()) else {
        return false;
    };

    // 3. An input was already checked when it was created as an output.
    if is_input(&ctx) {
        return true;
    }

    // 4. Is this output a legal successor of the inputs?
    let previous = transition.inputs.iter().find(|object| {
        object
            .policies
            .iter()
            .any(|p| p.id == ctx.predicate_id() && p.params == params)
    });

    match previous {
        None => value == 0,
        Some(object) => u64::decode(&mut object.data.as_slice())
            .is_ok_and(|n| n.checked_add(1) == Some(value)),
    }
}
```

These four steps suit most policies: restrict the position, validate the object, handle the input side, then check the output against the inputs.

The predicate says nothing about *who* may increment the counter, because that is the unlock's job. Step 3 also means the counter can be consumed without a successor and later started again from zero. To forbid that, make step 3 require an output with the same id.

### Checklist

- Reject every location and role you don't explicitly support.
- Return `false` for input you can't decode. Never assume params or data are well formed.
- Use checked or wider arithmetic. `COIN` adds `u64` balances as `u128`.
- Consider duplicates. Two outputs can carry the same policy, and each is evaluated separately.
- Decide whether the object may disappear. If not, enforce it on the input side.
- Don't try to identify the submitter. Require a signature through the unlock.

### Test it natively

Predicates are ordinary Rust functions, so you can test them without WASM or a chain. Enable the `test` feature of `opto`, and combine your predicate with the native standard library:

```rust
use opto::{eval::PredicateFunctor, stdpred, test::StaticEnvironment, *};

fn factory(
    p: &Predicate,
) -> Result<PredicateFunctor<StaticEnvironment>, stdpred::PredicateNotFound> {
    match p.id {
        PredicateId(200100) => Ok(Box::new(counter)),
        _ => stdpred::native_impl_factory(p),
    }
}

let env = StaticEnvironment::default();
let result = transition
    .instantiate(factory)
    .unwrap()
    .evaluate(&transition, &env);
```

`evaluate` returns `Ok(())` or an error that names the object, its location and the policy that rejected the transition. Solvers can use the same approach to check a transition before submitting it.

### Build and install

Call the builder from your crate's `build.rs`:

```rust
fn main() {
    opto::builder::build_in_release();
}
```

A release build compiles each predicate to its own WASM module and bundles them into `target/<package>.car`. Install a single `.wasm` file or a whole archive with `client.install(&signer, bytes)`.

## The WASM interface

`#[predicate]` generates this interface, so you only need it to write predicates in another language.

A module must export:

| Export | Signature | Purpose |
| --- | --- | --- |
| `memory` |  | The module's linear memory. |
| `_pred_id` | global | The address of the predicate id, a little-endian `u32`. |
| `_alloc` | `(size) -> ptr` | Allocates memory for the arguments. |
| `_dealloc` | `(ptr, size)` | Frees memory. |
| `_eval` | `(location, object_index, role, predicate_index, transition_ptr, transition_len, params_ptr, params_len) -> i32` | Returns `1` for true. Anything else is false. |

All arguments are `i32`.

- `location` is 0 for input, 1 for ephemeral and 2 for output.
- `role` is 0 for policy and 1 for unlock.
- `predicate_index` is the position in the policy list, or in the unlock expression's prefix order.
- The transition is passed as a SCALE-encoded `Transition<Expanded>`.

Every evaluation gets a fresh instance, so nothing carries over from one to the next.

A module may import these functions from `env`:

| Import | Result type | Returns |
| --- | --- | --- |
| `block_number()` | `i32` | The current block number. |
| `time_at(block)` | `i64` | The block's timestamp in milliseconds, or 0 if it isn't available. |
| `vrf_at(block)` | eight `i32` | The block's 32-byte random value, or zeros if it isn't available. |
| `history_len()` | `i32` | The number of past blocks with a stored time and random value. |
| `minimum_reservation_deposit()` | `i64` | The smallest deposit allowed in `RESERVE` terms. |
| `minimum_reservation_duration()` | `i64` | The shortest reservation allowed, in milliseconds. |
| `debug(ptr, len)` | none | Nothing. Logs a message in native builds. |

## Where to find it in the code

| Path | Contents |
| --- | --- |
| [`opto/core`](opto/core) | Objects, transitions, expressions, patterns and the evaluator. |
| [`opto/stdpred`](opto/stdpred) | The standard predicates. |
| [`opto/onchain`](opto/onchain) | The SDK for writing predicates: macros, helpers and the WASM builder. |
| [`opto/offchain`](opto/offchain) | The client SDK for building, signing and submitting transitions. |
| [`opto/chain/runtime`](opto/chain/runtime) | The runtime: `apply`, object storage and the WASM virtual machine. |
| [`examples`](examples) | A coin transfer and an NFT marketplace based on intents. |

## License

[MIT](LICENSE)
