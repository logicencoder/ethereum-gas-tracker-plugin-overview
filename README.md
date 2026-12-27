# Ethereum Gas Tracker

![Ethereum Gas Tracker live app with gas price history, network statistics, fee calculator and hourly heatmap](assets/ethereum-gas-tracker-desktop.png)

Live: [logicencoder.com/ethereum-gas-tracker](https://logicencoder.com/ethereum-gas-tracker/)

Other gas trackers did not have everything I wanted, so I built my own. It was also my test bed for server-side rendering and search-engine optimisation.

Ethereum Gas Tracker tells you what a transaction costs right now and whether this is a good moment to send it. With every new block, about every 12 seconds, the page updates by itself: three fee levels, how busy the network is, a recommendation whether to send or wait, charts of the past, a calculator and alerts. Eleven more pages each answer one question, such as today's fees or the best time to send, from the same live data.

## Tech stack

| Layer | Technologies |
|---|---|
| Pages | WordPress plugin in PHP |
| Interface | JavaScript, Tailwind CSS, Chart.js |
| 3D objects | three.js, WebGL |
| Data service | Python, FastAPI, WebSocket, Ethereum node |
| Storage | SQLite |

## Fee tiers

Three cards say what one unit of gas will cost in Gwei in the next block. All start from the same base fee and differ only in the tip. **Base Route** adds none, **Standard Way** adds what was typical in recent blocks, and **Faster Inclusion** adds a tip that three quarters of the recent gas did not go over.

On each card you also see the tip, how long you will probably wait in seconds and blocks, and what a plain ETH transfer of 21,000 gas costs in ETH and in dollars at the current price of ether.

## Network Statistics

Why is it expensive just now? **Network Statistics** shows what is happening behind the price. There are the transactions per minute, the state of the network (Low, Normal, High or Spike), where the Standard Way price is going, the number of the last block, its size and how full it is, both now and on average, the competition in Gwei, and the share of blocks that are at least 45 % full.

Two numbers sum it up. The **Inclusion Pressure Index** (IPI, 0-100) says how hard others are pushing for a place in a block, and the **Spike** score (0-100) catches sudden changes. And because numbers alone are dry, a small 3D glass beside **Current utilization** fills up as much as the latest block is full. The number stays written next to it.

<img src="assets/ethereum-gas-tracker-network-statistics.png" width="480" alt="Network Statistics panel with transactions per minute, status, block size, utilization, IPI and Spike score, and a 3D glass filled to the current utilization">

## Gas Intelligence Hub

If you do not want to study charts, read the **Send recommendation**. It compares the Standard Way price with its average over 24 hours. **Send Now** means that the price is normal, and when it is at least 20 % below the average, it calls it a good time. **Wait** comes with a Spike (a score of 70 or more) or with High (IPI of 70 or more, or a price more than 25 % above the average), and then it also tells you which hour of the last 24 was the cheapest. You can see what it is based on: the current price, the average and the difference in percent.

Next to it, **Insight** says in one line how busy it is, **Network stress** shows the IPI on a gauge from 0 to 100, and **Best and worst time (24 h)** marks the cheapest and the most expensive moment of the last day.

![Ethereum Gas Tracker scrolled to the Gas Intelligence Hub with a Send Now recommendation and a 3D stress gauge, common transaction costs, and the Time Analysis tab with the best and worst hour and the hourly averages](assets/ethereum-gas-tracker-intelligence-and-hours.png)

## Gas Price History

The chart draws Base Route, Standard and Faster Inclusion over 1 hour, 3, 6, 12 or 24 hours, 3, 7 or 30 days. You can add how full the blocks were and the price of ether, and the legend tells you how much gas and ether moved together in that time.

One extreme block can spoil the whole chart, so there are four ways to smooth it: **Raw**, **EMA (5)**, **Median (5)** and **Clamp 99%**, which cuts every point at the 99th percentile of the range.

## Gas Heatmap

Is it cheaper at night? The **Gas Heatmap** shows it at one look. It is a grid of the last seven days by 24 hours, coloured from low to high by the average Standard Way price, with the range of prices beside the scale. Cheap and expensive hours stand out as columns. With **Avg**, **Min** and **Max** you choose whether you look at the average, the lowest or the highest price of each hour.

## Fee Calculator and transaction costs

In the **Fee Calculator** you put in how much gas you need and get the price in ETH and dollars. If you do not know how much gas it takes, choose one of 18 presets, from an ETH Transfer (21,000 gas) and Token Approve (46,000) through Swap (DEX) (180,000) and Liquidity Add (220,000) to Multi-Send (400,000). The price follows the live Base Route, Standard Way or Faster Inclusion, or you type your own.

**Common Transaction Costs** has the same 18 already worked out in all three speeds, in dollars and Gwei. You see six, and **Show all 18** opens the rest. Another panel shows the percentiles of the Faster Inclusion price over the last day (P50 to P85).

## Gas Alerts

You do not have to sit and wait for a good price. Write a limit in Gwei and choose whether you want to hear when gas goes over it or under it. The service compares it with the Standard Way price on every block. The alert belongs to your browser and comes while the page is open, as a browser notification, or as a box on the page where the browser has none (Android Chrome).

## Advanced Statistics

**Advanced Statistics** looks back over the last day in three tabs. **Overview** has the current, lowest, highest, average and median price of each speed. **Detailed** adds P10 and P90, the same figures for the base fee, live transactions per minute, and how good the data are: number of samples, how often they come and what they cover. **Time Analysis** names the best and the worst hour and gives the average price of all 24.

![Ethereum Gas Tracker with all 18 transaction types priced in three tiers and the Detailed tab of Advanced Statistics with percentiles, base fee, throughput and data quality](assets/ethereum-gas-tracker-costs-and-statistics.png)

## Settings

Everybody looks at it differently, so the page can be adjusted in **Settings**, and it is kept only in your browser. You set compact or large cards, 2, 3 or 5 decimals, local time or UTC, animations, 3D objects on or off, and whether the gas price is in the title of the browser tab. You also choose how the page starts: the range and smoothing of the chart, its lines, and the speed in the calculator. And you can hide what you do not need from the nine blocks: network stats, price chart, heat map, calculator, percentiles, alerts, intelligence hub, transaction costs and advanced statistics.

![Settings window over the live app: fee cards, decimals, time zone, animations, 3D objects, chart range and smoothing, chart lines and the blocks shown](assets/ethereum-gas-tracker-settings.png)

## Topic pages

Sometimes you have just one question and do not need the whole tracker. So there are eleven more pages, each with one answer from the same live numbers: [gas overview](https://logicencoder.com/ethereum-gas/), [gas fees today](https://logicencoder.com/ethereum-gas-fees-today/), [why fees are high](https://logicencoder.com/why-are-ethereum-gas-fees-high/), [best time to send](https://logicencoder.com/best-time-to-send-ethereum/), [gas calculator](https://logicencoder.com/ethereum-gas-calculator/), [transaction costs](https://logicencoder.com/ethereum-transaction-costs/), [swap gas fees](https://logicencoder.com/ethereum-swap-gas-fees/), [network load](https://logicencoder.com/ethereum-mempool-tracker/), [network status](https://logicencoder.com/ethereum-network-status/), [price history](https://logicencoder.com/ethereum-gas-price-history/) and [percentiles](https://logicencoder.com/ethereum-gas-percentiles/).

Some of them have their own 3D picture. The network load page draws the last 50 blocks as a belt, higher and in another colour the fuller they are, and the best-time page turns the heat map into a landscape of 7 days by 24 hours. If you prefer the flat chart, the **3D** switch beside the heading brings it back.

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
