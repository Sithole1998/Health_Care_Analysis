# Health_Care_Analysis
An analysis of 54,966 hospital admissions records between May 2019 and May 2024, covering revenue, insurance providers, hospitals, patient age, length of stay, doctor workload, admission and admission risk.

# Objectives
The objective of the healthcare EDA Assignment was to explore a real world style healthcare admissions dataset with python and pandas. Clean the data, engineer new features, answer twenty questiona nd present the findings. 

# Dataset
The health care dataset contains 54,966 rows and 27 columns, one row per admission. 106 duplicated records were removed from the analysis. 
| Group | Columns |
|---|---|
| Patient | Name, Age, Gender, Blood Type, Age Group |
| Clinical | Medical Condition, Medication, Test Results, Admission Type |
| Stay | Date of Admission, Discharge Date, Length_of_Stay, Stay Category, Room Number |
| Provider | Doctor, Hospital, Insurance Provider |
| Financial | Billing Amount, Billing Bucket |
| Calendar | Admission_Day_Name, Admission_Month, Admission_Month_Name, Admission_Year, Day_Classification, season |
| Risk | Readmission_Flag, Risk_Level |

# Tool and Technology used
- Databricks 
- Python
- lovable

# Key Insights 
## Revenue over the years
- Revenue is flat across the different years. The four full years sit between R277M and R284M, a spread of about 2.4%. 2020 was the best full year. 2021 dipped by 2.4%, and 2022 and 2023 recovered less than 1% in total.
- 2019 and 2024 look low only because they are partial years. On a per-month basis they match the other years. May 2024 holds only 7 days of data.
- The average bill has not moved (about $25,400 to $25,800 every year). Revenue changes come from admission counts, not from price.
- With flat revenue and any cost inflation, margins shrink every year. Growth has to come from volume, case mix or pricing.

## Revenue by insurance provider
- Revenue is spread almost evenly, around 20% each. No single payer dominates, so the loss of one contract would be painful but not fatal. Cigna has the highest average billing amount of R25582 while UnitedHealthcare has the lowest average bill, about R220 below Medicare. Small, but worth a look when contracts are renewed.
- The gap between first and last is $7.8M, about 0.6% of total revenue. It is driven by admission counts, not by different prices.

## Top 10 best performing hospital by revenue
- Inc Brown has the highest average bill in the top 10 ($32,517), LLC Smith the lowest ($23,413).

## Admissions by age group
- Elderly patients constitute the largest group about 29.3% of admissions and R409M of revenue. Patients over 50 make up 51.7% of all admissions. This is followed by Seniors with approximately 22.4% od admission. - Teenagers constitute the lowest group of admission(116 admissions) and there are no children under 13. This is an adult-care dataset.

## Length of Stay
Average stay: 15.5 days. Median: 15 days. Range: 1 to 30 days. Average stay by year has not changed it ranges between 15.4 to 15.8 days across the years. Stays are very long. Three in four admissions last more than a week. Typical acute-care hospital stays are around 4 to 6 days, so 15.5 days is roughly three times the usual benchmark. Longer stays do not earn more. The correlation between length of stay and bill is effectively zero (-0.005). A 2-day stay and a 25-day stay bill about the same R25,600. That makes long stays expensive for the hospital. A 3-day stay earns about R8,500 per day; a 25-day stay earns about R1,000 per day while using the same bed, staff and supplies. Long stays also reduce capacity. The 851,934 bed-days in the data would serve about twice as many patients if the average stay were 8 days.

## Revenue by medical Conditions and risk of readmission
Diabetes brings in the most revenue (R236.5M) and Cancer the least (R229.9M). The gap is R6.6M, under 3%. Obesity has the highest average bill ($25,859) and is tied with Asthma for the highest readmission rate (about 28.1%). Obesity also generates the most revenue from readmissions ($66.8M). Arthritis has the lowest readmission rate (26.9%).

## Admission type and medication
Two thirds of admissions are unplanned (Urgent or Emergency). Emergency cases have the highest readmission rate. Emergency admissions do not bill more than elective ones, although they normally cost more to deliver. By medication, Lipitor has the lowest readmission rate (26.6%) and Ibuprofen the highest (28.3%).

## Timing
Admissions are flat across the week: 7,781 (Monday) to 7,913 (Tuesday). Weekends are as busy as weekdays, so weekend staffing should match weekday staffing. By month, August (4,785) and July (4,765) are the busiest and February (4,210) the quietest. The spread is small once month length is taken into account. By season, Winter leads with 14,200 admissions and R363.5M. The `season` column uses Southern Hemisphere seasons (June to August is Winter). 

## Billing
22,460 admissions (40.9%) are in the "Very High" billing bucket (R30,000 and above); 10,037 (18.3%) are "Low" (under R10,000). Bills range from R9.24 to R52,764. 316 admissions were billed under R1,000, which is implausibly low for a hospital stay and should be audited.

## Admission by gender 
Gender is evenly split: 27,496 male and 27,470 female, with near-identical revenue and readmission rates.

# Recomemendations 
- Reduce length of stay: At 15.5 days, stays are about three times the usual benchmark and earn no extra revenue. Introduce discharge planning from day one, daily review of patients staying beyond 7 days, and step-down or home-care options. Cutting the average to 10 days would free about 300,000 bed-days over the period.
- Review pricing for long stays: Bills do not rise with the number of days. Check whether contracts are flat-fee per case; if so, either shorten stays or negotiate per-day components for stays beyond a threshold.
- Plan around the elderly: People over 50 are more than half of admissions and the elderly are the largest single group. Invest in geriatric care, chronic-disease management and preventive outpatient programmes to reduce unplanned admissions.
- Find new sources of growth: Revenue has been flat since 2020. Options are more elective volume, higher-value service lines, and better rates at renewal. UnitedHealthcare has the lowest average bill and is the first contract to review.
- Audit billing: Investigate the 316 bills under $1,000 and the 106 missing amounts, and check why cancer care bills less than every other condition.


