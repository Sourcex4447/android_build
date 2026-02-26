# Trading Platform Comparison

A detailed comparison of six trading/analytics platforms: **TrendSpider**, **MMT.gg**, **Insilico Terminal**, **Sandwich Trading**, **Velo**, and **Kiyotaka.ai**.

---

## Quick Summary

| Feature | TrendSpider | MMT.gg | Insilico Terminal | Sandwich Trading | Velo | Kiyotaka.ai |
|---|---|---|---|---|---|---|
| **Primary Focus** | Technical analysis & automation (stocks, ETFs, forex, crypto, futures) | Crypto order flow & liquidity analytics | Crypto trade execution | Crypto trade execution with algos | DeFi/PayFi ecosystem & cross-border payments | Crypto order flow analytics & scripting |
| **Asset Classes** | Stocks, ETFs, Forex, Crypto, Futures, Indices | Crypto only | Crypto only | Crypto only | Crypto, RWA, FX | Crypto, US Equities, FX, Metals, Prediction Markets |
| **Execution** | Via broker integration (SignalStack) | No (analytics only) | Yes (direct to exchange) | Yes (direct to exchange) | Yes (DEX & wallet) | No (analytics only, prediction market execution) |
| **Pricing** | From ~$82/mo | Free tier; Pro $29/mo | Free | Pay-per-order (0.01% per order) | Free (DEX/wallet) | Free (premium features available) |
| **Platform** | Web | Web | Desktop (Windows, Mac) | Desktop (Windows) | Web & Mobile | Web |
| **Best For** | Technical traders wanting automation & backtesting | Crypto order flow traders | Crypto scalpers & active traders | Institutional-style crypto execution | DeFi users, cross-border payments, RWA | Crypto order flow analysts & scripters |

---

## Detailed Breakdown

### 1. TrendSpider

**What it is:** An all-in-one technical analysis and automation platform for multi-asset traders.

**Key Strengths:**
- **Automated trendline & pattern detection** — recognizes 150+ candlestick patterns automatically
- **Multi-Timeframe Analysis (MTA)** — overlay higher-timeframe indicators on lower-timeframe charts
- **Strategy Backtester** — no-code backtesting across decades of historical data with stop-loss/trailing-stop support
- **Raindrop Charts** — proprietary chart type visualizing price + volume distribution within each candle
- **AI Sidekick** — ChatGPT-like assistant with access to real market data for chart analysis, news summarization, and scanning
- **AI Trading Bots** — automated strategy execution via SignalStack to brokers (E-Trade, Interactive Brokers, Robinhood, TradeStation, etc.)
- **Multi-Factor Alerts & Market Scanner** — customizable multi-criteria alerts and pattern scanning

**Pricing:**
- Starts at ~$82/month (substantial annual discount available)
- All plans include the same tools; higher tiers unlock more capacity
- 14-day paid trial available
- AI Sidekick: 25 free messages/month; paid plans for more

**Limitations:**
- Steep learning curve
- Max 100 alerts (vs. 1,000 on TradingView)
- No direct broker connection for execution (relies on SignalStack)
- Most expensive platform in this comparison

---

### 2. MMT.gg (Market Monkey Terminal)

**What it is:** A crypto-focused order flow and liquidity analytics terminal aggregating data across 20+ exchanges.

**Key Strengths:**
- **Liquidity Heatmaps** — full order book history on charts; spot spoofed walls in real time
- **Market & Volume Profile** — TPO charts, volume profile visible range, session-based volume analysis with tick-level precision
- **Footprint Charts** — cluster and profile footprint modes for granular order flow analysis
- **CVD (Cumulative Volume Delta)** — spot absorption and exhaustion divergences
- **Derivatives Data** — open interest, liquidations, funding rates
- **Trades Feed (Time & Sales)** — real-time raw market orders with configurable audio alerts proportional to trade size
- **Layout Hub** — 10 official presets plus community-shared layouts
- **Raw Data** — unadulterated exchange data, no interpolation

**Pricing:**
- **Free tier:** 4 widgets, 3 indicators/chart, limited timeframes — forever free
- **Pro:** $29/month or $348/year — unlimited widgets, indicators, timeframes, advanced heatmaps
- Annual plans payable in stablecoins (USDC/USDT)

**Limitations:**
- Analytics only — no trade execution
- Crypto only — no stocks/forex/commodities
- Custom scripting still under development

---

### 3. Insilico Terminal

**What it is:** A high-performance crypto trading terminal with both GUI and CLI interfaces, focused on execution quality.

**Key Strengths:**
- **Dual Interface (GUI + CLI)** — visual point-and-click plus command-line for speed
- **Advanced Order Types** — TWAP, Limit Chase, and other institutional-grade order types
- **Multi-Exchange Support** — Binance, Bybit, Coinbase, BitMEX, OKX, Bitget, BloFin (futures + spot)
- **Rich UI Components** — DOM, TradingView charts, orderbook, footprint, PnL cards, basket trading, news
- **Fat Finger Prevention** — safety setting to prevent oversized orders
- **$10B+ traded volume** — battle-tested infrastructure
- **Privacy-first** — no logging or storage of user data

**Pricing:**
- **Completely free** — monetized through exchange brokerage deals (comparable to referral structures)

**Limitations:**
- Desktop only (Windows, Mac)
- CLI doesn't yet support all terminal features
- Crypto only
- No built-in advanced analytics (heatmaps, footprint depth) compared to dedicated analytics platforms

---

### 4. Sandwich Trading

**What it is:** A professional-grade, direct-to-exchange crypto execution terminal with institutional-style algorithms.

**Key Strengths:**
- **Execution Algorithms** — Time Slice, POV (Percentage of Volume), Scale, Swarm, Iceberg, Limit Chase, Smart TWAP — run multiple simultaneously
- **Automation Station** — off-exchange conditional ordering with time/price-based triggers across multiple exchanges
- **Low Latency** — lightweight Windows app with direct exchange communication
- **Self-Custody API Keys** — encrypted and hardware-locked, with tagging/metadata
- **Portfolio Dashboard** — real-time metrics and customizable asset classifications
- **Multi-Screen & DMA Support** — professional multi-monitor setups
- **dYdX + CEX in one interface** — unique capability to trade decentralized and centralized exchanges together

**Pricing:**
- **No subscription** — pay 0.01% per order, billed monthly
- Costs scale with trading volume

**Limitations:**
- Windows only
- Limited charting/analytics compared to dedicated analytics platforms
- No built-in order flow visualization or heatmaps
- Pay-per-trade model can add up for high-frequency traders

---

### 5. Velo

**What it is:** A DeFi/PayFi ecosystem bridging TradFi and Web3, focused on cross-border payments, stablecoins, and decentralized trading.

**Key Strengths:**
- **Lightyear Trading Bot** — MT4, MT5, and TradingView integration for automated trading
- **Social Trading (SoFinX)** — copy-trading and strategy mirroring with profit-sharing
- **USDV Stablecoin** — pegged 1:1 with USDT, overcollateralized by VELO, digital gold, BlackRock's BUIDL, and tokenized Treasury Bills
- **Universe Hybrid Perp DEX** — multi-chain trading on Novachain, BNB Chain, and Solana
- **Orbit Plus Wallet** — self-custody with biometric authentication, cross-chain bridges
- **Real World Assets (RWA)** — tokenized vehicles, green energy assets, Treasury-as-a-Service
- **Partnerships** — Visa, Securitize, Solana Foundation, World Liberty Financial

**Pricing:**
- Free to use (DEX/wallet model — users pay gas fees and trading fees)

**Limitations:**
- More of an ecosystem/protocol than a standalone trading terminal
- Still in beta/development for many features (Orbit Plus Super App launching 2026)
- Complex multi-product offering can be confusing
- Less focused on pure trading analytics/charting

---

### 6. Kiyotaka.ai

**What it is:** A next-gen crypto analytics platform with proprietary scripting language (kScript), focused on high-resolution order flow data.

**Key Strengths:**
- **1-Second Resolution** — candlesticks and orderbook heatmaps at 1-second granularity
- **Footprint Charting Suite** — multiple visualization modes with integrated session profiles
- **Liquidation Heatmaps** — real-time visualization of every trader's liquidation levels (Hyperliquid)
- **kScript** — custom scripting language with access to raw orderbook data (2,000 levels deep), multi-symbol data, no timeout/calculation limits
- **kScreener** — fully programmable market screening powered by kScript
- **Suites** — pre-configured environments sharable by creators with curated scripts and setups
- **Multi-Asset** — crypto, US equities, metals, FX, and prediction markets in one view
- **Prediction Markets** — full trading stack for prediction markets (Polymarket) from visualization to execution
- **Performance** — ~3x more CPU-efficient after V2 rebuild

**Pricing:**
- **Free core platform**
- Premium features available (e.g., 5x more granularity — 100 price levels vs. 20, spoofing detection, enhanced liquidity breakdowns)
- Exact premium pricing not publicly listed

**Limitations:**
- Still in beta
- Premium pricing not transparent
- Primarily analytics — limited execution (prediction markets only)
- Newer platform with smaller community compared to established competitors

---

## Comparison by Use Case

| Use Case | Best Platform(s) |
|---|---|
| **Technical analysis & pattern recognition (multi-asset)** | TrendSpider |
| **Automated trading bots (stocks/ETFs)** | TrendSpider |
| **Crypto order flow analytics (free)** | Kiyotaka.ai |
| **Crypto order flow analytics (pro)** | MMT.gg, Kiyotaka.ai |
| **Crypto execution / scalping** | Insilico Terminal, Sandwich Trading |
| **Institutional-grade execution algorithms** | Sandwich Trading |
| **CLI-based speed trading** | Insilico Terminal |
| **DeFi / cross-border payments / RWA** | Velo |
| **Copy/social trading** | Velo (SoFinX) |
| **Custom scripting & indicators** | Kiyotaka.ai (kScript) |
| **Prediction markets** | Kiyotaka.ai |
| **Backtesting strategies** | TrendSpider |
| **Budget-conscious traders** | Insilico Terminal (free), Kiyotaka.ai (free), MMT.gg (free tier) |

---

## Pricing Summary

| Platform | Free Tier | Paid Plans |
|---|---|---|
| **TrendSpider** | No (paid trial only) | From ~$82/mo |
| **MMT.gg** | Yes (limited widgets/indicators) | $29/mo Pro |
| **Insilico Terminal** | Yes (full platform) | Free |
| **Sandwich Trading** | No | 0.01% per order |
| **Velo** | Yes (DEX/wallet) | Gas/trading fees only |
| **Kiyotaka.ai** | Yes (core features) | Premium available (pricing TBD) |

---

## Key Takeaways

1. **TrendSpider** is the only multi-asset platform here, best suited for traders who want automated technical analysis, backtesting, and AI-assisted scanning across stocks, ETFs, forex, and crypto. It's the most expensive but also the most feature-complete for traditional market traders.

2. **MMT.gg** and **Kiyotaka.ai** are direct competitors in the crypto order flow analytics space. MMT is more established with a clear pricing model; Kiyotaka offers a more powerful scripting language (kScript) and broader asset coverage but is still in beta.

3. **Insilico Terminal** and **Sandwich Trading** compete in crypto execution. Insilico is free and offers a unique CLI + GUI dual interface. Sandwich focuses on institutional-grade execution algorithms with a pay-per-trade model.

4. **Velo** is fundamentally different — it's a DeFi/PayFi ecosystem rather than a standalone trading terminal. Best for users interested in decentralized trading, stablecoins, RWA, and cross-border payments.

5. For **budget-conscious traders**, Insilico Terminal and Kiyotaka.ai offer the best value with fully free or mostly-free core platforms.

---

*Sources compiled February 2026.*
