# Ethereum Gas Tracker

![Ethereum Gas Tracker live app with gas price history, network statistics, fee calculator and hourly heatmap](assets/ethereum-gas-tracker-desktop.png)

[Ethereum Gas Tracker](https://logicencoder.com/ethereum-gas-tracker/) shows what an Ethereum transaction costs right now and whether it is a good moment to send it. Every new block (about every 12 seconds) updates three fee tiers, network load, a send recommendation, history charts, a fee calculator and gas alerts in the browser, without reloading the page. Eleven topic pages answer single questions such as today's fees or the best time to send, from the same live data.

## Tech stack

| Layer | Technologies |
|---|---|
| Pages | WordPress plugin in PHP; every page is rendered once an hour into a static HTML file, the live numbers then arrive over WebSocket |
| Interface | JavaScript, Tailwind CSS compiled into the plugin's own stylesheet, Chart.js 4.4 (jsDelivr) |
| 3D objects | three.js 0.187 bundled with esbuild, loaded only when its panel scrolls into view and only with WebGL |
| Data service | Python, FastAPI, WebSocket; reads every block from an Ethereum node over JSON-RPC (`eth_feeHistory`) |
| Storage | SQLite with 30 days of block history, older rows deleted every hour |
| Hosting | Two data servers behind one address; when one stops, the other takes over |

## Fee tiers

Three cards show the price per unit of gas in Gwei for the next block. All three start from the next block's base fee and differ in the tip: **Base Route** adds no tip, **Standard Way** adds the median tip paid in recent blocks, and **Faster Inclusion** adds the tip that three quarters of recent gas stayed at or below. Each card shows the tip, the expected wait in seconds and blocks, and the cost of a plain 21,000-gas ETH transfer in ETH and in US dollars at the current ether price.

## Network Statistics

**Network Statistics** shows transactions per minute over recent blocks, a network status (Low, Normal, High or Spike), the Standard Way trend, the last block number, average and current block size in gas, average and current block utilization, the **Inclusion Pressure Index** (IPI, 0-100) for competition for block space, a **Spike** score (0-100) for sudden changes, fee competition in Gwei and the share of blocks at least 45 % full. A small 3D glass beside **Current utilization** fills to the latest block's fullness; the number stays as text next to it.

<img src="assets/ethereum-gas-tracker-network-statistics.png" width="480" alt="Network Statistics panel with transactions per minute, status, block size, utilization, IPI and Spike score, and a 3D glass filled to the current utilization">

## Gas Intelligence Hub

The **Send recommendation** compares the Standard Way price with its 24-hour average. It says **Send Now** when the price is normal and calls it a good time when the price is at least 20 % below the average; it says **Wait** when the status is Spike (Spike score 70 or more) or High (IPI 70 or more, or a price more than 25 % above the average), and then names the cheapest hour of the last 24 hours. The card lists the current price, the 24-hour average and the difference in percent. **Insight** sums up the load in one line, **Network stress** shows the IPI on a 0-100 gauge, and **Best and worst time (24 h)** marks the cheapest and the most expensive moment of the last day on a 24-hour line.

![Ethereum Gas Tracker scrolled to the Gas Intelligence Hub with a Send Now recommendation and a 3D stress gauge, common transaction costs, and the Time Analysis tab with the best and worst hour and the hourly averages](assets/ethereum-gas-tracker-intelligence-and-hours.png)

## Gas Price History

The chart plots Base Route, Standard and Faster Inclusion over 1 hour, 3, 6, 12 or 24 hours, 3, 7 or 30 days. Average block utilization and the ether price can be added as lines; the legend shows the correlation between gas and the ether price for the chosen range. Four smoothing modes are available: **Raw**, **EMA (5)**, **Median (5)** and **Clamp 99%**, which caps every point at the range's 99th percentile so one extreme block does not flatten the rest of the line.

## Gas Heatmap

**Gas Heatmap** lays out the hourly average Standard Way price over the last seven days as a grid of dates by 24 hours, coloured from low to high, with the price range of the grid printed beside the scale. **Avg**, **Min** and **Max** switch the grid between the hourly average, minimum and maximum, so cheap and expensive hours of the day show up as columns.

## Fee Calculator and transaction costs

The **Fee Calculator** multiplies a gas limit by a gas price. The gas limit is typed in or taken from 18 presets, from ETH Transfer (21,000 gas) and Token Approve (46,000) through Swap (DEX) (180,000) and Liquidity Add (220,000) to Multi-Send (400,000). The price follows the live Base Route, Standard Way or Faster Inclusion tier, or a custom value, and the result is shown in ETH and in US dollars.

**Common Transaction Costs** prices the same 18 actions in all three tiers at once, in dollars and Gwei; six are shown and **Show all 18** opens the rest. A separate panel lists the Faster Inclusion price percentiles of the last day (P50 to P85).

## Gas Alerts

A visitor enters a threshold in Gwei and chooses whether to be alerted when gas goes over it or under it. The data service checks every alert against the Standard Way price on every block. The alert is kept for this browser and arrives while the tracker page is open, as a browser notification or, where the browser has none (Android Chrome), as a box on the page.

## Advanced Statistics

**Advanced Statistics** has three tabs over the last day. **Overview** gives the current, minimum, maximum, average and median price of each tier. **Detailed** gives the P10 and P90 of each tier, the current, minimum, maximum and average base fee, live transactions per minute and the data behind them (number of samples, update rate, range). **Time Analysis** names the best and the worst hour and lists the average price for each of the 24 hours.

![Ethereum Gas Tracker with all 18 transaction types priced in three tiers and the Detailed tab of Advanced Statistics with percentiles, base fee, throughput and data quality](assets/ethereum-gas-tracker-costs-and-statistics.png)

## Settings

**Settings** in the side panel are kept in the visitor's browser only. They set compact or large fee cards, 2, 3 or 5 decimals, local time or UTC, animations, 3D objects on or off, and the gas price in the browser tab title. They also set what the page starts with: chart range, smoothing, calculator tier, the chart lines shown, and which of the nine blocks (network stats, price chart, heat map, calculator, percentiles, alerts, intelligence hub, transaction costs, advanced statistics) appear at all.

![Settings window over the live app: fee cards, decimals, time zone, animations, 3D objects, chart range and smoothing, chart lines and the blocks shown](assets/ethereum-gas-tracker-settings.png)

## Topic pages

Eleven pages answer one question each and carry the live numbers of the tracker: [gas overview](https://logicencoder.com/ethereum-gas/), [gas fees today](https://logicencoder.com/ethereum-gas-fees-today/), [why fees are high](https://logicencoder.com/why-are-ethereum-gas-fees-high/), [best time to send](https://logicencoder.com/best-time-to-send-ethereum/), [gas calculator](https://logicencoder.com/ethereum-gas-calculator/), [transaction costs](https://logicencoder.com/ethereum-transaction-costs/), [swap gas fees](https://logicencoder.com/ethereum-swap-gas-fees/), [network load](https://logicencoder.com/ethereum-mempool-tracker/), [network status](https://logicencoder.com/ethereum-network-status/), [price history](https://logicencoder.com/ethereum-gas-price-history/) and [percentiles](https://logicencoder.com/ethereum-gas-percentiles/). The network load page draws the last 50 blocks as a 3D belt whose height and colour follow each block's fullness, and the best-time page draws the heat map as a 3D landscape of 7 days by 24 hours; a **3D** switch beside the heading returns to the flat chart.

### Best time to send

![Best Time to Send Ethereum page with a 3D landscape of gas prices over 7 days by 24 hours, the cheapest and the most expensive hour in a table, and the saving between them](assets/ethereum-gas-tracker-topic-best-time.png)

### Network load

![Ethereum Network Load page with a 3D belt of the last 50 blocks coloured by fullness, throughput and block figures and a network table](assets/ethereum-gas-tracker-topic-network-load.png)

### Price history

![Ethereum Gas Price History page with a 3D ridge of the hourly average over 7 days, averages from 1 hour to 30 days and a percentile table](assets/ethereum-gas-tracker-topic-price-history.png)

### Fees today

![Ethereum Gas Fees Today page with the 24 hours of the day as 3D columns on a ring, today compared with yesterday, 7 and 30 days](assets/ethereum-gas-tracker-topic-fees-today.png)

### Gas now

![Ethereum Gas Fees Now page with the three speeds, the chart of the last hour and a table of gas prices with the cost of a transfer](assets/ethereum-gas-tracker-topic-gas-now.png)

### Swap fees

![Ethereum Swap Gas Fees page with the cost of a DEX swap now against the low, the average and the high of the day, and a table by speed](assets/ethereum-gas-tracker-topic-swap-fees.png)

### Network status

![Ethereum Network Status page with bars for block fullness, fee pressure, price spike and busy blocks above a table that explains each value](assets/ethereum-gas-tracker-topic-network-status.png)

---

Private code: [ethereum-gas-tracker-plugin](https://github.com/logicencoder/ethereum-gas-tracker-plugin)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
