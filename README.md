# Why are Databel's customers leaving?

A customer churn analysis in Power BI, told in three dashboards.

Databel is a fictional telecom company. Of its 6,687 customers, 1,796 have left: a churn rate of **26.86%**, or more than one in four. This report looks at why they left, which customers are most likely to leave, and what the company could do about it.

## The short version

- **Competitors are the main reason.** They account for 45.5% of all churned customers.
- **Contract type makes the biggest difference.** Month-to-month customers churn at 46.3%, compared with 6.6% for customers on one- or two-year contracts.
- **Customers aged 65 and over leave more often**: 38.5%, compared with 24.2% for younger customers.
- **Group plan customers stay.** Their churn rate is 6.5%, compared with 32.9% for customers without a group plan.
- **California stands out.** Its churn rate is 63.2%, while no other state is above 35%.

## 1. Overview: what is happening, and why?

![Overview dashboard: churn rate, churn reasons, contract types and churn by state](images/1-overview.png)

The two most common reasons for leaving are both about competitors: a better offer (17.1%) and better devices (16.8%). The third is about service: the attitude of the support person (11.5%).

Price matters less than you might expect. The whole Price category explains only 11.3% of churn.

Just over half of all customers (51.0%) are on month-to-month contracts, so they can leave easily when a competitor makes an offer.

On the map, California is the clear exception. It has only 68 customers in this data, though, so its rate deserves a closer look before anyone acts on it.

## 2. Age groups, payments and contracts: who is leaving?

![Age, group plan and contract dashboard](images/2-age-groups-payments-contracts.png)

**Age.** Churn stays between 22% and 27% from age 20 to 64, then rises to 33% for ages 65 to 69 and 44% for ages 70 to 74. The highest rate, 52% for ages 85 and over, comes from just 25 customers.

**Group plans.** Customers in a group pay less on average (22.66 a month, compared with 33.49) and churn far less. Only 1,521 of the 6,687 customers are in a group.

**Contracts.** Monthly customers have been with Databel for 17 months on average, compared with 48 months for yearly customers.

## 3. Insights: what do customer service calls tell us?

![Insights dashboard: customer service calls and extra charges by state](images/3-insights.png)

Customers who left had called customer service **2.40 times** on average. Customers who stayed had called **0.37 times**. The gap appears in every state, so repeated calls could be a useful early warning sign.

California breaks the pattern again. Its churned customers called only 0.86 times on average, so many of them left without first contacting support.

## What I would recommend

1. **Move month-to-month customers to longer contracts**, for example with a discount or a device upgrade.
2. **Compare offers and devices with competitors**, since these are the top two reasons for leaving.
3. **Follow up after repeated service calls**, and coach the support team on how it treats customers.
4. **Promote group plans**, especially to customers aged 65 and over.
5. **Investigate California separately** before spending money there.

These figures show which things go together with churn. They do not prove what causes it, so each idea should be tested on a small group first.

## How it was built

- **Power Query** to check and prepare the data
- **DAX measures** for churn rate, number of customers, churned customers and average charges
- **Calculated columns** using `IF()` and `SWITCH()` to flag churned customers and group contracts and data usage
- **Age bins** of five years
- **Maps, combo charts, a scatter chart, slicers and conditional formatting**

The main measure:

```dax
Churn Rate = DIVIDE([Number of Churned Customers], [Number of Unique Customers], 0)
```

## Notes

- The data is the Databel dataset from DataCamp's *Case Study: Analyzing Customer Churn in Power BI*. The dataset and the Power BI file are not included here.
- The second dashboard shows 6,120 service calls and the third shows 6,123. The difference comes from the account length slider, which is set to 1–75 months on the second page and leaves out the longest-standing customers.
