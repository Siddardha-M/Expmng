# ExpenseFlow

Offline personal expense and income tracker. HTML, CSS and vanilla JavaScript. All data stays in your browser's LocalStorage; there is no backend, login or network call. Chart.js is bundled in `assets/js/`.

## Features
Dashboard (balance, income, expenses, saved this month, 6-month chart, recent items), add/edit/delete income and expenses, nested categories with custom categories and subcategories, searchable history with type, category, subcategory and date filters (Today, Yesterday, This week, This month, Last month, Custom), monthly and per-category budgets with overspend warnings, reports with a category breakdown, JSON/CSV export, JSON import, clear-all, light/dark theme.

Notes: "Total balance" = all income minus all expenses. "Saved this month" = this month's income minus expenses. Amounts are shown in ₹ (change `money()` in `js/app.js` for another currency).

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Deploy on GitHub Pages
1. Create a **public** repo (e.g. `expenseflow`) and push these files to `main`:
   ```
   git init && git add . && git commit -m "ExpenseFlow v1"
   git branch -M main
   git remote add origin https://github.com/<you>/expenseflow.git
   git push -u origin main
   ```
2. In the repo: Settings > Pages > Source: **Deploy from a branch** > `main` / `/ (root)` > Save.
3. After a minute the app is live at `https://<you>.github.io/expenseflow/`.

Data is stored per browser and per device. Use Data > Export JSON to back up or move to another device.
