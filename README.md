# Coupon Acceptance Analysis: Driver Behavior Study

## Executive Summary

This project explores factors that influence whether drivers accept or reject in-vehicle coupons. Using survey data from real driving scenarios, the analysis examines how driver behavior, passenger context, and timing relate to coupon acceptance.

**Key Insight:** Coupon acceptance follows clear patterns and is strongly influenced by visit frequency, passenger type, and trip context rather than occurring randomly.

---

## Data Overview

- **Source:** UCI Machine Learning Repository (Amazon Mechanical Turk survey)
- **Total Observations:** 12,576 valid records
- **Features:** 25 variables describing driver demographics, trip context, and coupon type
- **Target Variable:**  
  - `Y = 1` → Coupon accepted  
  - `Y = 0` → Coupon rejected
- **Overall Acceptance Rate:** 56.9%

### Coupon Categories
- Bar  
- Carry out & Take away  
- Coffee House  
- Restaurant (<$20)  
- Restaurant ($20–$50)

---

## Coupon Acceptance by Type

| Coupon Type | Acceptance Rate |
|------------|----------------|
| Carry out & Take away | ~76% |
| Restaurant (<$20) | ~69% |
| Coffee House | ~49% |
| Restaurant ($20–$50) | ~48% |
| Bar | ~40% |

**Observation:**  
Lower-cost and convenience-based coupons have significantly higher acceptance rates than bar or high-priced restaurant coupons.

---

## Bar Coupon Analysis

Bar coupons showed the lowest acceptance rate and were analyzed in more detail.

### Visit Frequency
Drivers who visit bars frequently were far more likely to accept bar coupons compared to infrequent visitors.

**Conclusion:**  
Visit frequency is the strongest predictor of bar coupon acceptance.

---

### Age and Lifestyle Factors
- Younger drivers and drivers without children were more likely to accept bar coupons.
- Drivers traveling with children had consistently low acceptance rates.

**Hypothesis:**  
Drivers who accept bar coupons tend to be younger, frequent bar visitors traveling without children in social or leisure-oriented contexts.

---

## Independent Investigation: Budget Restaurant Coupons (<$20)

Budget restaurant coupons showed much higher acceptance rates and different influencing factors.

### Key Finding: Timing and Context
- Acceptance was highest during meal-planning hours.
- Trip destination and time of day mattered more than demographics such as income or visit frequency.

**Conclusion:**  
Restaurant coupon acceptance is driven more by situational context than by lifestyle alignment.

---

## Passenger and Context Effects

- Drivers traveling alone or with friends showed higher acceptance.
- Drivers traveling with children showed the lowest acceptance across most coupon types.
- Flexible or non-urgent trips increased acceptance likelihood.

Passenger composition plays an important role in decision-making.

---

## Data Quality Assessment

- Most variables were complete and consistent.
- Visit-frequency columns contained some missing values, likely due to non-response.
- One column (`car`) contained excessive missing data and was removed.
- Over 95% of the original data was retained after cleaning.

The dataset was suitable for exploratory analysis without extensive preprocessing.

---

## Key Takeaways

1. Coupon acceptance is predictable based on behavior and context.
2. Visit frequency is the strongest predictor for bar coupon acceptance.
3. Timing and destination are critical for restaurant coupons.
4. Drivers with children are less likely to accept coupons.
5. Different coupon types require different targeting strategies.

---

## Recommendations

- Target bar coupons to frequent bar visitors without children.
- Deliver restaurant and carry-out coupons during meal-planning hours.
- Avoid one-size-fits-all coupon campaigns.
- Use behavioral history and trip context to improve acceptance rates.

---

## Tools Used

- Python  
- Pandas & NumPy  
- Matplotlib & Seaborn  
- Jupyter Notebook  

---

## Conclusion

This analysis shows that driver coupon acceptance can be improved by aligning coupon type, timing, and target audience with driver behavior and driving context. These insights provide a strong foundation for more advanced predictive modeling and targeted marketing strategies.
