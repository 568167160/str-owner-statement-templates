# Short-Term Rental Owner Statement Accounting Formulas (Reference Spec)

This reference documents the deterministic integer-cent formulas used in **[CohostStatements](https://cohoststatements.com)** and the free browser-local calculators at **[cohoststatements.com/tools](https://cohoststatements.com/tools)**.

All monetary calculations operate in **exact integer minor units** (cents for 2-decimal currencies such as `USD`, `CAD`, `GBP`, `AUD`, `EUR`, `NZD`, `CHF`, `MXN`; whole integer units for zero-decimal currencies `JPY ¥` and `KRW ₩`) so line items reconcile to **`$0.00` unexplained variance**.

---

## 1. Integer Minor-Unit Rounding (Half-Up)

To avoid IEEE-754 floating-point drift (e.g. `0.1 + 0.2 !== 0.3`), percentages are converted into basis points (`1% = 100 bps`, `15.5% = 1,550 bps`):

```text
fee_minor = floor((base_minor * rate_bps + 5000) / 10000)
```

---

## 2. Platform / Channel Service Fee Allocation (Rent vs. Cleaning)

When a booking channel charges a single combined service fee across `rent_minor + cleaning_minor` (such as Airbnb's 15.5% host-only model, Vrbo's ~8% pay-per-booking fee, or Booking.com's ~15% commission):

1. **Read actual per-row channel fees whenever present in CSV** (never hardcode a fee rate when the payout export provides exact deducted fees).
2. **Proportional split between Accommodation Rent and Cleaning Fee**:
   ```text
   total_base       = rent_minor + cleaning_minor
   cleaning_fee_cut = round_half_up(total_channel_fee * cleaning_minor / total_base)
   rent_fee_cut     = total_channel_fee - cleaning_fee_cut
   ```
   Conservation invariant: `rent_fee_cut + cleaning_fee_cut === total_channel_fee`.
3. **Cleaning Fee Absorption Rules** (cleaner always receives full `cleaning_minor`):
   - **Owner Absorbs**: `owner_cleaning_cut = cleaning_fee_cut`, `cohost_cleaning_cut = 0`
   - **Co-Host Absorbs**: `owner_cleaning_cut = 0`, `cohost_cleaning_cut = cleaning_fee_cut`
   - **Proportional Split**:
     ```text
     cohost_cleaning_cut = round_half_up(cleaning_fee_cut * cohost_rate_bps / 10000)
     owner_cleaning_cut  = cleaning_fee_cut - cohost_cleaning_cut
     ```
   Final payout invariant:
   ```text
   owner_net + cohost_net + cleaner_payout === net_channel_payout
   ```

Interactive calculator: [cohoststatements.com/tools/airbnb-15-5-cleaning-fee-calculator](https://cohoststatements.com/tools/airbnb-15-5-cleaning-fee-calculator)

---

## 3. Four Co-Host Commission Bases

Pass-through lodging/occupancy taxes collected and remitted to tax authorities are **excluded** from all four bases.

| Basis | Formula |
| :--- | :--- |
| **1. Gross Rent** | `commission = round_half_up(rent_minor * cohost_rate_bps / 10000)` |
| **2. Net Rent After Channel Fees** | `commission = round_half_up((rent_minor - rent_fee_cut) * cohost_rate_bps / 10000)` |
| **3. Gross Rent + Cleaning** | `commission = round_half_up((rent_minor + cleaning_minor) * cohost_rate_bps / 10000)` |
| **4. Net Profit After Expenses** | `net_profit = max(0, (rent_minor - rent_fee_cut) - reimbursable_expenses_minor)`<br>`commission = round_half_up(net_profit * cohost_rate_bps / 10000)` |

Interactive calculator: [cohoststatements.com/tools/cohost-commission-split-calculator](https://cohoststatements.com/tools/cohost-commission-split-calculator)

---

## 4. Cross-Month Stay Proration (`[checkIn, checkOut)`)

A stay occupies nights on calendar dates from `checkIn` (inclusive) to `checkOut` (exclusive) in the **property's local timezone**:

1. Partition all nights `N` by month (`n_1, n_2, ..., n_k` where `sum(n_i) = N`).
2. **Nightly Rent Allocation with Exact Remainder Conservation**:
   - Base share per month: `base_i = floor(rent_minor * n_i / N)`
   - Remainder cents: `rem = rent_minor - sum(base_i)`
   - Distribute `1` minor unit per remainder cent deterministically across months (largest fractional remainder / chronological tie-break) so `sum(allocated_i) === rent_minor` with `$0.00` drift.
3. **Cleaning Fee Month Assignment Rule** (explicit per contract):
   - **Checkout Month** (most common — cleaner turns the property after departure)
   - **Check-in Month**
   - **Prorated by Nights** (same remainder conservation rule)

Interactive calculator: [cohoststatements.com/tools/cross-month-proration-calculator](https://cohoststatements.com/tools/cross-month-proration-calculator)

---

## 5. Accrual vs. Cash Timing Variance Box

Why does the monthly owner statement net often differ from the month's total bank deposits?

```text
Statement Period Net Accrual
  + Payouts received this month for next-month stays (Advance Payouts)
  - Payouts received in prior month for this-month stays (Prior-Month Cross-Over)
  - Payouts earned this month still in transit (Unsettled / Next-Month Payouts)
  = Actual Bank Deposits Received in Period  (Unexplained Variance = $0.00)
```

For full multi-channel CSV reconciliation (Airbnb Paid Transactions, Vrbo split-installment `RefID` grouping, Booking.com reservation previews + commission invoices, and Custom CSV column mapping), try the free browser-local calculator at **[cohoststatements.com/calculator](https://cohoststatements.com/calculator)**.
