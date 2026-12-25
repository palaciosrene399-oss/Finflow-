# FinFlow — Monthly Budget & Expense Tracker

FinFlow is a simple, single-file web app for tracking a monthly budget and
everyday expenses. Set your monthly budget, add expenses by category, and see
at a glance how much you have spent and how much is left.

## Features

- **Editable monthly budget** (starts at $4,500 — click the amount to change it)
- **Total spent** with a progress bar and percent of budget
- **Remaining balance** with an on-track / close-to-limit / over-budget status
- **Add expenses** with description, amount, date, and category
- **8 categories:** Housing, Food & Dining, Transportation, Utilities,
  Entertainment, Shopping, Health, and Other
- **Spending analytics:** Donut, Bar, and cumulative Trend charts (Chart.js),
  plus a category breakdown sorted by highest spend
- **Recent expenses** with search, category filter, sorting, and delete
- **Sample Data** button to load example expenses, **Clear** to remove them all
- **Dark mode** toggle
- **Installable** on a phone home screen like a native app (PWA)

## How to run

FinFlow is one file: `index.html`. No build step and no server code.

- **Locally:** download `index.html` and open it in any modern browser.
- **GitHub Pages:** in this repository go to **Settings → Pages**, choose
  **Deploy from a branch**, select the `main` branch and the `/ (root)` folder,
  then save. After a minute the app is live at
  `https://<your-username>.github.io/FinFlow/`.

The page loads Tailwind CSS, Chart.js, Lucide icons, and the Inter font from
public CDNs, so it needs an internet connection the first time it loads.

## Install on your phone

First open the hosted (HTTPS) FinFlow page — for example the GitHub Pages link.

**iPhone / iPad (Safari)**

1. Open the page in **Safari**.
2. Tap the **Share** icon at the bottom of the screen.
3. Scroll down and tap **Add to Home Screen**.
4. Tap **Add** in the top-right corner.

**Android (Chrome)**

1. Open the page in **Chrome**.
2. Tap the **Menu** icon in the top-right corner.
3. Tap **Install app** or **Add to Home screen**.
4. Confirm by tapping **Install**.

The **Install App** button inside FinFlow shows these same steps.

## Your data stays on your device

FinFlow has no account and no backend. Your budget, expenses, and theme choice
are saved only in your browser's `localStorage`
(`finflow_budget_v1`, `finflow_expenses_v1`, `finflow_theme_v1`) on the device
where you use it. Nothing is sent to a server. Clearing your browser data for
the site will erase your saved expenses.
