# Background Overview
Breast cancer is the most commonly diagnosed cancer among women in Hong Kong. The battle with breast cancer could be tough and long, comes along with the unpredictable bills could make the journey even harder. The cost for breast cancer treatment varies on the cancer stage and type. The age, family history and health background also play an important part of picking the most suitable treatment for a patient. To plan ahead of the unpredictable, starting an insurance plan could be one of the ways. We are told in order to get the most benefits out of the insurance plan we should start as early as possible. A question floats with this saying, does the accumulated premiums over the years really offsets the treatment cost when it happens?

In this project, a dashboard is created for showing top 10 cancer types in female, the breast cancer incidence rate and mortality rate by age groups, stage distribution of first diagnosis and the estimated treatment cost benchmarks vs accumulated premiums comparison. The dashboard could be used as a benchmark for potential customer and competitive analysis for the insurance product team.

### Assumptions and Caveats:
1. Each VHIS plan has different reimbursement policies, full treatment costs may not fully covered by the selected plan. The dashboard shows high level comparison for reference only. More detailed information should be gathered and understood before joining any plan.
2. Treatment costs shown are model-based estimates that drawn from Hao Z et al., BMJ Public Health 2026 (https://doi.org/10.1136/bmjph-2025-004452), and may vary from patient to patient. The estimates should be read as reference rather than definitive.
3. The survival statistics include relative survival by stage for breast cancer diagnosed during 2010-2017, with follow-up to 2019. This is the most updated report published by Hong Kong Cancer Registry, Hospital Authority.

### Sources:
**Overview of Hong Kong Breast Cancer Statistics (Aug 2026)**

https://www3.ha.org.hk/cancereg/pdf/factsheet/2024/breast_2024.pdf

**The First Report of Stage-specific Survival of  Breast and Colorectal Cancers in Hong Kong (2019)**

https://www3.ha.org.hk/cancereg/pdf/survival/Stage-specific%20Survival%20of%20BRC%20and%20CRC%20in%20HK.pdf

**Cancer Statistics Query Systems - Incidence Rate & Mortality Rate for Breast Cancer**

https://www3.ha.org.hk/cancereg/allages.asp

**Real-world evidence of mammography screening from the Hong Kong Breast Cancer Registry: a cost minimisation analysis of 15 144 patients with breast cancer (May 2026)**

https://bmjpublichealth.bmj.com/content/4/2/e004452

**Standard Premiums of the Voluntary Health Insurance Scheme Certified Plans (Nov 2026)**

https://data.gov.hk/en-data/dataset/hk-hhb-hhbvhis-vhis-standard-premium/resource/b6550769-8730-4f2c-9f52-c3041e4e7174

# Data Manipulation
Python is used to extract premiums information from the VHIS **Standard Premiums** JSON file, certification no, company name, plan name, age, female non-smoker premium.

Data is aggregated by plan name to show the running premium of a selected age range from the dashboard filter.

[Jupyter Notebook Run](https://github.com/mugendata/3_VHIS_breastCancerCost/blob/main/vhis_standard_plan_premiums.ipynb)

# Insights
To interact with the Cumulative VHIS Premiums vs. Estimated Treatment Cost Benchmarks chart please click here: https://public.tableau.com/app/profile/l.chan/viz/VHISPremiumVSBreatCancerTreatmentCostinHongKong/Dashboard1#1

![alt text](https://github.com/mugendata/3_VHIS_breastCancerCost/blob/main/img/breastCancer_VHIS_dashboard.png)
