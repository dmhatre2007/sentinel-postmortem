# First-principles derivation — delta, gamma, the trend tax, and the band design

> Standard results, written out from first principles for a concentrated-liquidity (CL) position of the Uniswap-v3
> type, hedged with a linear perpetual future. Notation: volatile asset ("ETH")
> priced at $P$ in numeraire ("USD"); position range $[P_a, P_b]$; liquidity
> parameter $L$.

## 1. What a concentrated-liquidity position holds

For $P \in [P_a, P_b]$, a CL position with liquidity $L$ holds

$$
x(P) = L\left(\frac{1}{\sqrt{P}} - \frac{1}{\sqrt{P_b}}\right)
\quad\text{ETH},\qquad
y(P) = L\left(\sqrt{P} - \sqrt{P_a}\right)
\quad\text{USD}.
$$

Below the range ($P \le P_a$) the position is all ETH; above it ($P \ge P_b$),
all USD. Its mark-to-market value inside the range is

$$
V(P) = x(P)\,P + y(P) = L\left(2\sqrt{P} - \frac{P}{\sqrt{P_b}} - \sqrt{P_a}\right).
$$

## 2. Delta: the position *is* its ETH holdings

$$
\Delta(P) \;=\; \frac{\partial V}{\partial P}
\;=\; L\left(\frac{1}{\sqrt{P}} - \frac{1}{\sqrt{P_b}}\right)
\;=\; x(P).
$$

The position's price sensitivity equals its current ETH balance. Because $x(P)$
falls as $P$ rises, the position mechanically sells into strength and buys into
weakness — a passive "sell as it rises, buy as it falls" agent.

## 3. Gamma: negative everywhere in range

$$
\Gamma(P) \;=\; \frac{\partial^2 V}{\partial P^2}
\;=\; -\frac{L}{2\,P^{3/2}} \;<\; 0 .
$$

The payoff $V(P)$ is concave. A CL position is structurally **short gamma** —
the discrete analogue of a short straddle struck across its own range.

## 4. The hedge removes delta, not curvature

Hedge with a perpetual short of size $h$: the perp is linear in $P$ (zero
gamma), so the hedged book has

$$
\Delta_{\text{book}} = x(P) - h, \qquad
\Gamma_{\text{book}} = -\frac{L}{2P^{3/2}} \;\;(\text{unchanged}).
$$

Setting $h = x(P_0)$ zeroes delta *at* $P_0$ only. As $P$ diffuses, delta
drifts by $\int \Gamma\, dP$ — always adversely, because $\Gamma < 0$. Each
rebalance locks in a loss of order

$$
\mathbb{E}[\text{cost per unit time}]
\;=\; \tfrac{1}{2}\,\sigma^2 P^2\,\lvert\Gamma\rvert
\;=\; \frac{L\,\sigma^{2}\sqrt{P}}{4},
$$

the instantaneous **loss-versus-rebalancing (LVR)** rate (Milionis, Moallemi,
Roughgarden & Zhang, 2022) — proportional to realized *variance*. This is the
trend tax. Income is fees on volume routed through the range plus net funding
received on the short. The book earns iff

$$
\text{fee rate} + \text{funding rate} \;>\; \frac{1}{2}\,\sigma^2 P^2\,\lvert\Gamma\rvert ,
$$

which holds in choppy, range-bound regimes and fails in trending,
high-variance ones. No hedging schedule changes this: delta-hedging removes
direction, and the tax is paid on curvature.

## 5. When to rebalance: the volatility-scaled band

Let $d(t) = \big(x(P_t) - h_t\big)/R$ be net delta normalized by a position-risk
scale $R$. Between hedges, $d$ diffuses at a local rate proportional to
$\sigma\,\lvert\Gamma\rvert P / R$. A fixed trigger threshold $\tau$ therefore
fires at a frequency $\propto (\sigma/\tau)^2$: quadratically more often in
high-vol regimes (churn, paying spread and fees on moves that revert) and
rarely in calm ones (stale risk).

Scaling the band with measured volatility,

$$
\tau(t) \;=\; \operatorname{clip}\big(k\,\hat{\sigma}(t),\; \tau_{\min},\; \tau_{\max}\big),
$$

makes the expected trigger rate approximately regime-independent: the hitting
time of a band $\tau \propto \sigma$ by a diffusion of scale $\sigma$ is
constant in $\sigma$. Hedging cost stays a bounded fraction of fee income by
choice of $k$.

Three refinements, each with one purpose:

- **Persistence filter** — require the breach to survive $N$ consecutive
  observations. Filters wicks: microstructure spikes that revert before a hedge
  could monetize them. Cost: tolerated overshoot past the band (visible in
  Fig 3).
- **Cooldown** — minimum spacing between rebalances, so the system cannot
  oscillate around a fast-moving price, paying costs on both sides.
- **Partial restoration** — restore $|d|$ to a residual $r_0 > 0$, not to zero.
  Drift from a small residual is symmetric; the last increment of neutrality is
  the most expensive per unit of risk removed and is immediately re-taxed.

## 6. Margin across the range, not at the spot

The short perp's P&L is linear in $P$; the LP leg's value is concave. Margin
adequacy checked only at the current price is a category error: maintenance
requirements peak toward the range edges, where the hedge is deepest in the
red while the LP leg has stopped compensating (it holds a single asset beyond
the boundary). The audit therefore sweeps the *entire* range $[P_a, P_b]$ (and
beyond, for gap risk) and sizes collateral to the worst point of the sweep —
which is how the original design's under-collateralization at the edges was
caught before it could matter.

## Reference

- J. Milionis, C. C. Moallemi, T. Roughgarden, A. L. Zhang,
  *Automated Market Making and Loss-Versus-Rebalancing*, 2022.
  arXiv:2208.06046.
