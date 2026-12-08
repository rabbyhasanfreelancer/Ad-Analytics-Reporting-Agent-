This workflow is an **AI Ad Reporting Agent** that automatically generates weekly ad campaign reports with zero manual effort.

**Schedule:**

* Runs automatically every **Monday at 9:00 AM**, with the option to trigger manually anytime.

**How It Works (Step-by-Step):**

1. **Data Collection:** Pulls Spend, Revenue, Clicks, and Conversion data for all campaigns from Google Sheets (with upcoming support for direct Meta and Google Ads integration).
2. **Performance Analysis & Tagging:** Calculates ROAS, CPA, CTR, and CPC for every campaign, benchmarks them against target goals (e.g., ROAS 3.0, CPA $15), and automatically tags each campaign as **Scale**, **Fix**, or **Stop**.
3. **Summary Generation:** Builds a high-level overview across all campaigns, highlighting total spend vs. revenue, top performers, underperformers, and total wasted spend.
4. **AI-Written Report:** Uses **Gemini** to write a clear, client-friendly weekly report covering the Executive Summary, Winning Campaigns, Losing Campaigns, Wasted Spend, and **3 specific Next Actions**.
5. **Automated Sheet Logging:** Saves the output across 5 dedicated tabs—**Summary | Winners | Losers | Wasted_Spend | Next_Actions**—appending new rows every week to build a live dashboard and historical record.

**Client Benefits:**

* **Eliminates Manual Reporting:** Saves hours of spreadsheet sorting and manual report writing every week.
* **Prevents Budget Waste:** Instantly flags underperforming campaigns draining ad spend (such as catching $220 in wasted spend during testing).
* **Actionable Clarity:** Delivers clear, data-backed decisions on which campaigns to scale, optimize, or pause.

*Note: The current version pulls data from Google Sheets, while the next upgrade will connect directly to Meta and Google Ads for a 100% hands-free pipeline.*
