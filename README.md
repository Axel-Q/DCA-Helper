# DCA-Helper

**English** | [中文](README.zh-CN.md)

A single-file, browser-only tracker for crypto dollar-cost averaging (DCA). Every buy is kept as its own batch, sells are matched against the cheapest batches first, and the page shows your average cost, P&L, trading fees and funding fees. It can import OKX bill exports (CSV) directly.

Everything runs in your browser. Data is saved in `localStorage`, and bill files are parsed on your computer and never uploaded.

> The interface is in Simplified Chinese. UI labels are quoted below in Chinese, with English in parentheses.

## Features

- **Batch ledger**: each buy keeps its own date, price, quantity and cost. Sells are matched lowest buy price first; if one batch isn't enough, the rest rolls over to the next cheapest one. Remaining quantity is tracked per batch. You can also take profit on one specific batch (止盈/减仓) or link an unlinked sell to a batch by hand (关联批次).
- **Holdings dashboard** (持仓): per coin, the quantity held, average cost of the batches still held, break-even price after realized profits, average buy price, and floating, realized and total P&L. The time-range filter (全部 / 近 1 年 / 近 6 个月 / 近 3 个月, i.e. all / 1 year / 6 months / 3 months) recalculates the summary and every per-coin number for the batches bought in that period. Fees and funding are summed by calendar month.
- **Buy-point chart**: every buy is drawn on the daily price line, and the dot's area shows the quantity. A grey ring marks the part of a batch already sold, sells appear as triangles, and dashed lines mark average cost, break-even and the current price. Drag across the chart to zoom into a date range (double-click to reset), or open it full screen (全屏查看).
- **Take-profit calculator** (止盈试算): a price ladder shows how much you would make by selling all profitable holdings at the current price, at +5 / +10 / +20 / +30 %, or back at your average cost. Enter a price and quantity to preview exactly which batches would be sold; they are highlighted on the chart. After you sell on the exchange, one click (已在交易所卖出，记录这笔) records the sell and updates those batches.
- **Fees and funding**: trading fees and perpetual-swap funding fees have separate tabs (手续费 / 资金费). Each has a monthly stacked chart, a table view and a per-instrument breakdown. Fee rebates from the funding bill are netted out.
- **OKX import**: import the unified trading account bill (统一交易账单) and, optionally, the funding account bill (资金账单). Spot BTC and ETH trades become batches and sells; fees and funding are summarized for every product, contracts included. Timestamps are converted from the bill's time zone to your local time.
- **Live prices** from public OKX, Binance and CoinGecko endpoints, refreshed every 60 seconds. You can also type a price in by hand.

## Getting started

There is nothing to install or build.

1. Clone the repo, or download just `index.html`.
2. Open `index.html` in a modern browser. Or serve the folder locally and open http://localhost:8000:

   ```bash
   python3 -m http.server 8000
   ```

3. Click **导入欧易账单 CSV** (Import OKX bill CSV) and select both bill files at once, or record buys and sells by hand on the **台账** (Ledger) tab.

An internet connection is needed to load React and Babel from the unpkg CDN and to fetch prices.

## Importing OKX bills

- Export the unified trading account bill as CSV. It is required and contains spot trades, trading fees and funding fees. The funding account bill is optional; it adds fee rebates.
- The importer reads the Chinese column headers (for example 账单类型, 交易品种). Exports with English headers are not supported yet.
- Importing replaces the ledger records inside the bill's time span and re-matches sells by the lowest-price-first rule. Manual records dated after the bill's last entry are kept.
- To import spot trades for other coins, edit `TRACK_COINS` near the top of the script in `index.html` (default `["BTC", "ETH"]`).

## How the numbers work

| Term | Meaning |
|---|---|
| Average cost (持仓均价) | Weighted average buy price of the batches still held |
| Break-even cost (摊薄成本) | (cost of holdings − realized P&L) ÷ quantity held |
| Average buy price (买入均价) | Weighted average price of all buys in the selected period |
| Unlinked sell (未关联) | The part of a sell with no earlier batch to match, such as coins deposited from elsewhere |

- Quantities are the filled amounts shown in the exchange's order history. Trading fees are tracked separately and are not included in average cost.
- Fees and funding charged in coins (coin-margined contracts) use the USD value reported in the bill at the time of the charge, treated as USDT.
- Time ranges follow calendar months: 近 3 个月 (last 3 months) runs from the 1st of the month two months ago to today.

## Privacy

- Data lives only in your browser's `localStorage`, stored separately for each browser and each address: opening the file directly and opening it through `localhost` give two separate data sets. 清空数据 (Clear data) deletes everything.
- Bill CSVs never leave your computer. The only network requests go to public market-data endpoints and the CDN.
- `.gitignore` excludes `*.csv`, so bill exports don't get committed by accident.

## Tech

A single `index.html`: React 18 and Babel standalone from unpkg, charts drawn as plain SVG, no backend.

## Disclaimer

This is a personal record-keeping tool, not financial advice. Figures computed from your exports can differ slightly from the exchange's own because of time zones and fee handling.
