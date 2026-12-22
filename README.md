# Quick-Commerce Product Analytics: Funnel, Fulfillment & A/B Testing

End-to-end Product Analytics portfolio project covering conversion funnel optimization, dark-store fulfillment root-cause analysis, and statistical A/B experimentation.

**Tools & Stack:** Power BI (DAX, Star Schema), SQL, Python (Statistical Testing)

---

## Project 1: Quick-Commerce Funnel & Fulfillment Dashboard

**Business Problem:** Identify where users drop off in the ordering funnel and pinpoint which dark-store zone is driving delivery delays and order cancellations.

**Key Metrics:**
- **Total Orders:** ~3K
- **Avg Delivery Time:** 10.31 mins
- **Avg Order Value (AOV):** ₹484.86
- **Cancellation Rate:** 1.97%
- **Overall Funnel Conversion:** 40.5% (`app_open` → `order_placed`)

**Key Finding:** **Whitefield** generates the highest AOV (₹497.81) yet suffers the worst operational performance—**15.3 min** average delivery (vs. ~9.7 mins elsewhere) and a **12.63% cancellation rate**.

**Recommendation:** Prioritize rider allocation and dark-store capacity in Whitefield to recover lost order volume.

![Funnel & Ops Dashboard](funnel_ops.png)

---

## Project 2: Checkout A/B Test — ₹15 Free Delivery

**Hypothesis:** Introducing a ₹15 Free Delivery threshold at checkout increases order conversion without negatively impacting fulfillment SLA (cancellations).

**Experiment Results:**
- **Treatment Conversion Rate:** 21.63%
- **Control Conversion Rate:** 17.85%
- **Conversion Lift:** **+3.78 pp** (Statistically Significant)
- **P-Value (Conversion):** `0.000002` (p < 0.05)
- **Guardrail (Cancellation Rate):** Safe (`p = 0.6206`, no significant spike)

**Decision: SHIP IT** — Roll out the ₹15 Free Delivery threshold across all dark-store zones to capture higher checkout conversion without hurting fulfillment SLA.

![A/B Test Dashboard](ab_test.png)

---

## Files Included
- `PROJECT 1.pbix` — Interactive 2-page Power BI report (`Funnel & Ops` + `A/B Test`)
- `funnel_ops.png` & `ab_test.png` — Dashboard previews
