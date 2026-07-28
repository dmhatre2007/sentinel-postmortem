# Sentinel — building, hedging, and honestly retiring a delta-neutral DeFi market-making system

A research post-mortem. I built an automated delta-neutral liquidity-provision
system — a concentrated-liquidity position on a DEX, hedged with a perpetual
short, run by a fail-closed execution layer. Then I did the part most people
skip: I tried to prove it *didn't* work. It didn't, for a structural reason no
engineering can fix, and this repo documents the build, the math, and the
conclusion.

**What's here:** the design and safety architecture, the first-principles math
([`docs/derivation.md`](docs/derivation.md)), the one piece of engineering worth
keeping (volatility-scaled rebalancing), and clearly-labeled illustrative
simulations of the mechanics on real public ETH price.

> **Compliance note.** Nothing in this repository discloses positions, sizes,
> capital, returns, wallet addresses, or live parameters. **Every figure and
> table is an ILLUSTRATIVE SIMULATION of the mechanics on real public ETH price —
> not the live system's logs.** The live operational data is retired with the
> system.

---

## Building the thing

The idea is textbook market-making. Provide liquidity to an automated market
maker in a tight price range and you earn trading fees. The catch is directional
risk: a liquidity position is really a moving bet on the asset. So you hedge it —
hold a short perpetual future sized to cancel the position's price exposure, and
keep that hedge current as the price moves.

I automated the whole loop with a safety-first execution layer: size caps, a
leverage circuit-breaker, reconciliation between intended and live position, a
cooldown, a kill switch, and a trade-only agent wallet that structurally
**cannot withdraw funds**. It was validated on testnet before a cent of real
money, and the liquidity leg stayed manual and hardware-signed throughout.

That part worked. The automation held delta-neutral through sharp moves,
unattended. The problem wasn't the engineering.

## The math that decides it

A liquidity position's **delta** — its sensitivity to price — turns out to equal
its current holding of the volatile asset. As the price rises, the position
automatically sheds the asset; as it falls, it accumulates. It is a mechanical
"sell as it rises, buy as it falls" agent.

The derivative of that behaviour is **gamma**, and here it is *negative*. Short
gamma means your delta always drifts *against* you between hedges. Every
rebalance trades in the losing direction — buy back after it rose, sell more
after it fell. Aggregated, that is a continuous cost proportional to **realized
variance** — the "trend tax," known in the literature as loss-versus-rebalancing
(LVR). The position earns only fees and funding to offset it. The consequence is
stark and unavoidable:

- **Choppy, range-bound markets:** fees outrun the tax → the book earns.
- **Trending, high-variance markets:** the tax dominates → the book bleeds.

Delta-hedging cancels the *direction* (delta). It does nothing about the
*curvature* (gamma). The trend tax is structural. That is the whole story.

The full first-principles derivation — position composition, delta, gamma, the
LVR rate, and the band design — is in
[`docs/derivation.md`](docs/derivation.md).

## The one piece of engineering worth keeping

Even granting the losing math, there's a genuinely useful design lesson in
*when* to rebalance. The naive rule — rebalance whenever net delta drifts past a
fixed threshold — fails, because volatility isn't constant. A fixed threshold is
far too tight in high-vol regimes (you churn, paying costs on moves that
immediately reverse) and too loose in calm ones (you carry stale risk).

The fix is a **volatility-scaled band**: the threshold widens when realized vol
rises and tightens when it falls, so the trigger rate stays sane across regimes.
On top of that: a **persistence filter** (ignore momentary wicks), a
**cooldown** (no oscillating around a moving price), and **partial restoration
to a small residual** rather than chasing exact neutrality you'll only have to
pay for again.

The figures below illustrate that machinery — simulated on real ETH price,
because the live logs are retired with the system.

### Fig 1 — Rebalance events on real ETH price

![Rebalance events on real ETH price — illustrative simulation, not live logs.](figures/fig1_rebalance_events.png)

*Illustrative simulation. Rebalances cluster where the price chops inside the
range and go quiet once a sustained move carries the position out of range.*

### Fig 2 — The band breathes with volatility

![The rebalancing band widens and tightens with realized volatility — illustrative simulation.](figures/fig2_vol_funding.png)

*Illustrative simulation. Top: realized volatility (real, from ETH price) and
the band width tracking it — wide in turbulence, tight in calm. Bottom:
funding-rate context (modeled/illustrative here; the live funding series was not
recoverable).*

### Fig 3 — Hedge quality

![Delta drift capped at the band and restored to a residual — illustrative simulation.](figures/fig3_hedge_quality.png)

*Illustrative simulation. Net delta (normalized to position risk) rides to the
vol-scaled band edge and is restored to a small residual — never to exact zero.
Overshoots past the band are the deliberate price of the persistence filter and
cooldown: you tolerate a little drift to avoid over-trading.*

## The honest conclusion

I could have levered it, cherry-picked a calm stretch, and posted a nice-looking
curve. Instead the rigorous read is: **no demonstrated durable edge.** It's a
short-volatility carry trade whose structural trend tax, in the regimes that
actually showed up, outweighed the fee-and-funding income. Hedging bought
delta-neutrality, not profitability.

So I'm retiring it and moving to the opposite side of the payoff: **systematic
macro trend-following**, which is *long* convexity and tends to do best
precisely in the trending, high-variance regimes that punish a short-gamma book.
Same research discipline — hypothesize, backtest, validate out-of-sample, deploy
small — pointed at a structure whose math isn't fighting me.

The most valuable output of a trading system isn't always a return. Sometimes
it's a clean proof of what *doesn't* work, and the discipline to act on it.

---

## Appendix — simulation data

*All values normalized/unitless. Illustrative simulation on real public ETH
price, representative (non-live) band constants — not the live system's logs.
Abridged samples below; see the linked files.*

Sample of the rebalance event log
([full simulated table](data/rebalance_events.md)):

| # | day (illustrative) | trigger value (\|net Δ\| / pos. risk) | band width τ (% pos. risk) | realized vol σ̂ (%) |
|---|---|---|---|---|
| 1 | D+1 | 0.349 | 23.5% | 73% |
| 2 | D+2 | 0.667 | 28.1% | 88% |
| 3 | D+3 | 0.567 | 31.1% | 97% |
| 4 | D+21 | 0.185 | 18.3% | 57% |
| 5 | D+45 | 0.209 | 20.0% | 62% |
| 6 | D+47 | 0.201 | 20.0% | 63% |

Also: [vol + funding series (sample)](data/vol_funding_series.md) ·
[hedge quality — delta before/after (sample)](data/hedge_quality.md)

---

## Disclaimer

Experimental research system, documented including its failure. Not financial
advice. Figures and tables are simulations of the mechanics on real public ETH
price with representative (non-live) parameters — not records of live trading.
Nothing here discloses positions, sizes, capital, returns, or account details.
