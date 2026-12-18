# Short-Term Rental (STR) Monthly Owner Statement Templates & Formulas

[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg)](./LICENSE)
[![Free Browser Tools](https://img.shields.io/badge/Free_No--Login_Calculators-cohoststatements.com%2Ftools-10b981)](https://cohoststatements.com/tools)

**Free, ready-to-use monthly owner statement templates (`.xlsx`, `.csv`, `.pdf`) and exact accounting formulas for short-term rental co-hosts and boutique property managers** managing properties across **Airbnb, Vrbo, Booking.com, and direct bookings** — no PMS required.

> **Want to run these calculations automatically with zero spreadsheets?**
> Use the **100% free, no-login, browser-local calculators** at **[cohoststatements.com/tools](https://cohoststatements.com/tools)** (zero server uploads, exact integer-cent math, available in 8 languages and 10 currencies).

---

## 📦 Free Downloadable Template Pack (`/templates`)

| File | What's Inside | Direct Download / Use |
| :--- | :--- | :--- |
| **`templates/cohoststatements-monthly-owner-statement-template.xlsx`** | Multi-tab Excel workbook with a **Blank Monthly Template** and a **Dec 2026 Worked Example** featuring live `SUM` and accrual-vs-cash variance formulas | [View file](./templates/cohoststatements-monthly-owner-statement-template.xlsx) · [Online Guide](https://cohoststatements.com/guides/airbnb-vrbo-owner-statement-template-no-pms) |
| **`templates/cohoststatements-sample-airbnb-payout-dec-2026.csv`** | Realistic Airbnb Paid Transactions CSV sample (`$929.50` cross-month payout + `$845.00` in-month payout) for testing reconciliation | [View file](./templates/cohoststatements-sample-airbnb-payout-dec-2026.csv) · [Test in Free CSV Calculator](https://cohoststatements.com/calculator) |
| **`templates/cohoststatements-sample-monthly-owner-statement-dec-2026.pdf`** | Sample finished pure-text monthly owner statement PDF reconciled to `$0.00` unexplained variance | [View file](./templates/cohoststatements-sample-monthly-owner-statement-dec-2026.pdf) |

---

## 🧮 100% Free Browser-Local Calculators (No Login · No Credit Card)

Every tool below runs 100% locally in your browser at **$0**, with deterministic integer-cent math:

| Tool | Best For | Channels Supported | Free Direct Link |
| :--- | :--- | :--- | :--- |
| **Free Monthly CSV-to-PDF Owner Statement Calculator** | Drop your payout CSV to generate a printable monthly owner statement PDF locally (0 uploads) | Airbnb · Vrbo · Booking.com · Custom CSV | [cohoststatements.com/calculator](https://cohoststatements.com/calculator) |
| **Co-Host Commission Split Calculator (4 Bases)** | Compare Gross Rent, Net Rent, Gross + Cleaning, and Net Profit side by side with `%` / `$` channel fee presets | Airbnb (15.5% / 3%) · Vrbo (8%) · Booking.com (15%) · Direct (2.9%) | [cohoststatements.com/tools/cohost-commission-split-calculator](https://cohoststatements.com/tools/cohost-commission-split-calculator) |
| **Airbnb 15.5% & Platform Cleaning Fee Split Calculator** | Calculate who absorbs platform fees charged on cleaning fees + copy a polite explanation for the owner | Airbnb 15.5% · Vrbo 8% · Booking.com 15% · Custom % | [cohoststatements.com/tools/airbnb-15-5-cleaning-fee-calculator](https://cohoststatements.com/tools/airbnb-15-5-cleaning-fee-calculator) |
| **Cross-Month Stay Proration Calculator** | Prorate month-end stays night-by-night across `[checkIn, checkOut)` and explain Bank Deposit Variance | Airbnb · Vrbo · Booking.com · Direct | [cohoststatements.com/tools/cross-month-proration-calculator](https://cohoststatements.com/tools/cross-month-proration-calculator) |

---

## 📐 Core Short-Term Rental Accounting Formulas (Worked Examples)

Full technical edge-case specs live in **[FORMULAS.md](./FORMULAS.md)**. Below are the three calculations co-hosts spend the most time verifying with property owners every month.

### 1. Platform Fee on Cleaning Fees (Airbnb 15.5% Host-Only Example)

Under Airbnb's single host-only service fee model (commonly illustrated at **15.5%** per [Airbnb Help Article 1857](https://www.airbnb.com/help/article/1857); similarly Vrbo pay-per-booking ~**8%** and Booking.com ~**15%**), the channel deducts its service fee across **both nightly rent and the cleaning fee**. Because your cleaner still receives 100% of the cleaning fee, your co-host agreement must specify who absorbs the platform fee charged on cleaning.

**Worked Example:** `$1,200.00` Accommodation Rent · `$200.00` Cleaning Fee · `15.5%` Platform Fee (`$217.00` total: `$186.00` on rent + `$31.00` on cleaning) · `$1,183.00` Net Payout · `20%` Co-Host Commission on Net Rent (`$1,014.00 × 20% = $202.80`):

| Cleaning Fee Absorption Rule | Cleaner Payout | Co-Host Commission | Owner Net Payout | Total Reconciled |
| :--- | :---: | :---: | :---: | :---: |
| **Owner Absorbs** (`$31.00` from Owner) | `$200.00` | `$202.80` | `$780.20` | `$1,183.00` (`$0.00` diff) |
| **Co-Host Absorbs** (`$31.00` from Co-Host) | `$200.00` | `$171.80` | `$811.20` | `$1,183.00` (`$0.00` diff) |
| **Proportional Split** (`20%` Co-Host / `80%` Owner) | `$200.00` | `$196.60` | `$786.40` | `$1,183.00` (`$0.00` diff) |

👉 [Run your own numbers + copy a ready-to-send owner explanation](https://cohoststatements.com/tools/airbnb-15-5-cleaning-fee-calculator) · [Full Guide](https://cohoststatements.com/guides/airbnb-15-5-cleaning-fee-owner-statement)

---

### 2. Four Standard Co-Host Commission Bases

Even at the exact same **20%** management rate, the contract's commission basis can swing monthly co-host fees by hundreds of dollars per property. Pass-through lodging/occupancy taxes are excluded from all four bases.

**Worked Example:** `$6,500.00` Monthly Rent · `$1,200.00` Monthly Cleaning · `$650.00` Pass-Through Tax (excluded) · `15.5%` Platform Fee (`$1,193.50` total; `$1,007.50` on rent) · `$0.00` Optional Expenses · `20%` Co-Host Rate:

| # | Contract Commission Basis | Commission Basis Amount | Co-Host Fee (20%) | Owner Net Payout | Variance vs. Gross Rent |
| :-: | :--- | :---: | :---: | :---: | :---: |
| 1 | **Gross Rent** | `$6,500.00` | `$1,300.00` | `$4,006.50` | Baseline (`$0.00`) |
| 2 | **Net Rent After Channel Fees** | `$5,492.50` | `$1,098.50` | `$4,208.00` | `-$201.50` |
| 3 | **Gross Rent + Cleaning** | `$7,700.00` | `$1,540.00` | `$3,766.50` | `+$240.00` |
| 4 | **Net Profit After Expenses** | `$5,492.50` | `$1,098.50` | `$4,208.00` | `-$201.50` |

👉 [Compare all 4 bases with Airbnb / Vrbo / Booking.com / Direct presets](https://cohoststatements.com/tools/cohost-commission-split-calculator)

---

### 3. Cross-Month Stay Proration (`[checkIn, checkOut)`) & Bank Deposit Variance

When a guest checks in on **Nov 28** and checks out on **Dec 3** (**5 nights total**: Nov 28, 29, 30 in November; Dec 1, 2 in December), accrual-basis owner statements allocate nightly rent by occupied nights in each month (`3/5` to Nov, `2/5` to Dec), while Airbnb typically wires the full payout on Nov 29.

**Worked Example:** `$1,000.00` Rent (`$200.00/night`) + `$150.00` Cleaning Fee (assigned to Checkout month):
- **November Statement Accrual:** `$600.00` rent (`3 nights`) + `$0.00` cleaning = **`$600.00`**
- **December Statement Accrual:** `$400.00` rent (`2 nights`) + `$150.00` cleaning = **`$550.00`**
- **Total Conservation:** `$600.00 + $550.00 = $1,150.00` (`$0.00` rounding drift)

👉 [Prorate any stay + generate a Bank Deposit Variance explanation](https://cohoststatements.com/tools/cross-month-proration-calculator) · [Cross-Month Proration Guide](https://cohoststatements.com/guides/cross-month-proration-airbnb-vrbo-owner-statement)

---

## 📚 Additional Free Co-Host Accounting Guides

- [Airbnb & Vrbo Owner Statement Template Without a PMS](https://cohoststatements.com/guides/airbnb-vrbo-owner-statement-template-no-pms)
- [Airbnb 15.5% Host-Only Cleaning Fee Split Guide](https://cohoststatements.com/guides/airbnb-15-5-cleaning-fee-owner-statement)
- [Cross-Month Proration Guide (Nov 28 – Dec 3 Worked Math)](https://cohoststatements.com/guides/cross-month-proration-airbnb-vrbo-owner-statement)
- [CohostStatements vs. Clearing, Hospitable, OwnerRez & Spreadsheets](https://cohoststatements.com/guides/cohoststatements-vs-clearing-hospitable-spreadsheets)
- [Hospitable Owner Statements Alternative (5, 12 & 30 Properties)](https://cohoststatements.com/guides/hospitable-owner-statements-alternative)

---

## 🌍 Multi-Currency & Multi-Language Support

The free browser-local tools and optional multi-property workspace at **[CohostStatements](https://cohoststatements.com)** support:
- **10 single-property currencies:** `USD`, `CAD`, `GBP`, `AUD`, `EUR`, `NZD`, `CHF`, `MXN`, plus zero-decimal **`JPY (¥)`** and **`KRW (₩)`**
- **8 languages (UI, guides & PDFs):** English, Español, Français, Deutsch, 简体中文, 日本語, 한국어, Русский
- **Transparent pricing:** Free `$0/mo` browser-local tools & 1-property CSV PDF calculator (no login) · Optional paid workspace for multi-property history, shareable owner links & receipts starting at `$29/mo` (5 properties), `$59/mo` (15 properties), `$99/mo` (40 properties).

---

## ⚖️ Scope & Disclaimer

These templates, formulas, and calculators are provided strictly as a **Contract Settlement & Owner Statement Helper** for short-term rental co-hosts and property owners. They do **not** constitute bank reconciliation certification, live bank-feed verification, three-way trust accounting, statutory VAT/tax invoicing, or CPA/legal/tax advice. Always verify your local property-management agreement and tax obligations with a qualified professional.

Licensed under the [MIT License](./LICENSE).
