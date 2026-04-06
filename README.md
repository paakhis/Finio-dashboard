# Finio — Finance Dashboard

A clean, dark-mode finance dashboard built as a single-file HTML/React application with Chart.js for data visualization.

## Quick Start

```bash
# No build step needed — just open in a browser
open index.html
# or serve locally:
npx serve .
# or:
python3 -m http.server 8080
```

## Features

### Dashboard Overview
- **Summary Cards** — Net Balance, Total Income, Total Expenses, and Transaction Count with animated sparklines
- **Monthly Comparison Bar Chart** — Jan/Feb/Mar income vs expenses side-by-side
- **Spending Breakdown Donut Chart** — Top 6 categories with percentage breakdown
- **Recent Activity** — Latest 5 transactions with quick-link to full list

### Transactions
- **Full transaction list** with date, description, category badge, type, and amount
- **Search** — filter by description or category keyword
- **Filter by Category** — 10 categories including Income, Housing, Groceries, etc.
- **Filter by Type** — All / Income / Expense
- **Sort** — Newest first, Oldest first, Highest amount, Lowest amount
- **Empty state** — handled gracefully with a "no results" message
- **CSV Export** — download filtered transactions as a CSV file

### Role-Based UI
Switch roles via the sidebar dropdown:
- **Admin** — can add, edit, and delete transactions
- **Viewer** — read-only; Add button hidden, edit/delete controls hidden

### Insights
- **4 stat cards** — Top Spending Category, Savings Rate, Month-over-Month comparison, Average Transaction
- **Horizontal bar chart** — all categories ranked by spend with progress bars and percentages

### State Management
- All state lives in React `useState` hooks
- Transactions, filters, search, sort, and selected role are all reactive
- **LocalStorage persistence** — transactions survive page refreshes (`finio_txns` key)
- Role is session-only (resets to Admin on reload — intentional for demo)

## Tech Stack

| Layer | Choice |
|-------|--------|
| UI Framework | React 18 (UMD, no build step) |
| Charts | Chart.js 4 |
| Fonts | DM Serif Display + DM Sans (Google Fonts) |
| Styling | Vanilla CSS with CSS custom properties |
| State | React useState + useLocalStorage hook |
| Persistence | localStorage |

## Architecture

Everything lives in `index.html` for zero-dependency portability:

```
index.html
├── <style>          CSS variables, resets, animations
├── App              Root component — state, routing between tabs
├── SummaryCard      Metric card with canvas sparkline
├── Sparkline        Lightweight canvas sparkline renderer
├── BarChart         Chart.js bar chart (monthly income vs expenses)
├── DonutChart       Chart.js doughnut (spending by category)
├── Insights         4-card analytics summary + category bars
├── TransactionRow   Single transaction item with admin controls
├── Modal            Add/Edit transaction form
└── useLocalStorage  Custom hook for persistent state
```

## Design Decisions

- **Dark-first** — deep navy palette (#0f0f13 base) is easy on the eyes for finance work
- **DM Serif Display** headlines give the brand a premium editorial feel vs. a generic SaaS look
- **Sticky sidebar** navigation with role switcher at the bottom
- **Hover-reveal admin controls** — edit/delete only appear on hover to keep the list scannable
- **Category color coding** — consistent color per category across all charts and badges
- **No external dependencies beyond CDN** — works offline once fonts are cached

## Mock Data

30 transactions across Jan–Mar 2024 covering: salary, freelance income, dividends, rent, groceries, entertainment, transport, utilities, shopping, health, and education.

## Optional Enhancements Included

- ✅ Dark mode (default)
- ✅ LocalStorage persistence
- ✅ CSV export
- ✅ Animations/transitions (fade-up cards, progress bar fills, hover states)
- ✅ Advanced filtering (category + type + sort + search combined)
