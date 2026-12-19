<img width="1885" height="951" alt="image" src="https://github.com/user-attachments/assets/6f80874a-8bc6-457a-a68b-f3b13feaf8e2" />


 MoneyWise — Pocket Money & Savings Tracker (IAIB 2026)

**Live Demo:** https://raven174.github.io/moneywise-iaib-2026./

## Overview
**MoneyWise** is a browser-based personal finance and savings tracker built for students. Pocket money can disappear quickly without clear visibility into daily expenses. MoneyWise helps students log pocket money received and expenses spent, visualize category-wise spending, and calculate exact daily savings targets to reach a personal goal on time—with zero sign-up or backend server required.

---

## Core & Bonus Features

### Mandatory Features (F1 – F6)
* **F1 — Add an Entry with Validation:** Log transactions with Date, Type (`Money In` / `Money Out`), Category (`Pocket Money`, `Food & Snacks`, `Travel`, `Books`, `Entertainment`, `Other`), Amount (₹), and an optional Note. Rejects blank fields, zero/negative amounts, and invalid dates. Includes quick-add presets (`+₹500 Pocket Money`, `-₹50 Snacks`, `-₹40 Travel`).
* **F2 — Persistent Saved History:** Displays all transactions newest-first using browser `localStorage`. All entries and goal settings remain saved after refreshing or reopening the browser without any login.
* **F3 — Real-Time Edit & Delete:** Edit or delete any saved transaction; dashboard totals, category charts, goal progress, and smart alerts recalculate immediately.
* **F4 — Category & Date Filtering:** Filter transaction history by Category and by Date Range (including **This Week — Last 7 Days**), with one-click filter reset.
* **F5 — Savings Goal & Interactive Dashboard:** Set a custom Goal Name, Target Amount (₹), and Target Date. Displays Total Received, Total Spent, Current Balance, a visual Goal Progress Bar, and a dynamic **Spending by Category** chart.
* **F6 — Date-Aware Smart Alerts:**
  * **Daily Savings Target Alert:** Dynamically computes the exact rupee amount needed per day based on the remaining balance and days left until the target date (e.g., *"Save ₹55 a day to reach your goal in 20 days"*).
  * **Top Spending Insight Alert:** Automatically calculates and highlights the highest spending category share (e.g., *"Food & Snacks are 45% of your spending"*).

### Bonus Features Implemented
* **🤖 AI Money Coach:** Analyzes the student's actual spending and savings data to provide personalized, actionable saving tips.
* **⚡ What-If Impulse Buy Simulator:** Lets students test how an unplanned purchase (e.g., ₹300) will delay their target goal date in days.
* **🔥 7-Day No-Spend Streak Tracker:** Tracks consecutive zero-expense days over the last 7 days to encourage mindful spending habits.

---

## Screenshots
> *(Upload 1–2 screenshots of your live app to your GitHub repo and update the image links below)*

* **Desktop Dashboard View:** `![MoneyWise Desktop](screenshot-desktop.png)`
* **Mobile Responsive View:** `![MoneyWise Mobile](screenshot-mobile.png)`

---

## Tools, Libraries & AI Disclosure
In accordance with IAIB 2026 submission guidelines, all tools and technologies used to build this project are listed below:
* **AI Tools:** Google AI / Gemini (used for code generation, UI layout structuring, validation logic, and documentation)
* **Frontend Technologies:** HTML5, CSS3 (Responsive Flexbox/Grid design for desktop & mobile), Vanilla JavaScript (ES6+)
* **Data Persistence:** Browser `localStorage` API (no external database or API keys used)
* **Hosting & Version Control:** GitHub & GitHub Pages
