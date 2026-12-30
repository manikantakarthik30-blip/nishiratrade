<!--
  NISHIRA.TRADE
  Repository: https://github.com/manikantakarthik30-blip/nishiratrade
-->

<div align="center">

# 📈 NISHIRA.TRADE

### Practice the market. Risk nothing. Learn everything.

**A paper-trading and stock-market learning platform for exploring Indian and US markets with virtual funds.**

<br/>

<a href="https://nishiratrade.lovable.app">
  <img src="https://img.shields.io/badge/🚀_Launch_Live_App-Visit_NISHIRA.TRADE-2563EB?style=for-the-badge" alt="Launch live app"/>
</a>
<a href="https://github.com/manikantakarthik30-blip/nishiratrade">
  <img src="https://img.shields.io/badge/GitHub-Source_Code-181717?style=for-the-badge&logo=github" alt="Source code"/>
</a>

<br/><br/>

[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com/)
[![Paper Trading](https://img.shields.io/badge/Paper_Trading-Virtual_Funds-16A34A?style=flat-square)](https://github.com/manikantakarthik30-blip/nishiratrade)

</div>

---

## ✨ Project overview

Learning the stock market requires practice, but experimenting with real money creates unnecessary financial risk. **NISHIRA.TRADE** is a web-based paper-trading platform that lets users explore market movements, practise simulated trades and understand portfolio performance using virtual funds.

The application brings Indian and US market listings, simulated buy/sell workflows, portfolio tracking, stock charts, analysis tools and educational resources into one interface.

> **Project status:** Educational paper-trading application. Trades use virtual funds and are not executed on real exchanges. Market values may be simulated or delayed depending on configured data providers.

## 🖥️ Live application

<div align="center">

### Explore the published NISHIRA.TRADE application

<a href="https://nishiratrade.lovable.app">
  <img src="https://img.shields.io/badge/OPEN_NISHIRA.TRADE-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open NISHIRA.TRADE"/>
</a>

<br/>

[Open the application](https://nishiratrade.lovable.app) · [Browse the source code](https://github.com/manikantakarthik30-blip/nishiratrade) · [Watch the demo video](https://drive.google.com/file/d/1CcbkVPtMUrYavCagdpybM0e7MABV1ide/view?usp=drivesdk)

</div>

## 📸 Application preview

The following walkthrough follows the exact screen order in the supplied five-page NISHIRA.TRADE screenshot reference.

### 01 — Landing page, dashboard & markets

The landing page introduces the platform with the **“Trade Smart. Start Safe.”** message. The dashboard presents virtual INR/USD balances, portfolio value and performance charts. The markets screen lists Indian and US stocks with price movements, watchlist controls and Trade/Chart actions.

### 02 — Trading chart, stock analysis & portfolio

The chart workspace provides candlestick and volume visualisations, timeframe controls, indicators and market symbols. The Stock Analysis Lab provides an AI-assisted analysis workflow and report actions. The portfolio view displays holdings, allocation, profit/loss and buy/sell actions.

### 03 — Learning resources & documentation

The learning area organizes educational videos around candlestick patterns, options, support/resistance, technical analysis and indicators. The documentation area provides in-app guidance and Getting Started information.

### 04 — NISHIRA.AI assistant

The AI assistant offers an educational chat interface for questions about chart reading, candlestick patterns, RSI, MACD, Bollinger Bands and portfolio concepts. It is presented as a learning aid, not as a source of personalized buy/sell instructions.

### 05 — Leaderboard

The leaderboard provides Global, India and USA views for comparing paper-trading participants by rank, portfolio value and returns.

> **Screenshot asset note:** The five-page screenshot reference was used to document the exact application screens and their order. The PDF has not yet been committed as image assets in this repository, so this section currently describes the screenshots rather than rendering embedded images. Add the exported page images under `screenshots/` to display them directly here.

---

## 🚀 Key capabilities

| Module | Description |
|---|---|
| **Trading Dashboard** | Virtual INR/USD balances, portfolio summaries, performance charts and recent activity |
| **Markets** | Browse Indian and US instruments, search tickers, view price movements and manage watchlists |
| **Paper Trading** | Practise simulated buy and sell orders using virtual funds |
| **Portfolio** | Review holdings, allocation, position performance and trade history |
| **Charts** | Explore stock charts, candlesticks, volume and timeframe controls |
| **Stock Analysis Lab** | Run the application's stock-analysis workflow and access generated reports |
| **NISHIRA.AI** | Educational assistant for stock-market and technical-analysis concepts |
| **Learning Resources** | Curated educational videos and resources across topics and languages |
| **Leaderboard** | Compare listed paper-trading performance across Global, India and USA views |
| **Account Management** | Authentication, profile, settings, password recovery and security pages |

## 🧭 How the application is organized

```text
                         NISHIRA.TRADE
                              |
             +----------------+----------------+
             |                |                |
          Markets          Dashboard        Learning
             |                |                |
       Stock Discovery   Virtual Balances   Video Resources
             |                |                |
             +----------------+----------------+
                              |
                       Paper Trading
                              |
                 +------------+------------+
                 |            |            |
               Charts      Portfolio    Analysis Lab
                 |            |            |
                 +------------+------------+
                              |
                     NISHIRA.AI Assistant
                              |
                         Leaderboard
```

This diagram represents the application's main user-facing modules. It does not imply that paper orders are routed to a real exchange.

## 🛠️ Technology stack

| Area | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| Routing | TanStack Router and TanStack Start |
| Styling and UI | Tailwind CSS, shadcn/ui, Radix UI |
| Charts and visualisation | Lightweight Charts, Recharts |
| Animation | Framer Motion |
| Server state | TanStack Query |
| Authentication and database | Supabase |
| Market data integrations | Finnhub and Alpha Vantage (optional) |
| Data export | SheetJS, jsPDF, DOCX |

## ⚙️ Run locally

### Prerequisites

- Node.js (LTS recommended)
- npm
- A configured Supabase project for authentication and persisted user data

### 1. Clone the repository

```bash
git clone https://github.com/manikantakarthik30-blip/nishiratrade.git
cd nishiratrade
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a local `.env` file in the project root using `.env.example` as the reference.

| Variable | Purpose |
|---|---|
| `VITE_SUPABASE_URL` | Supabase project URL used by the client |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Supabase publishable key used by the client |
| `VITE_SUPABASE_PROJECT_ID` | Supabase project identifier |
| `SUPABASE_URL` | Server-side Supabase project URL |
| `SUPABASE_PUBLISHABLE_KEY` | Server-side Supabase publishable key |
| `SUPABASE_PROJECT_ID` | Server-side Supabase project identifier |
| `FINNHUB_API_KEY` | Optional Finnhub market-data integration |
| `ALPHA_VANTAGE_KEY` | Optional Alpha Vantage historical market-data integration |

Use your own Supabase project values. Keep private credentials out of source control and never commit your local `.env` file. The example file contains placeholders, not working credentials.

### 4. Start the development server

```bash
npm run dev
```

Open the local URL printed by Vite in your terminal.

### 5. Create a production build

```bash
npm run build
npm run preview
```

### Available scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run build:dev` | Create a development-mode build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## 🗺️ Application routes

| Route | Description | Access |
|---|---|---|
| `/` | Landing page | Public |
| `/auth` | Sign in and sign up | Public |
| `/forgot-password` | Password recovery | Public |
| `/reset-password` | Reset password | Public |
| `/dashboard` | Trading dashboard | Authentication required |
| `/markets` | Stock market listings | Authentication required |
| `/trade/:ticker` | Trade a selected ticker | Authentication required |
| `/portfolio` | Holdings and trade history | Authentication required |
| `/chart` | Stock charts | Application route |
| `/analysis` | Stock analysis workspace | Authentication required |
| `/learn` | Learning resources | Authentication required |
| `/leaderboard` | Performance leaderboard | Authentication required |
| `/profile` | User profile | Authentication required |
| `/settings` | Account settings | Authentication required |
| `/security` | Account security | Authentication required |
| `/docs` | Application documentation | Application route |

## 📁 Repository structure

```text
nishiratrade/
│
├── public/                 # Static assets
│
├── src/
│   ├── components/         # Reusable UI and chart components
│   ├── hooks/              # Shared React hooks
│   ├── integrations/       # Supabase client and generated types
│   ├── lib/                # Application logic and stock utilities
│   ├── routes/             # File-based application routes
│   └── utils/              # Export and utility functions
│
├── supabase/               # Supabase configuration and migrations
├── .env.example            # Environment variable template
├── package.json
└── README.md
```

## 📊 Market data & simulation

NISHIRA.TRADE is a **paper-trading application**, not a brokerage platform.

- Orders use virtual funds and do not execute on a real exchange.
- Displayed prices refresh according to the application's configured data workflow.
- Simulated values may be used when a live market-data provider is unavailable or not configured.
- Optional integrations support Finnhub and Alpha Vantage through environment variables.
- Data freshness and availability depend on provider access, API limits and configuration.

Do not interpret simulated prices, generated analysis or paper-trading returns as investment advice or guaranteed real-time exchange quotes.

## 🔮 Possible future improvements

- Add more verified market-data providers and clearer data freshness indicators.
- Expand historical backtesting and performance analytics.
- Add risk metrics and trade journaling.
- Improve automated testing for order calculations and portfolio updates.
- Add more structured learning paths and progress tracking.
- Strengthen observability, accessibility and responsive testing.

These are potential improvements, not claims that every item is currently implemented.

## 🤝 Contributing

Contributions, bug reports and improvement suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make focused changes and test them.
4. Open a pull request with a clear description and relevant screenshots.

## 📄 Important disclaimer

NISHIRA.TRADE is intended for educational paper-trading practice only. It does not place real buy or sell orders and is not connected to a brokerage account. Market data may be simulated or delayed. Generated analysis is informational and is not a substitute for independent research or professional financial advice.

## 🔗 Links

- **Live application:** https://nishiratrade.lovable.app
- **GitHub repository:** https://github.com/manikantakarthik30-blip/nishiratrade
- **Demo video:** https://drive.google.com/file/d/1CcbkVPtMUrYavCagdpybM0e7MABV1ide/view?usp=drivesdk

---

<div align="center">

### Practice the market. Risk nothing. Learn everything.

**NISHIRA.TRADE**

[Live Application](https://nishiratrade.lovable.app) · [GitHub Repository](https://github.com/manikantakarthik30-blip/nishiratrade)

</div>
