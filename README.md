<p align="center"><img src="assets/banner.png" alt="random-entry-benchmark" width="100%"></p>

<p align="center">
<a href="https://nautlabs.io"><img alt="nautlabs.io" src="https://img.shields.io/badge/nautlabs.io-E2B24C?style=flat-square"></a>
<a href="https://x.com/NautLabsiO"><img alt="@NautLabsiO" src="https://img.shields.io/badge/@NautLabsiO-000000?style=flat-square&logo=x"></a>
<a href="https://www.tradingview.com/script/kxzsL7If-nLabs-Random-Entry-Benchmark/"><img alt="TradingView" src="https://img.shields.io/badge/TradingView-open%20source-13213F?style=flat-square"></a>
<img alt="licence" src="https://img.shields.io/badge/licence-MPL--2.0-13213F?style=flat-square">
</p>

# nLabs Random Entry Benchmark (TradingView, Pine Script v6)

**How much of a strategy's result could luck produce on this chart?**

This indicator takes random trades on the chart you are looking at, with the same stop, target, time exit and cost you would use, many times over. Then it shows what luck alone does, so you can compare your own strategy with it.

It is also published as an open-source script on TradingView: [nLabs Random Entry Benchmark](https://www.tradingview.com/script/kxzsL7If-nLabs-Random-Entry-Benchmark/).

## How it works

- On every bar, each of the independent random runs (30 by default) may open a trade with the chance you set. Direction is random, or long only, or short only.
- Every trade has a stop and a target in ATR multiples, a time exit after a number of bars, and a cost in R. When one bar touches both the stop and the target, the stop counts first (the cautious reading).
- Results are in R (multiples of the risk), so symbols and timeframes compare cleanly.
- The table shows the random win rate, the break-even win rate for your stop and target, and the average R per trade of the worst 5 %, the middle and the best 5 % of the random runs.
- Type your own strategy's average R per trade and the table tells you what share of random runs it beats. **Below 95 %, luck alone can explain it on this chart.**

## How to use

1. In TradingView open the Pine Editor, paste `nLabs-Random-Entry-Benchmark.pine`, and add it to the chart.
2. Set the stop, target, time exit and cost to match the strategy you are checking.
3. Compare its average R per trade with the best 5 % of random runs.

Gold triangles mark the entries of random run 1, so you can see what random entries look like. The seed input repeats or varies the random draws.

For a full test on your own trade list (placebo, multiple testing, drawdown path) use [nulltest](https://github.com/nautlabsio/nulltest).

## Not advice

Results on past bars are hypothetical and do not predict future results. Nothing here is investment advice or a recommendation to buy or sell anything. Futures trading involves substantial risk of loss.

**CFTC Rule 4.41.** Hypothetical or simulated performance results have certain inherent limitations. Unlike an actual performance record, simulated results do not represent actual trading. Also, since the trades have not been executed, the results may have under- or over-compensated for the impact, if any, of certain market factors, such as lack of liquidity. Simulated trading programs in general are also subject to the fact that they are designed with the benefit of hindsight. No representation is being made that any account will or is likely to achieve profits or losses similar to those shown.

Mozilla Public License 2.0 · Naut Labs LLC · [nautlabs.io](https://nautlabs.io) · [@NautLabsiO](https://x.com/NautLabsiO) · [OKO terminal](https://okoterminal.com)
