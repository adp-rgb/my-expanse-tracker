# Household Expense Tracker

A single-file, zero-build personal expense tracker designed for GitHub Pages with Japanese CSV/PDF statement parsing, receipt OCR (`jpn+eng`), and optional Google Sheets sync.

## Features

- **Overview Dashboard**: KPI strip (Total Spending with budget progress, Fixed Costs, Variable Spend, elapsed-day Daily Average), Monthly Trend stacked bar chart, Category Breakdown donut chart (Main / Sub toggle), and Recent Transactions.
- **Transactions Ledger**: Search, Main/Sub category & type filters, sorting, inline editing via slide-over drawer, contextual bulk categorization/delete, pagination, mobile card layout, and UTF-8 BOM CSV export.
- **Import & Scan (Review Queue)**:
  - Drag-and-drop CSV/PDF import (AEON, SMBC/ANA, PayPay, generic Japanese CSV, SMBC PDF) with strict UTF-8 / Shift_JIS fallback decoding and occurrence-aware deduplication.
  - Multi-photo receipt OCR (`Tesseract.js`, single reused worker) that sends extracted items to a **Pending Review Queue** so you can verify or edit details before saving.
- **Rules, Fixed Costs & Settings**:
  - Custom keyword auto-categorization rules (applied to new imports without overwriting manual edits; explicit button to re-apply to auto-categorized rows only).
  - Editable recurring fixed costs, monthly budget, and optional Google Apps Script sync credentials stored strictly in browser `localStorage` (nothing personal is hardcoded in this repo).
  - Light/Dark theme toggle and JSON backup/restore.

## First-Time Setup

1. Open **Rules & Settings** in the app.
2. Add your **Recurring Fixed Costs** (e.g., loans, NISA, utilities, clubs).
3. *(Optional)* Enter your **Monthly Budget (¥)** to enable the budget progress bar.
4. *(Optional)* Enter your **Google Apps Script Web App URL** (and optional token) for cloud sync.
   - If migrating from an older commit of this repo, **rotate your Google Apps Script deployment URL** and consider validating `token` inside your Apps Script `doGet` and `doPost` handlers.
