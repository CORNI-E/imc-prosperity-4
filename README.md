# IMC Prosperity 4: algorithmic trading

Python trading algorithms written for [IMC Prosperity 4](https://prosperity.imc.com/), a global algorithmic trading
challenge on simulated markets (April 2026). Each algorithm receives the order book at every tick and returns orders,
subject to a position limit per product.

Team GSTD, four students, led by Edgar Cornillet.

## Results

| Round | Products | Submitted strategy | Result |
|---|---|---|---|
| 1 | 2 delta-one products | Market making + trend capture (V9d) | 100,994 XIRECs, 325th on the algorithmic leaderboard |
| 3 | 2 delta-one products, 10 call options | Market making + Black-Scholes pricing + trend capture (V9) | not recorded here |

After Round 2, the team stood **4th in France and 131st worldwide on the algorithmic leaderboard** (202,763 XIRECs), in a
competition of 18,803 teams. This is an interim standing, not the final ranking. The Round 2 code is not in this repository.

## Round 1: market making with conditional trend capture

Products: Intarian Pepper Root and Ash Coated Osmium (position limit 80 each).

- **Fair value:** exponential moving average (EMA) of the volume-weighted mid price, adjusted for order book imbalance.
- **Inventory:** a convex skew, `r * (1 + 2r²)` with `r = position / limit`, mild around zero and steep near the limit.
- **Quotes:** two price levels per side, with a spread that widens with volatility. Orders already in the book beyond
  the adjusted fair value are taken.
- **Trend capture (Pepper Root only):** the gap between a fast and a slow EMA shifts the fair value. The shift is scaled by
  `|trend| / volatility`, so it fades when the signal is weak relative to noise.

| Version | Change | Score on the test sample |
|---|---|---:|
| V1 | SMA trend following | 2,400 |
| V3 | Market making baseline | 4,883 |
| V9 | + trend bias ×3 | 5,775 |
| V9b | trend bias ×5, lighter skew | 7,664 |
| V9c | trend bias ×7, lighter skew | 9,202 |
| V9d | + confidence scaling (submitted) | 9,202 |

## Round 3: options

Products: Hydrogel Pack, Velvetfruit Extract, and ten call options on Velvetfruit Extract (strikes 4000 to 6500).

- **Implied volatility** is backed out by bisection from near-the-money options at every tick, then smoothed.
- **Options pricing:** Black-Scholes with that volatility at strikes 5000 and 5100; intrinsic value at 4000 and 4500, deep in the money.
  Strikes from 5200 up are not quoted, as they lost money or earned nothing in testing.
- **Passive quoting only:** taking liquidity on the underlying lost money to better-informed bots.
- **Trend capture** from Round 1 is reused on the two delta-one products.

| Version | Change | Score on the test sample |
|---|---|---:|
| V1 | Black-Scholes with a hardcoded 24% volatility | -18,626 |
| V2 | Implied volatility estimated at each tick | -1,495 |
| V3 | Liquidity taking disabled | +1,803 |
| V5 | Selective taking + delta hedging | -337 |
| V6 | Parameter tuning, strikes from 5200 up dropped | +1,819 |
| V8 | + trend capture on Hydrogel Pack | +1,657 |
| V9 | + trend capture on Velvetfruit Extract (submitted) | not recorded here |

## What we learned

- **A wrong volatility is expensive.** In V1 the hardcoded volatility was too low, so the algorithm sold options too cheaply.
  That accounted for about 8,900 of the loss.
- **Adverse selection matters more than spread.** In the Round 1 logs, trades against sudden price spikes lost 1.1 per trade
  on average, and only 33% were profitable. Disabling taking turned Round 3 positive.
- **More complex was not better.** Delta hedging with selective taking did worse than the simpler V3.

## Limitations

- Parameters were tuned on one short sample per round, so the test scores are in-sample. The size of the trend
  bias is the setting most exposed to overfitting.
- V9c and V9d score the same on that sample: it shows that confidence scaling costs nothing in a trending market,
  not that it protects in a choppy one.

## Repository

```
round1/submitted/   submitted algorithm (V9d)
round1/versions/    earlier versions
round3/submitted/   submitted algorithm (V9)
round3/versions/    earlier versions
analysis/           log analysis: spreads, drift, spike profitability, implied volatility
docs/               Round 1 strategy paper (PDF, English and French)
```

The algorithms run on the Prosperity platform or in a compatible backtester, which provides the `datamodel` module.
To analyse a simulation log: `python analysis/log_analysis.py <log_file.json>`.

## Author

Edgar Cornillet, MSc Data Science student at École Polytechnique and engineering student at Télécom SudParis
([LinkedIn](https://www.linkedin.com/in/edgar-cornillet-ba3a9b335)).
