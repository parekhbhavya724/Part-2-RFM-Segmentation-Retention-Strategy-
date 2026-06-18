# Retention Strategy

## Segment Summary

| segment_name       |   customers |   churn_rate |   avg_monetary |   avg_recency |   avg_sessions |
|:-------------------|------------:|-------------:|---------------:|--------------:|---------------:|
| Dormant            |          90 |    0.933333  |        808.941 |      252.822  |        2.18889 |
| At-Risk High Value |         165 |    0.836364  |       3844.76  |      172.77   |        2.39394 |
| Regular            |         786 |    0.56743   |       1697.88  |      100.641  |        4.89313 |
| Discount Sensitive |         184 |    0.565217  |       1647.4   |       88.0815 |        5.05435 |
| Service Recovery   |         439 |    0.407745  |       4287.29  |       77.6902 |        5.7221  |
| Loyal Engaged      |         176 |    0.369318  |       3970.53  |       90.9091 |        8.50568 |
| New/Nurture        |         359 |    0.256267  |        748.672 |       24.5376 |        6.28969 |
| Champions          |         201 |    0.0945274 |       4600.12  |       20.9701 |        7.30846 |

## Segment Actions

- **Champions**: Protect with early access, loyalty perks, replenishment reminders, and no broad discounting.
- **Loyal Engaged**: Use category cross-sell and membership benefits; keep offers light.
- **At-Risk High Value**: Prioritize first with personal win-back, service check, and capped incentive.
- **Discount Sensitive**: Use limited bundles/free shipping rather than high percentage discounts.
- **Dormant**: Low-cost reactivation only; avoid expensive incentives unless prior value is high.
- **Service Recovery**: Route to support recovery, apology credit, replacement/refund resolution, and follow-up.
- **New/Nurture**: Educate on product routine and trigger second-purchase reminder.
- **Regular**: Lifecycle nurture and low-cost reminders.


## Campaign Budget And Prioritization

Assume a limited INR 25,000 retention budget for the next cycle. Prioritize `At-Risk High Value` and `Service Recovery` customers first because they combine high expected value with clear preventable churn signals. Next, treat `Discount Sensitive` customers with low-cost bundles/free shipping and reserve deep discounts for manual-review cases. `Dormant` customers should receive inexpensive reactivation messages unless their historic monetary value is exceptional.

## Logic Justification

The segmentation combines RFM with support complaints, returns, web/app engagement, campaign engagement, and manual CRM priority. This avoids treating all inactive customers the same: an inactive high spender with complaints needs a different playbook than a low-value dormant customer.
