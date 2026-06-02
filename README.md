# Modeling Tornado Injury Severity with Machines Learning
## Overview
This project uses machine learning and geospatial data to predict tornado injury severity in the United States. By combining NOAA tornado records with U.S. Census population density data and National Land Cover Database (NLCD) information, I built a multiclass classification model that predicts whether a tornado will result in:
- No injuries
- Minor injuries (1-9)
- Severe injuries (10+)

The goal is to better understand which environmental and spatial factors contribute to tornado-related injuries and how predictive modeling can support disaster preparedness efforts.

---
## Technologies Used
### Language & Tools
- R
- XGBoost
- caret
- SHAP
- sf
- terra
- exactextractr
- dplyr
- ggplot2
### Data Sources
- NOAA Storm Events Database
- U.S. Census Bureau
- National Land Cover Database (NLCD)
---
## Project Workflow
1. Collected tornado event data from NOAA.
2. Integrated county-level population density from U.S. Census data.
3. Extracted surrounding land cover information using NLCD rasters.
4. Engineered temporal and spatial features.
5. Trained and tuned XGBoost classification models.
6. Evaluated model performance using Kappa, F1-score, and confusion matrices.
7. Interpreted model predictions using SHAP values.
---
## Results
- Achieved 0.71 Macro F1 Score on the test dataset.
- Identified tornado path length, path width, population density, and geographic location as the strongest predictors of injury severity.
- Found that class weighting did not improve model performance, suggesting feature overlap between injury classes was a larger challenge than class imbalance.
- Demonstrated the value of combining environmental and demographic data for disaster impact modeling.
---
## What I Learned
Through this project, I gained experience in:
- Geospatial data processing
- Feature engineering
- Imbalanced classification problems
- Hyperparameter tuning
- Model explainability with SHAP
- Integrating multiple large public datasets into a single machine learning pipeline
---
## Future Improvements
- Incorporating weather and radar data
- Adding socioeconomic and housing variables
- Using more granular population estimates
- Developing an interactive dashboard for emergency planning applications

