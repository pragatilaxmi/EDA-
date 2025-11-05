Alzheimer’s Disease and Healthy Aging – Exploratory Data Analysis
Overview

This project performs an Exploratory Data Analysis (EDA) on Alzheimer’s Disease and Healthy Aging dataset (2015–2024) obtained from the Centers for Disease Control and Prevention (CDC). The study aims to understand the causes, regional trends, and risk factors contributing to Alzheimer’s, aligning with UN SDG 3: Good Health and Well-Being.

Objectives

1.Understand the fundamental aspects and progression of Alzheimer’s disease.

2.Identify key risk factors such as genetics, lifestyle, and aging.

3.Perform regional analysis to determine the most affected U.S. areas.

4.Correlate preventive health measures (vaccines, screenings, lifestyle) with disease prevalence.

5.Suggest strategies for promoting healthy aging and reducing Alzheimer’s risk.

Dataset Information

1.Source: CDC Behavioral Risk Factor Surveillance System (BRFSS)
2.Period Covered: 2015–2024
3.Shape: 250,936 rows × 31 columns
4.Target Variable: Data_Value – number of people affected by Alzheimer’s disease

Key Attributes

1.Location Data: LocationAbbr, LocationDesc, Geolocation

2.Time Period: YearStart, YearEnd

3.Health Metrics: Data_Value, Low_Confidence_Limit, High_Confidence_Limit

4.Demographics: Stratification1 (Age Group), Stratification2 (Gender Group)

5.Categories: Class, Topic, Question

Methodology
1.Data Cleaning – Removed duplicates, handled null values using mean imputation.

2.Feature Selection – Selected important attributes for analysis.

3.Outlier Detection – Applied IQR method for accurate results.

4.Statistical & Visual Analysis – Conducted geographic, gender, and cause-effect analysis using visual plots.

5.Regression Analysis – Explored relationships between variables to identify major influencing factors

Insights

1.Highest Alzheimer’s prevalence found in Northeast, South, and Midwest U.S. regions.

2.Aged populations have significantly higher risk.

3.Preventive health factors like regular vaccines, cholesterol checks, and physical activity reduce incidence.

4.Gender differences are minimal, but Hispanic populations show higher susceptibility.

Conclusion

The analysis highlights that healthy aging, preventive care, and lifestyle improvement can significantly lower Alzheimer’s risk. Public health interventions should focus on early screenings, caregiver support, and awareness programs in highly affected regions.

Tools & Technologies

1.Python (Jupyter Notebook)

2.Libraries: pandas, numpy, matplotlib, seaborn

3.Visualization Tools: PowerPoint, Charts, Graphs
Authors


Pragatilaxmi Itigowni – Data Analysis, Visualization, Documentation

Team F1 (4FE02) – Collaborative Contributors

Guided by: Prof. Neha T

SDG Alignment

Goal 3 – Good Health and Well-Being

Ensure healthy lives and promote well-being for all at all ages by reducing non-communicable disease mortality through prevention and treatment.
