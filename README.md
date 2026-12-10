# DutchClearingLaunch

DutchClearingLaunch is a Uniswap v4 hook that runs a descending-price launch as a floor on what the pool will sell the launched token at: the floor falls linearly from a start price to a floor price, and any buy that fills below it is reverted.

**Unaudited.** No third party has reviewed this code. This repository publishes no deployed address: the deterministic addresses in `hook.json` have no code at them, so you mine a salt and deploy your own copy.

- **Site:** https://dutch-clearing-launch.pages.dev
- **Catalogue:** https://hookforge.pages.dev
- **Contract:** [`src/hooks/DutchClearingLaunchHook.sol`](src/hooks/DutchClearingLaunchHook.sol)
- **Licence:** Apache-2.0

## What it does

| | |
| --- | --- |
| Callbacks | `afterInitialize`, `afterSwap` (2 of 14) |
| Address mask | `0x1040` (`AFTER_INITIALIZE` 1<<12, `AFTER_SWAP` 1<<6) |
| Pool fee | Untouched. It does not override the fee and works with any fee tier. |
| Funds | None held, none taken. No return-delta flags are set, so it never changes what a caller owes or receives. |
| Pools served | Any number. Each pool key is configured separately with its own schedule. |
| What it rejects | A buy of the launched token whose execution price (what the buyer paid per unit received, fee included) is below the current floor, while the schedule is active. Selling is never restricted. |
| Admin | None. No owner, no pause, no upgrade path. |

## What it does not do

- It does not move the pool price. The price is whatever `initialize` set and only swaps change it; the floor descends toward it, so buys are refused until the floor has fallen to the pool's price.
- It does not stop expensive buys. It prevents a fill below the floor, not above it.
- It does not rescue a launch with no buyers. The schedule runs out and the pool is an ordinary pool at whatever price it was initialized at.
- It does not restrict selling at any time, and restricts nothing once the schedule has expired.
- It does not use an oracle, hold funds or take a fee.
- It does not guard the other swap direction. `buyIsZeroForOne` says which direction buys the launched token; set it wrongly and the wrong side is guarded.

## How it works

A launch has to answer a question nobody can answer in advance: what is this worth. Fixed-price launches answer it by guessing, and are wrong in one of two expensive directions. Guess low and the entire mispricing is captured in the first block by whoever pays the most gas, which is the mechanism people call a snipe.

Guess high and nothing trades until the price falls, except that in an AMM the price only falls when somebody sells, so the first honest buyer eats the whole descent. A Dutch auction answers it by asking. Start above any plausible value and come down until somebody accepts; the clearing price is then discovered rather than declared, and the first buyer pays roughly what the marginal buyer thinks it is worth instead of a number in a config file.

The published way to put a Dutch auction on an AMM is a liquidity bootstrapping pool, which ramps the pool's weights so the quoted price drifts down on its own. That works and it needs a weighted pool, a weight schedule and a curve that is not the one v4 has. This does it with a constraint instead of a curve.

The pool is an ordinary v4 pool. The hook computes a floor price that decays from `startPriceX96` to `floorPriceX96` over `duration`, and rejects any swap that buys the launched token below it. Nothing forces the price down; the schedule simply refuses to sell cheaply yet.

The pool's price is whatever `initialize` set, and only swaps move it, so the floor falls toward the pool's price rather than the pool's price falling toward the floor. Buys are refused until the floor has come down to the price the pool is selling at, and the first buy that passes is the auction clearing. Later buys are still checked against the floor, which only ever falls. When the schedule expires it stops binding and the pool is a normal pool. Three properties fall out of doing it this way.

Sniping the first block is pointless, because the first block's floor is the start price and there is no discount to capture. Selling is never restricted, at any point in the schedule, so nobody can be trapped in a position by the launch mechanism. And the hook holds nothing, mints nothing and has no privileged role: it can refuse a swap and that is the whole of its power.

The decay is linear in time. A geometric schedule is the more common choice in Dutch auctions and would need either an exponential or a lookup table on-chain; linear is exact in integer arithmetic, and a launch that wants a steep early descent can express it by picking a shorter duration and a lower floor.

## Prior art

Liquidity bootstrapping pools (Balancer LBPs, and the Uni LBP and LBP Hook submissions for v4) run the descent through a weight schedule, which needs a weighted curve. Fair-launch and anti-snipe hooks address the same problem through fees or allowlists. Expressing the auction as a decaying floor price on an otherwise ordinary pool, so the curve is untouched and the constraint simply stops binding once demand arrives, is the contribution here.

## Where it does not help

It sets a floor on the execution price, so it cannot stop somebody buying at a price far above the floor: it prevents a cheap fill, not an expensive one. A launch with no buyers at any price simply runs the schedule out and becomes an ordinary pool at whatever price it was initialized at, because the floor only constrains buyers and never moves the pool price, which is the correct outcome but not a rescue. And because the floor binds only on buys of the launched token, a pool whose currencies are the other way round must be configured with `buyIsZeroForOne` set accordingly or the constraint will guard the wrong side.

## Using it

The constructor takes one argument, the chain's Uniswap v4 `PoolManager`. The address must carry the `0x1040` permission bits, so it is deployed with a mined CREATE2 salt (`script/Deploy.s.sol` mines it and resolves the `PoolManager` from the chain id).

Uniswap v4 removed `hookData` from `initialize`, so per-pool parameters arrive out of band. Call `configure` for a pool key whose pool does not exist yet, then initialize. Once the pool exists the terms are final. Until then anyone can call `configure` again for the same key and replace them, so configure and initialize in one transaction (or read `configOf` right before you initialize).

```solidity
DutchClearingLaunchHook hook = new DutchClearingLaunchHook{salt: salt}(poolManager);

hook.configure(
    key,
    DutchClearingLaunchHook.Config({
        startPriceX96: uint160(4 << 96),                   // floor starts at 4 currency1 per currency0
        floorPriceX96: uint160(1 << 95),                   // and falls to 0.5
        startTime: uint64(block.timestamp + 10 minutes),
        duration: 1 hours,
        buyIsZeroForOne: false                             // currency0 is the launched token
    })
);

poolManager.initialize(key, startingSqrtPriceX96);
```

Read `currentFloorX96(id)`, `floorAt(id, timestamp)`, `scheduleActive(id)`, `cleared(id)` and `clearingPriceX96(id)` to follow the auction. `PoolConfigured` and `AuctionCleared` events are emitted.

### Parameters

| Parameter | Type | Units |
| --- | --- | --- |
| `startPriceX96` | `uint160` | Q96 price the buyer pays per unit received, in raw token units. `currency1` per `currency0` when `buyIsZeroForOne` is false, `currency0` per `currency1` when true. Fee included. |
| `floorPriceX96` | `uint160` | Same units. Must not exceed `startPriceX96`. |
| `startTime` | `uint64` | unix seconds, not before the block timestamp of `configure`. Before it the floor is `startPriceX96`. |
| `duration` | `uint32` | seconds, non-zero. The floor falls linearly from start to floor over it. |
| `buyIsZeroForOne` | `bool` | `true` if buying the launched token is a zero-for-one swap |

## What it reverts with

| Error | Meaning |
| --- | --- |
| `BelowFloor(uint256,uint256)` | The swap would buy below the price the schedule is currently asking. |
| `FloorAboveStart()` | The floor must not be above the start price; a schedule that ascends is not a Dutch auction. |
| `InvalidDuration()` | `duration` was zero, which would make the schedule a single instant. |
| `PoolAlreadyInitialized()` | The pool already exists, so its configuration is final. |
| `PoolNotConfigured()` | The pool was initialized without a configuration for this hook. |
| `StartInThePast()` | The schedule must begin at or after configuration; a descent that already happened is not a schedule. |

## The callbacks it claims

Uniswap v4 reads a hook's permissions from the low fourteen bits of its own address, which is why deploying one means mining a CREATE2 salt. This hook claims 2 of the fourteen:

- `afterInitialize`
- `afterSwap`

Mask: `0x1040`, so every deployment of this hook has an address ending in those bits.

## It says what it is, on-chain

Every hook in this family implements `IHookMetadata`: four view functions that let an indexer, a wallet, a router or an agent identify a hook from its address alone, with no registry in the loop.

```bash
cast call $HOOK "hookName()(string)"    # DutchClearingLaunch
cast call $HOOK "hookVersion()(string)" # 1.0.0
cast call $HOOK "specURI()(string)"     # the machine-readable manifest
cast call $HOOK "hookTags()(string[])"  # launch, auction, price-discovery, anti-snipe, oracle-free
```

The manifest this repository ships as [`hook.json`](hook.json) is what `specURI()` points at.

## Build and test

```bash
git clone --recurse-submodules https://github.com/nirholas/dutch-clearing-launch
cd dutch-clearing-launch
forge build
forge test
```

Solidity 0.8.26, EVM version `cancun` (Uniswap v4 requires transient storage). The tests were run with Foundry 1.10.1.

## Deploy

```bash
# Dry run: mines the salt and prints the address without sending anything.
forge script script/Deploy.s.sol --rpc-url $RPC_URL

# For real.
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast --verify
```

Needs `PRIVATE_KEY` in the environment and a funded deployer on the target chain. See [`docs/deploying.md`](docs/deploying.md).

## Status

**Unaudited.** The hook extends OpenZeppelin's `BaseHook` from the `uniswap-hooks` library and is tested against a real `PoolManager`. No third party has reviewed it. Read "where it does not help" above before putting money behind it.

Not affiliated with Uniswap Labs.

## FAQ

### What is the DutchClearingLaunch hook?

A Uniswap v4 hook (`DutchClearingLaunchHook`) that computes a floor price falling linearly from `startPriceX96` to `floorPriceX96` over `duration`, and reverts any buy of the launched token that fills below the current floor. The first buy that passes while the schedule is active is recorded as the clearing price.

### How does a Dutch auction work on a normal v4 pool?

The pool has no weight schedule and its curve is untouched. The hook only constrains what buyers may pay. The pool price is whatever `initialize` set, so buys are refused until the floor has fallen to it, and then trading proceeds normally.

### How is it different from a liquidity bootstrapping pool?

An LBP changes the pool's weights over time so the quoted price drifts down by itself and needs a weighted pool. Here the pool is an ordinary v4 pool and the descent is a constraint on buyers. See "Prior art" above.

### What price units does it use?

The price is what the buyer pays per unit received, as a Q96 ratio of raw token units, computed from the swap's final delta so it includes the pool fee. That is `currency1` per `currency0` when `buyIsZeroForOne` is false and `currency0` per `currency1` when true. A test pins the inverted direction.

### Does it restrict selling?

No. Only buys of the launched token are checked, and only while the schedule is active. After `startTime + duration` nothing is restricted.

### Can the schedule be changed after the pool exists?

No. `configure` reverts with `PoolAlreadyInitialized` once the pool exists. Before that it has no one-shot guard, so anyone can call it again for the same key and replace the terms. Configure and initialize in one transaction, or read `configOf` first. A key you do not want can be abandoned by choosing a different tick spacing, which is a different pool id.

### What if nobody buys?

The schedule runs out and the pool becomes an ordinary pool at whatever price it was initialized at. `cleared` stays false if no buy ever passed while the schedule was active.

### Which permission bits does it need?

`afterInitialize` and `afterSwap`: mask `0x1040`. The `PoolManager` rejects a pool whose hook address does not carry exactly those bits, which is why deployment mines a CREATE2 salt.

### Is it audited or deployed?

It is unaudited, and this repository lists no live deployment. Run `forge test` for the 13 tests (one is a fuzz test that no buy ever clears below the floor), then deploy with `script/Deploy.s.sol`, which takes only the `PoolManager` for the current chain. A local demo deployment script is in `script/DeployLocal.s.sol`.

<!-- three.ws:growth -->
## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/dutch-clearing-launch/issues) or [start a discussion](https://github.com/nirholas/dutch-clearing-launch/discussions)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
