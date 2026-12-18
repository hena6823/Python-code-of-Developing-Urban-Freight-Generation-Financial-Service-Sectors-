Urban Freight Generation Modelling for the Financial Services Sector in Addis Ababa, Ethiopia

Spatial and Statistical Modelling of Freight Production and Freight Attraction

Research Project | Road and Transport Engineering | Urban Freight Transportation

1. Project Overview

This repository presents the Python-based statistical and spatial modelling of urban freight generation in the financial services sector of Addis Ababa, Ethiopia.

The research investigates the factors influencing freight production (FP) and freight attraction (FA) among financial service establishments. It applies statistical regression, exploratory data analysis, generalized additive modelling, and spatial econometric techniques to examine the relationship between establishment characteristics, geographical location, and annual freight generation.

Unlike conventional transport modelling approaches that primarily emphasize employment-based relationships, this research examines establishment characteristics, including:

Number of years in operation.

Number of employees.

Gross floor area (GFA).

The study also incorporates the geographical distribution of establishments to investigate spatial variations in freight generation.

The overall objective is to develop and evaluate appropriate statistical and spatial approaches for estimating urban freight generation in service-sector establishments.

2. Research Objectives

The main objectives of the project are:

To investigate the relationship between establishment characteristics and urban freight production and attraction.

To conduct exploratory data analysis and examine correlations among explanatory variables.

To estimate and evaluate multiple linear regression models for freight generation.

To investigate nonlinear relationships using Generalized Additive Models (GAMs).

To examine geographical variations in freight generation using Geographically Weighted Regression (GWR).

To investigate spatial dependence using Spatial Autoregressive Models (SAR) and Spatial Error Models (SEM).

To evaluate model performance using independent training and testing datasets.

To examine spatial autocorrelation in model residuals using Moran's I.

To identify appropriate modelling approaches for financial-sector urban freight generation.

3. Study Area

Addis Ababa, Ethiopia

The research focuses on financial service establishments distributed across Addis Ababa.

The geographical coordinates of the surveyed establishments are processed and converted from degrees, minutes, and seconds (DMS) into decimal degrees and projected coordinates.

The projected coordinates are used for geographical distance calculations, spatial weighting, and geographically weighted regression.

4. Dataset Description

The analysis uses establishment-level survey data collected from financial service establishments.

The dataset contains information on freight generation, establishment characteristics, and geographical coordinates.

4.1 Dependent Variables

Variable

Description

Unit

Quantity of FP

Annual Freight Production

Ton/year

Quantity of FA

Annual Freight Attraction

Ton/year

Freight Production (FP): Represents the quantity of freight generated and dispatched by an establishment.

Freight Attraction (FA): Represents the quantity of freight received by an establishment.

4.2 Independent Variables

Variable

Description

Unit

Number of years

Establishment operational age

Years

Number of Employees

Total number of employees

Persons

Gross floor Area (GFA)

Physical floor area of the establishment

m²

Easting

Geographical coordinate field

DMS input

Northing

Geographical coordinate field

DMS input

The explanatory variables are used according to the specification of each statistical or spatial model.

Important: Easting and Northing are geographical variables, not ordinary explanatory variables in the GAM specifications. They are used to represent geographical location in GWR and spatial-weight construction.

The original survey dataset is not included in this repository. Users must provide an authorized copy of the dataset to reproduce the analysis.

5. Methodology and Analytical Framework

The research follows a systematic analytical framework consisting of data preparation, exploratory analysis, statistical modelling, spatial modelling, and model evaluation.

5.1 Data Preparation and Exploratory Data Analysis

The initial stage involves examining the dataset and preparing the variables for statistical analysis.

The procedures include:

Importing the survey dataset using Pandas.

Examining dataset structure and descriptive statistics.

Checking missing observations.

Identifying duplicated observations.

Reviewing variable distributions.

Examining relationships between explanatory variables and freight generation.

5.2 Correlation Analysis

Pearson correlation analysis is used to examine the strength and direction of linear relationships among the explanatory variables.

Correlation heatmaps are generated separately for freight production and freight attraction.

The analysis also helps identify potential multicollinearity among explanatory variables before regression modelling.

5.3 Multiple Linear Regression (OLS)

Ordinary Least Squares (OLS) multiple linear regression is applied to investigate the relationship between establishment characteristics and annual freight generation.

The general model specification is:

[
Y_i = \beta_0+\beta_1X_{1i}+\beta_2X_{2i}
+\beta_3X_{3i}+\varepsilon_i
]

Where:

(Y_i) = Annual freight production or attraction.

(\beta_0) = Regression intercept.

(X_1) = Number of years in operation.

(X_2) = Number of employees.

(X_3) = Gross floor area.

(\varepsilon_i) = Random error term.

The analysis includes:

Regression coefficient estimation.

Statistical significance testing.

Standard errors and confidence intervals.

Model performance evaluation.

Variance Inflation Factor (VIF) analysis.

Residual normality assessment.

Heteroscedasticity assessment.

Functional form assessment using the Ramsey RESET test.

5.4 Generalized Additive Models (GAM)

Generalized Additive Models are incorporated to investigate potentially nonlinear relationships between establishment characteristics and freight generation.

Two GAM specifications are included:

Model 1: Gaussian GAM with Identity Link

This model investigates freight generation using a Gaussian distribution and identity link function.

Model 2: Gamma GAM with Log Link

This model investigates positive freight-generation quantities using a Gamma distribution and logarithmic link function.

The GAM specifications incorporate smooth functions to capture nonlinear relationships between explanatory variables and freight generation.

5.5 Geographically Weighted Regression (GWR)

Geographically Weighted Regression is used to investigate spatially varying relationships between establishment characteristics and freight generation.

Unlike conventional regression models, GWR allows regression coefficients to vary geographically across the study area.

The analysis includes:

Conversion of geographical coordinates.

Spatial coordinate projection.

Bandwidth selection.

Local regression coefficient estimation.

Geographical variation analysis.

Out-of-sample prediction.

5.6 Spatial Econometric Models

The research incorporates spatial econometric models to investigate the influence of geographical dependence on freight generation.

The implemented model specifications include:

Model

Description

SAR (Level)

Spatial Autoregressive Model

SEM (Level)

Spatial Error Model

Log-SAR

Spatial Autoregressive Model using logarithmic transformation

Log-SEM

Spatial Error Model using logarithmic transformation

The spatial models use geographical proximity to construct spatial weights.

A K-Nearest Neighbors (KNN) spatial weighting approach is incorporated, with eight nearest neighbors specified in the modelling configuration.

The spatial models are evaluated using both level and logarithmic specifications.

5.7 Spatial Autocorrelation Analysis

Moran's I is incorporated to examine spatial autocorrelation in model residuals.

The diagnostic analysis considers residuals from the implemented GAM, GWR, SAR, SEM, Log-SAR, and Log-SEM models, where applicable.

Moran's I helps determine whether residual values exhibit:

Positive spatial autocorrelation.

Negative spatial autocorrelation.

No statistically significant spatial autocorrelation.

This analysis provides additional information about whether spatial patterns remain unexplained after model estimation.

6. Model Evaluation

The predictive performance of the models is evaluated using a common training and testing framework.

The notebook specifies:

Training dataset: 80%.

Testing dataset: 20%.

Random state: 42.

The following evaluation metrics are incorporated:

Metric

Description

Preferred Direction

MAE

Mean Absolute Error

Lower

RMSE

Root Mean Squared Error

Lower

R²

Coefficient of Determination

Higher

Model comparison is conducted using predictive performance, coefficient estimates, statistical significance, and relevant spatial diagnostic results.

A model should not be selected solely because it produces a high R². Its statistical assumptions, explanatory structure, and residual behaviour must also be considered.

7. Software and Technologies

The project is developed using Python and its scientific computing and spatial analysis libraries.

Software / Library

Application

Python

Main programming language

Jupyter Notebook

Interactive computational environment

NumPy

Numerical computations

Pandas

Data management and processing

Matplotlib

Data visualization

Seaborn

Statistical visualization

SciPy

Statistical and numerical analysis

Statsmodels

Statistical regression and diagnostics

Scikit-learn

Data splitting and model evaluation

PyGAM

Generalized Additive Models

MGWR

Geographically Weighted Regression

PySAL

Spatial econometric analysis

Libpysal

Spatial weights construction

ESDA

Exploratory Spatial Data Analysis and Moran's I

PyProj

Geographical coordinate transformation

8. Repository Structure

The recommended repository organization is:

Urban-Freight-Generation-Model/
│
├── README.md
│
├── notebooks/
│   └── Final Revised Financial.ipynb
│
├── data/
│   └── README.md
│
├── results/
│   ├── regression_results/
│   ├── spatial_model_results/
│   ├── model_comparison/
│   └── spatial_diagnostics/
│
├── figures/
│   ├── correlation_heatmaps/
│   ├── exploratory_analysis/
│   └── spatial_visualizations/
│
├── requirements.txt
│
└── LICENSE

This is a recommended organizational structure; directories should be created when the corresponding files are added.

9. Installation and Requirements

9.1 Clone the Repository

git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git

Navigate to the project directory:

cd YOUR-REPOSITORY

9.2 Create a Conda Environment

conda create -n freight-model python=3.11

Activate the environment:

conda activate freight-model

9.3 Install Required Libraries

pip install numpy==1.26.4 pandas==2.2.3
pip install scipy matplotlib seaborn statsmodels
pip install scikit-learn pyproj pygam
pip install mgwr libpysal esda spreg
pip install jupyter notebook

9.4 Launch Jupyter Notebook

jupyter notebook

Open the financial services modelling notebook and execute the analysis cells in their intended order.

10. Running the Analysis

Before executing the notebook, ensure that the survey dataset is available locally.

Update the dataset path in the notebook:

FILE_NAME = "path/to/Final Financial Survey Data.csv"

For example:

FILE_NAME = r"C:\Your-Directory\Final Financial Survey Data.csv"

Ensure that the dataset contains the required dependent variables, explanatory variables, and geographical coordinate fields.

The notebook contains the following main analytical components:

Dataset inspection and preparation.

Descriptive statistical analysis.

Correlation analysis and heatmaps.

Multiple linear regression.

Regression diagnostics.

Gaussian GAM.

Gamma GAM with log link.

Geographically Weighted Regression.

SAR and SEM.

Log-SAR and Log-SEM.

Moran's I spatial autocorrelation analysis.

Model performance comparison.

Exporting selected analytical results.

Some later modelling cells depend on objects created by preceding cells. Execute the notebook sequentially and verify the required variables before running individual model sections.

11. Expected Outputs

The analysis is designed to generate the following outputs:

Descriptive statistical summaries.

Pearson correlation matrices.

Freight production and attraction correlation heatmaps.

OLS regression coefficients and statistical significance results.

VIF diagnostic results.

Regression performance metrics.

GAM model estimates and predictions.

GWR coefficient estimates and predictions.

SAR and SEM model estimates.

Log-SAR and Log-SEM predictions.

Moran's I spatial autocorrelation results.

Comparative model performance results.

Exported CSV files containing selected model results.

The actual numerical findings should be obtained by executing the notebook with the corresponding survey dataset.

12. Research Significance and Transport Engineering Applications

The project contributes to the understanding of urban freight generation in service-oriented urban economies.

Its potential applications include:

Urban Freight Planning: Improving the estimation of freight quantities generated and received by financial service establishments.

Transport Demand Assessment: Supporting the incorporation of freight-related demand into urban transport planning and traffic impact assessments.

Road Infrastructure Planning: Providing information that can contribute to road capacity assessment and the planning of appropriate freight access facilities.

Loading and Unloading Facilities: Supporting the consideration of establishment-level freight activity in loading and unloading space planning.

Spatial Transport Planning: Identifying geographical variations in freight generation that may inform localized transport infrastructure and service planning.

Evidence-Based Policy Development: Supporting more comprehensive urban freight management strategies for service-sector establishments.

13. Limitations and Reproducibility

The following considerations are important when reproducing the research:

The original survey dataset is not publicly included in this repository.

Reproduction requires access to the corresponding establishment-level data.

The dataset must retain the variable names expected by the notebook.

Geographical coordinates must be provided in the expected format.

Model outputs may depend on the selected explanatory variables and data-cleaning procedures.

The spatial models depend on the construction of appropriate geographical weights.

Model comparisons should use consistent data partitions and clearly documented specifications.

Statistical diagnostic results should be interpreted according to the assumptions and implementation of each test.

14. Academic Context

This repository supports MSc research in Road and Transport Engineering, focusing on the development of urban freight generation models for service-sector establishments in Addis Ababa, Ethiopia.

The broader research investigates accommodation, food and beverage, and financial service sectors, with particular attention to the characteristics of establishments that influence freight production and attraction.

This repository documents the financial services component of that research.

15. Henock Meseret 

Research Area: Urban Freight Generation Modelling

Study Area: Addis Ababa, Ethiopia

Academic Field: Road and Transport Engineering

Programming Language: Python

Research Focus: Statistical Modelling, Spatial Econometrics, and Urban Freight Transportation

16. Citation

If you use this repository in academic research, please acknowledge the original research and cite the associated thesis or publication when available.

Suggested citation format:

Henock (2026). Developing an Urban Freight Generation Model for Accommodation, Food, and Financial Service Sectors for the Case of Addis Ababa. 

MSc Thesis, Road and Transport Engineering.

Replace the author and year with the final bibliographic details before publication.

17. License

Specify the appropriate open-source license before distributing the code.

If the repository is intended for academic research and collaboration, an MIT License may be considered for the code, subject to the author's rights and any institutional requirements.


