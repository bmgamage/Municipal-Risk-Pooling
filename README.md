# Municipal-Risk-Pooling
A portfolio of exploratory analysis into national datasets detailing natural disaster financial losses with the purpose of identifying funding gaps and potential risk transfer mechanisms.
Overview:
With changes in eligibility requirements for U.S. municipalities qualifying for FEMA Public Assistance, we want to better understand existing and potential gaps in natural disaster financial recovery. The ultimate goal is to design a nationwide municipal risk pool managed by municipalities themselves to serve as an external funding source. Much of the work completed thus far has looked at how the federal dispersal system currently functions and how funds are distributed across different hazard types, counties, etc.


What's in this repository:
1. femapa_cleaning_and_eda.ipynb : Cleans "FEMA Public Assistance Funded Projects" data and explores hazard, county, and state-level trends.
2. nyfed_cleaning_and_eda.ipynb : Cleans "Losses from Natural Disasters" data provided by the Federal Reserve Bank of New York and examines event severity, geographic exposure, etc.
3. threshold_impacts.ipynb : Explores changes in Public Assistance project eligibility requirements over time, tests against projected 2027 threshold levels.


Data Sources:
Data | Link | Save As
1. Public Assistance Funded Project Details | OpenFEMA (https://www.fema.gov/openfema-data-page/public-assistance-funded-projects-details-v2) | 'data/raw/PublicAssistanceFundedProjectDetailsData.csv'
2. Losses from Natural Disasters | Federal Reserve Bank of New York (https://www.newyorkfed.org/research/policy/natural-disaster-losses/#overview) | 'data/raw/lnd_full_clean_2025-12-31.csv'
3. National Risk Index County Table | FEMA NRI (https://www.fema.gov/flood-maps/products-tools/national-risk-index) | 'data/raw/NRI_Table_counties.csv'
4. Census County Population Estimates | Census Bureau (https://www.census.gov/data/tables/time-series/demo/popest/2020s-counties-total.html) | 'data/raw/countypopestimates25.csv'
5. Per Capita Impact Indicator and Project Thresholds | FEMA (https://www.fema.gov/assistance/public/tools-resources/per-capita-impact-indicator) | 'data/raw/fema_thresholds_by_fy.csv'

   *Each of the data files above should be saved in a csv format*
   *These data files are too large to be uploaded into the repository, download each one and save them into folders as named above*


Methods and Assumptions:
- Projects denoted as "statewide" are kept but not assigned to a specific county.
- The threshold analysis excludes COVID-19 biological disaster declarations due to their size.
- Thresholds prior to 2004 use CPI to estimate.
- Per-capita tests use 2025 Census county population estimates for each disaster year, so historical results are treated as approximate.


Limitations:
- For an effective risk pooling design, we need more information on the natural disaster recovery projects that haven't been historically funded.
- Funding obligations and project amounts are still being updated as time passes for more recent disasters.
- Biological disasters make up a large portion of financial losses, so it is important to understand how this can potentially skew data and should be excluded from analysis in some cases.
- For the NY Fed data, county losses are estimated as they're allocated from larger areas.
- A direct comparison of NY Fed and FEMA PA data may be misleading as losses from the Fed are sourced from event reports and estimates not necessarily provided to FEMA. 
