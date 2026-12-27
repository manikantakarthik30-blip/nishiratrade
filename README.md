# NISHIRA.TRADE

**Practice the market. Risk nothing. Learn everything.**

NISHIRA.TRADE is a web-based paper-trading platform for practising stock-market decisions with virtual funds. It brings Indian and US market watchlists, simulated trading, portfolio tracking, charts, stock analysis, and learning resources into one responsive application.

<p align="center">
  <a href="https://nishiratrade.lovable.app">Live Application</a>
  ·
  <a href="https://github.com/manikantakarthik30-blip/nishiratrade">Source Code</a>
</p>

---

## Demo video

Watch the application walkthrough:

**[▶ Watch the NISHIRA.TRADE demo]https://drive.google.com/file/d/1CcbkVPtMUrYavCagdpybM0e7MABV1ide/view?usp=drivesdk)**

> Replace `https://drive.google.com/file/d/1CcbkVPtMUrYavCagdpybM0e7MABV1ide/view?usp=drivesdk` with your final video URL. If the video is hosted on YouTube, use its share URL. For a video uploaded to GitHub, use the uploaded asset URL.

---

## What the application includes

### 1. Landing page
- Product introduction and feature overview.
- Links to sign in or create an account.
- Responsive navigation and a space-inspired visual theme.
- Quick access to the learning section.

### 2. Authentication and account security
- Sign up and sign in using Supabase authentication.
- Password recovery and reset routes.
- Protected application pages that require an authenticated session.
- Profile, settings, and security pages.
- Session inactivity warning.

### 3. Trading dashboard
- Separate virtual INR and USD balances.
- Indian and US portfolio value and profit/loss summaries.
- Portfolio performance charts.
- Personal watchlist and recent trade information.
- Quick-trade access and portfolio export.

### 4. Markets
- Search stocks by company name or ticker.
- Browse Indian and US market instruments.
- Filter by market, top gainers, and top losers.
- View price movement and sparklines.
- Add or remove stocks from a personal watchlist.
- Open a stock chart or start a trade from a market listing.

### 5. Trade execution
- Buy and sell stocks using virtual funds.
- Select a stock and enter an order through the trade interface.
- Quick-trade access from supported screens.
- Holdings, balances, and trade records are reflected in the account.

### 6. Portfolio
- View current holdings and position-level performance.
- Review portfolio allocation and performance charts.
- Inspect trade history.
- Export portfolio and trade data.

### 7. Charts and stock analysis
- Dedicated chart page for supported symbols.
- Stock analysis workspace for Indian and US instruments.
- Generate analysis reports and export supported reports to PDF, DOCX, or spreadsheet formats.

### 8. Learning resources
- Curated stock-market learning videos.
- Learning content grouped by topic, language, and difficulty.
- Includes English, Hindi, and Telugu resources.

### 9. Leaderboard
- Compare paper-trading performance with other listed participants.

---

## Market data and simulation

NISHIRA.TRADE is a **paper-trading application**, not a brokerage platform. Orders use virtual funds and do not execute on a real exchange.

- The application refreshes displayed market prices periodically.
- Simulated price values are used as a fallback where a live provider is not configured or available.
- Optional market-data integrations are supported through Finnhub and Alpha Vantage environment variables.
- Availability and freshness of live data depend on provider access, API limits, and configuration.

Do not treat simulated prices, generated analysis, or paper-trading results as investment advice or real-time exchange quotes.

---

## Technology stack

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

---

## Run locally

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

### 5. Production build

```bash
npm run build
npm run preview
```

### Useful scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run build:dev` | Create a development-mode build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

---

## Application routes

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

---

## Project structure

```text
nishiratrade/
├── public/                 # Static assets
├── src/
│   ├── components/         # Reusable UI and chart components
│   ├── hooks/              # Shared React hooks
│   ├── integrations/       # Supabase client and generated types
│   ├── lib/                # Application logic and stock utilities
│   ├── routes/             # File-based application routes
│   └── utils/              # Export and utility functions
├── supabase/               # Supabase configuration and migrations
├── .env.example            # Environment variable template
├── package.json
└── README.md
```

---

## Important notes

- This project is intended for education and paper-trading practice.
- It does not place real buy or sell orders and is not connected to a brokerage account.
- Market prices may be simulated or delayed depending on configured data providers.
- Generated stock analysis is informational and should not be used as a substitute for independent research or professional financial advice.
- Never publish Supabase secrets, service-role keys, or other private credentials.

---

## Links

- **Live application:** https://nishiratrade.lovable.app
- **GitHub repository:** https://github.com/manikantakarthik30-blip/nishiratrade

---

## Author

**Manikanta Balaga**

Built as a paper-trading and stock-market learning project.

