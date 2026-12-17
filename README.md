<div align="center">

<h1>inkflow</h1>

<p>
  Personal finance and cash flow web application with a warm paper-and-ink ledger layout, custom SVG doodles, and client-side localStorage persistence.
</p>

<p>
  <a href="package.json"><img src="https://img.shields.io/badge/Version-1.0.0-1E1E24?style=flat-square" alt="Version 1.0.0" /></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-18.3-3B82F6?style=flat-square&logo=react&logoColor=white" alt="React 18.3" /></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5.8" /></a>
  <a href="https://tailwindcss.com/"><img src="https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 3.4" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-15803D?style=flat-square" alt="License MIT" /></a>
</p>

<p>
  <a href="#preview">Preview</a> &middot;
  <a href="#features">Features</a> &middot;
  <a href="#visual-system">Visual System</a> &middot;
  <a href="#tech-stack">Tech Stack</a> &middot;
  <a href="#quickstart">Quickstart</a> &middot;
  <a href="#project-structure">Project Structure</a> &middot;
  <a href="#license">License</a>
</p>

</div>

`inkflow` is a single-page personal bookkeeping application built with React, TypeScript, Vite, and Tailwind CSS. All balances, wallets, transactions, saving goals, and sticky notes run in the browser through `FinanceContext` and persist automatically in `localStorage` with no backend server required.

## Preview

### Editorial Dashboard (`/`)

![inkflow Dashboard Preview](docs/preview-dashboard.jpg)

### Wallets (`/wallet`)

![inkflow Wallet Preview](docs/preview-wallet.jpg)

### Saving Goals (`/savings`)

![inkflow Saving Goals Preview](docs/preview-savings.jpg)

## Features

- Reactive state management in `src/context/FinanceContext.tsx` backed by `localStorage`, supporting adding and deleting transactions, transferring funds between wallets, creating and topping up saving goals, editing sticky notes, and resetting demo data.
- High-contrast cash flow visualization in `CashFlowChart.tsx` built with Recharts (`4px` cobalt inflow line, `3.75px` tangerine outflow line, dashed net surplus reference, and top expense category breakdown).
- Searchable and filterable transaction ledger (`RecentTransactions.tsx`) paired with a quick-entry composer (`TransactionComposer.tsx`).
- Light (`Paper Cream`) and dark (`Charcoal Sketchbook`) theme switching handled by `src/hooks/useTheme.tsx`, plus a responsive layout shell with desktop sidebar (`AppSidebar.tsx`) and mobile bottom navigation (`MobileNav.tsx`).

| Route | Component | Purpose |
| :--- | :--- | :--- |
| `/` | `Index.tsx` | Main ledger overview with net balance, inflow/outflow cards, cash flow chart, sticky note, and recent transactions |
| `/wallet` | `WalletPage.tsx` | Multi-pocket wallet cards with custom vector artwork and inter-wallet balance transfers |
| `/savings` | `SavingsPage.tsx` | Saving goal tracker with progress rings, top-up actions, and custom goal creation |
| `/investment` | `InvestmentPage.tsx` | Long-term portfolio summary and asset allocation breakdown |
| `*` | `NotFound.tsx` | Custom fallback view for unmatched routes |

## Visual System

### Palette (`src/index.css`)

| Token Role | Hex | Usage |
| :--- | :--- | :--- |
| Paper Canvas | `#FAF8F5` | Primary light background with dotted sketchbook grid |
| Warm Card Surface | `#FFFDF9` | Card sheets and ledger panels |
| Deep Ink | `#1E1E24` | `2px` borders, `3px 3px 0` offset shadows, and primary typography |
| Tangerine | `#FB923C` | Outflow series, primary action highlights, and underlines |
| Cobalt | `#3B82F6` | Inflow series, checking wallet artwork, and chart callouts |
| Sage | `#84CC16` | Positive cash surplus, savings indicators, and completion bars |
| Sticky Note | `#FEF3C7` | Editable memo cards with masking-tape accents |

### Custom SVG Elements (`src/components/doodles/DoodleElements.tsx`)

- `WavyUnderline`: double-stroke underline for primary balances and section headings.
- `DoodleCircle`: hand-sketched double loop used around savings rate callouts.
- `SketchedArrow`: curved ink arrow pointing from annotations to chart figures.
- `StickyNote`: tilted yellow note card with inline editing synced to `localStorage`.
- `InkflowMark`: brand mark rendered in the sidebar and navigation chrome.
- `AbstractWalletArt`: bespoke vector patterns (`cobalt-arch`, `sage-botanical`, `tangerine-bauhaus`) for wallet cards.

Typography uses `Plus Jakarta Sans` and `Inter` with `font-variant-numeric: tabular-nums` for aligned numeric columns, paired with `Caveat` for handwritten annotations.

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Framework & Build | React `18.3.1`, TypeScript `5.8.3`, Vite `5.4.19` (`@vitejs/plugin-react-swc`) |
| Routing & State | `react-router-dom` `6.30.1`, `@tanstack/react-query` `5.83.0`, React Context + `localStorage` |
| Styling & UI | Tailwind CSS `3.4.17`, Radix UI primitives, `lucide-react` `0.462.0`, `sonner` `1.7.4` |
| Charts & Forms | Recharts `2.15.4`, `react-hook-form` `7.61.1`, `zod` `3.25.76`, `date-fns` `3.6.0` |
| Linting | ESLint `9.32.0`, `typescript-eslint` `8.38.0` |

## Quickstart

```bash
# 1. Clone the repository
git clone https://github.com/4jeeh/inkflow.git
cd inkflow

# 2. Install dependencies
npm install

# 3. Start the local dev server
npm run dev

# 4. Run linting and verify the production build
npm run lint
npm run build
```

To inspect the compiled production bundle locally, run `npm run preview`.

## Project Structure

```text
inkflow/
├── docs/
│   ├── preview-dashboard.jpg           # Dashboard screenshot
│   ├── preview-wallet.jpg              # Wallet view screenshot
│   └── preview-savings.jpg             # Saving goals screenshot
├── public/
│   ├── favicon.ico
│   └── robots.txt
├── src/
│   ├── components/
│   │   ├── doodles/
│   │   │   └── DoodleElements.tsx      # Custom SVG doodles and wallet art
│   │   ├── dashboard/
│   │   │   ├── AppShell.tsx            # Shared responsive layout shell
│   │   │   ├── AppSidebar.tsx          # Desktop navigation sidebar
│   │   │   ├── DashboardHeader.tsx     # Page header, quick entry, demo reset, theme toggle
│   │   │   ├── StatsCards.tsx          # Net balance, inflow/outflow summary, sticky note
│   │   │   ├── CashFlowChart.tsx       # Recharts ink line chart and top expense categories
│   │   │   ├── TransactionComposer.tsx # Transaction creation modal and form
│   │   │   ├── RecentTransactions.tsx  # Searchable and filterable ledger table
│   │   │   └── MobileNav.tsx           # Mobile bottom navigation bar
│   │   ├── ui/                         # 5 UI primitives (button, sonner, toast, toaster, tooltip)
│   │   └── NavLink.tsx
│   ├── context/
│   │   └── FinanceContext.tsx          # State provider and localStorage persistence
│   ├── data/
│   │   └── mockData.ts                 # Initial demo dataset and category icon map
│   ├── hooks/
│   │   ├── use-mobile.tsx
│   │   ├── use-toast.ts
│   │   └── useTheme.tsx                # Light/dark theme state hook
│   ├── lib/
│   │   └── utils.ts
│   ├── pages/
│   │   ├── Index.tsx                   # Dashboard (/)
│   │   ├── WalletPage.tsx              # Wallets (/wallet)
│   │   ├── SavingsPage.tsx             # Saving Goals (/savings)
│   │   ├── InvestmentPage.tsx          # Investments (/investment)
│   │   └── NotFound.tsx                # 404 fallback
│   ├── App.tsx                         # Router and provider tree
│   ├── index.css                       # Design tokens and .ink-card/.ink-button styles
│   └── main.tsx                        # React entry point
├── eslint.config.js
├── index.html                          # Entry HTML with Google Fonts
├── package.json
├── tailwind.config.ts
├── tsconfig.json
├── vite.config.ts
├── LICENSE                             # MIT License
└── README.md
```

## License

Released under the [MIT License](LICENSE).
