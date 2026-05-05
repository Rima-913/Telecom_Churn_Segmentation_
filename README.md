# Telecom_Churn_Segmentation_
A complete end-to-end Python project that segments telecom customers using K-Means clustering, predicts individual churn probability using a Random Forest model, and produces actionable retention strategies for each customer group.

## Dataset
**Source:**  https://www.kaggle.com/datasets/blastchar/telco-customer-churn
**Size:** 7,043 customers × 21 columns
**Overall churn rate:** ~26.5%

## Installation and Run
Install dependencied from requirements file
```bash
pip install -r requirements.txt
```
**How to Run:**
1. Clone or download this repository
2. Place WA_Fn-UseC_-Telco-Customer-Churn.csv in the same folder as the script
3. Run jupyter notebook

---

## Clustering
Customers are grouped into 4 segments using K-Means clustering on 4 numerical features:
 
```
Features used: tenure, MonthlyCharges, TotalCharges, num_services
```
 
These features were chosen because they are numerical (K-Means requires this), and together they capture the three most important dimensions of customer value: **how long**, **how much**, and **how deeply** a customer is engaged. All features are standardized with `StandardScaler` before clustering so that large-range features like `TotalCharges` don't dominate the distance calculation.
 
The elbow method is used to validate k=4 as a reasonable cluster count.

### Segment Descriptions
 
**New & Budget** — Short-tenure customers on low monthly plans, mostly with DSL or no internet. They haven't yet committed to the company and are at moderate churn risk. The primary lever here is early engagement and contract conversion.
 
**Growing Mid-Tier** — The most critical segment. These customers spend a significant amount ($79.8/mo average) but have the highest churn rate in the dataset at 42.7%. Over 80% are on month-to-month contracts and most use fiber optic internet. This is the segment where proactive intervention has the highest ROI.
 
**Established Premium** — Long-tenure, low-spend customers. Very low churn at 4.3%. Most are on two-year contracts with no internet service (phone-only plans). Extremely stable and suitable for upselling additional services.
 
**Loyal High-Value** — The most valuable segment. High spend, long tenure, deeply embedded with an average of 4 add-on services. Churn rate is manageable at 14.5%. These customers must be protected through VIP-tier loyalty programs.

---

## Business Metrics
 
The following metrics are calculated and included in the output:
 
| Metric | How it's calculated | What it means |
|---|---|---|
| **Churn Rate (%)** | `Churn_Binary.mean() × 100` per segment | Percentage of customers who have left |
| **Revenue at Risk ($)** | `churned_count × avg_monthly_charges` | Monthly revenue being lost per segment |
| **Avg Monthly Charges ($)** | `MonthlyCharges.mean()` per segment | Average revenue per customer per month |
| **Avg Total Charges ($)** | `TotalCharges.mean()` per segment | Average lifetime revenue per customer |
| **Avg Services** | `num_services.mean()` per segment | Product engagement depth |
| **Churn Probability (0–1)** | Random Forest model score per customer | Individual likelihood of churning |
| **Revenue per Tenure** | `TotalCharges / (tenure + 1)` | How efficiently a customer generates revenue over time |
| **Contract Mix (%)** | Distribution of contract types per segment | Commitment level of the segment |

---
## How Results Drive Business Decisions
 
### 1. Budget Allocation
 
The retention priority matrix tells the business exactly where to spend its retention budget. Instead of sending the same offer to all 7,043 customers, campaigns can be concentrated on the ~1,200 "Act Now" customers who represent the highest revenue at risk. This reduces retention spend while maximizing impact.
 
```
Instead of:  Blanket discount to all 7,043 customers
Do this:     Targeted offer to ~1,200 high-value, high-risk customers only
Saving:      ~83% reduction in campaign reach with better ROI
```
 
### 2. Contract Strategy
 
The EDA shows that month-to-month customers churn at dramatically higher rates than annual or two-year contract holders. The Growing Mid-Tier segment has 81.5% month-to-month customers. This tells the marketing team that offering contract upgrade incentives specifically to this segment can have a large impact on churn reduction.
 
```
Business action:  Offer 1-month free or discounted rate to convert
                  month-to-month customers to annual contracts
Target segment:   Growing Mid-Tier (81.5% on month-to-month)
Expected impact:  Reducing M2M rate by 20% could save ~185 customers/year
```
 
### 3. Product & Service Decisions
 
The Established Premium segment has long tenure, very low churn, but only 0.5 average add-on services. These customers are stable but undermonetized. Cross-selling streaming, security, or backup services to this group is a low-risk upsell opportunity with no retention risk.
 
```
Business action:  Targeted add-on service bundle campaigns
Target segment:   Established Premium (avg 0.5 services, 53-month tenure)
Expected impact:  If 20% adopt one add-on at avg $15/mo → $30k additional MRR
```
 
### 4. Fiber Optic Quality Improvement
 
The EDA reveals that fiber optic internet customers churn at significantly higher rates than DSL customers. The Growing Mid-Tier segment is 68% fiber optic users. This is a signal that service quality or pricing for fiber is causing dissatisfaction, and warrants a product/infrastructure review.
 
```
Business action:  Investigate fiber optic service quality, conduct NPS survey
                  specifically for fiber users in the Growing Mid-Tier segment
Decision impact:  Could inform infrastructure investment prioritization
```
 
### 5. Customer Lifetime Value (CLV) Targeting
 
The churn probability score allows the business to calculate expected CLV for each customer and prioritize retention spend accordingly:
 
```
Expected remaining value = avg_monthly_charges × avg_remaining_tenure × (1 - churn_probability)
```
 
A customer paying $90/month with 0.8 churn probability and 6 months left has far lower expected value than one paying $90/month with 0.1 churn probability and 48 months remaining — even though their current monthly charge is identical. The model makes this distinction possible.
 
### 6. Early Warning System
 
The `churn_probability` score in the output CSV can be plugged directly into a CRM (Salesforce, HubSpot, etc.) as a risk score. Customer success teams can set automated alerts when a customer's score crosses 0.6 or 0.7, triggering an outreach workflow before the customer has decided to leave.

---

## Limitations & Next Steps
 
**Current limitations:**
- K-Means clustering used only 4 numerical features; the 16 categorical columns were not used to form the clusters
- The model does not account for temporal patterns — a customer who has been declining in usage over 3 months is treated the same as a stable one
- No external data (competitor pricing, network quality scores, support ticket history) is included
  
**Recommended next steps:**
- Run **Latent Class Analysis (LCA)** or **K-Prototypes** to cluster on all 21 columns including categorical features
- Add **time-series features** if call detail records or monthly usage history is available
- Integrate the `churn_probability` score into a live CRM pipeline for real-time risk monitoring
- A/B test retention offers against the priority segments to measure true lift

## License
 
This project uses the publicly available IBM Telco Customer Churn dataset for educational and analytical purposes.
 
