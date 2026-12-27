# Basic CEX/DEX Comparator

DNX can cost one price on an exchange and another one on Uniswap, but the difference is worth something only for the amount you really want to trade. Basic CEX/DEX Comparator is a terminal program that shows live DNX trades from MEXC and Gate.io next to Uniswap V3 quotes for several amounts, with the gas of the swap counted in. On one screen you see where it is cheaper to buy or sell and whether anything is left after the costs.

## Tech stack

| Layer | Technologies |
|---|---|
| Application | Python, Colorama |
| Exchange data | MEXC, Gate.io, WebSocket |
| On-chain quotes | Web3.py, Uniswap V3 |
| Reference prices | Binance, Ethereum |
| Web view | Flask, HTML |

## Live exchange trades

The top of the screen follows the latest DNX/USDT trades from MEXC and Gate.io as they happen. Each has its time, so you see how fresh the price is. Another panel, which can be turned off, compares the two exchanges and shows the spread between them.

## Uniswap V3 quotes by size

For every amount there is a buy and a sell price from Uniswap V3, so you see how the price gets worse as the amount grows. Sizes can be set in DNX or in USD, and one key press cycles through four amount modes that combine both.

## Gas and best route

From the price of ETH and gas it works out what the swap would cost. A best-route panel highlights the direction with the largest gap after that cost, so you can tell a gap that only looks good from one that can be traded.

## Display options

The log, the quotes, the best route and the comparison of the exchanges can each be hidden, the time can be shortened and the amounts switched. So it can be a full screen of numbers or just a small ticker. The same comparison can be opened in a browser too.

## Scope and limits

The comparison covers the DNX pair on the supported exchanges and one Uniswap V3 pool. When one exchange does not answer, the other one and the Uniswap quotes keep working.

---

Private code: [basic-cex-dex-comparator](https://github.com/logicencoder/basic-cex-dex-comparator)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
