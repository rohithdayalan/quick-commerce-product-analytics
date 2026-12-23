# Quick-Commerce Product Analytics: Funnel, Fulfillment & A/B Testing

End-to-end Product Analytics portfolio project covering conversion funnel optimization, dark-store fulfillment root-cause analysis, and statistical A/B experimentation on a **simulated dataset** (designed to demonstrate analytical methodology).

**Tools & Stack:** Power BI (DAX, Star Schema), SQL (SQLite), Python (`pandas`, `numpy`, `statsmodels`)

---

## Project 1: Quick-Commerce Funnel & Fulfillment Dashboard

**Business Problem:** Identify where users drop off in the ordering funnel and pinpoint which dark-store zone is driving delivery delays and order cancellations.

**Key Metrics (5,000 simulated users | 34,246 events | 2,584 orders):**
- **Total Orders:** 2,584
- **Avg Delivery Time:** 10.31 mins
- **Avg Order Value (AOV):** ₹484.86
- **Cancellation Rate:** 1.97%
- **Overall User-Level Funnel Conversion:** 40.5% (`app_open` → `order_placed`, unique users)

**Key Finding:** **Whitefield** generates the highest AOV (₹497.81) yet suffers the worst operational performance—**15.3 min** average delivery (vs. ~9.7 mins elsewhere) and a **12.6% cancellation rate** (36 / 285 orders). Overall, `add_to_cart → checkout` is the largest drop-off stage (29.1% drop).

**Recommendation:** Prioritize rider allocation and dark-store capacity in Whitefield to reduce delivery times and cancellations.

![Funnel & Ops Dashboard](funnel_ops.png)

---

## Project 2: Checkout A/B Test — "₹15 Free Delivery Progress Bar"

**Hypothesis:** Introducing a ₹15 Free Delivery Progress Bar nudge at checkout increases order conversion without negatively impacting fulfillment SLA (cancellations).

**Experiment Results (`n = 10,000` users: 5,054 Control | 4,946 Treatment):**
- **Treatment Conversion Rate:** 21.63% (1,070 / 4,946)
- **Control Conversion Rate:** 17.85% (902 / 5,054)
- **Conversion Lift:** **+3.78 pp** (`z = 4.76`, `p = 0.000002`, Statistically Significant)
- **AOV Lift:** +₹31.89 (₹395.65 Treatment vs. ₹363.76 Control)
- **Guardrail (Cancellation Rate):** 5.23% (56 / 1,070) vs. 4.66% (42 / 902) — `z = 0.59`, `p = 0.56` (no statistically significant spike)

**Decision: Staged Rollout** — Roll out the ₹15 Free Delivery Progress Bar in phases while monitoring net contribution margin after the ₹15 delivery subsidy.

![A/B Test Dashboard](ab_test.png)

---

## Files Included
- `quick_commerce_data_sim.ipynb` — Data generation, SQLite funnel/cohort queries, and Python A/B test validation
- `PROJECT 1.pbix` — Interactive 2-page Power BI report (`Funnel & Ops` + `A/B Test`)
- `funnel_ops.png` & `ab_test.png` — Dashboard previews
