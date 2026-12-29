<p align="center">
  <img width="400" alt="RowHealth Orange-Blue Arc Logo" src="https://github.com/user-attachments/assets/26914e5d-9acc-4b1e-b29f-f7418739a274" />


# <p align="center"> Marketing Campaign Analysis

Founded in 2016, Row Health is a medical insurance company that serves thousands of customers throughout the United States. In 2019, they launched a new set of marketing campaign categories spanning topics such as wellness tips, plan affordability, and preventative care. Row Health customers can sign up for 4 different plans: bronze, silver, gold, and platinum, each with different premiums and claim coverage rates.

Row Health has hired a new data team to assist them in strategizing their marketing budget for the year. The company aims to build a more robust understanding of these campaign categories and how they relate to signups and subsequent patient claims.

As a data analyst contracting with Row Health, this analysis will be hinged on providing a dynamic visual deliverable to enable the marketing team to self-serve insights and regular-cadence reporting. In this particular report, the data team was tasked with investigating a relationship between existing cutomer behavior, and marketing campaigns, i.e. the relationship between customer claims and marketing.

There are three main tables referenced, with the Entity Relationship Diagram (ERD) below:

<img width="800" alt="image" src="https://github.com/user-attachments/assets/f18a7c2e-dbc9-443f-a793-b0cf0fe10a13" />

## Insights Summary 

**In order to evaluate campaign performance, we focused on the following key metrics:**

**Signup Rate**: The percent of people who see a campaign and subsequently sign up for a Row Health plan.  
**Cost per Signup**: The average dollars spent in order to acquire a signup from each campaign.  
**Click through Rate:** The percent of people who see a campaign and click on the associated link.  

**Signup Rate**

Across campaign categories, Health for All campaigns had the best-performing signup rate (2.9%) and the second-highest number of signups (3.5K).
This high signup rate is due to the Health Awareness campaign type, which had by far the highest signup rate across all campaign types (3.72%).
Interestingly, the category with the highest number of signups - #HealthyLiving - had a comparably low signup rate at 0.3%.

**Click through Rate**

Across categories, Health for All and Benefit Updates performed nearly 3-4x better than the average CTR at 36% and 22%, respectively.
Within the two categories with high CTR, product promotion-based campaigns had relatively low CTR (0% and 7%).
Family Coverage Plan had high impressions but no clicks - this needs to be investigated and could be due to missing data or issues with the campaign.

**Cost per Signup**

Across campaign categories, Golden Years Security had by far the highest cost per signup ($124), as well as the lowest number of signups (23), compared to an average of $2.2.
Within the two campaign categories with highest cost per signup, info-based campaign types (like offers and policy info) drove high costs per signup.
Some COVID-based campaigns also had abnormally high CACs at $1.2-$1.3K.

## Recommendations

1. **Move about $10K into Health For All.** Take it from Golden Years Security, Benefit Updates, Affordable Plans, and Family Coverage Plan. Health For All has only received about $2.1K, so increase spend in stages and confirm that the signup rate holds at a larger scale.
2. **Test a larger #CoverageMatters budget.** It pairs a low cost per signup with below-average claims ($228 per claim).
3. **Tighten #HealthyLiving targeting.** Keep it for brand awareness, but aim to improve its 0.28% signup rate before adding budget.
4. **Review Compare Health Coverage with the claims team.** Compare claim costs with premiums by plan before scaling it.
5. **Fix two funnel gaps.** Find out why Benefit Updates clicks do not become signups, and restore click tracking for Family Coverage Plan.

## Process-Driven Documentation and Deliverables

- Completed Tableau dashboard can be accessed [here](https://public.tableau.com/views/RowHealthDashboard_17985585237860/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
- High-level and data driven insights can be found below
- In this project, a stakeholder powerpoint was created, and a presentation was arranged for the claims management and marketing teams (full presentation available upon request)

<img width="2798" height="2998" alt="Dashboard 1" src="https://github.com/user-attachments/assets/cd18d41e-68eb-4442-910e-cd8c26f97908" />


