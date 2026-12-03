# intern_project
not FORECASTING
đồ án tốt nghiệp + thực tập
intern_project

## all source code in `project_cleaned.ipynb` 
* file `project_cleaned.ipynb` hoàn thiện project, bao gồm EDA, trainning model ML và evaluate, result.
* read this file `after_defense_2026_ICT_Bachelor_Thesis.pdf` for further analysis.


# testing_multiple_way_to_EDA including 3 files:

## EDA-5-class
* Tạo Rating_Class Mapping 21 class xuống 6 class
* EBIT Margin, Operating Margin, Pre-Tax Profit Margin


## eda-5-class-ver2.1
* train_test_split, outlier, scaler Training set, SMOTE, build model 
* f1-score thấp: 0.62(lightGBM), 0.00(randomforest). đang tìm cách tối ưu. 
* drop CIK, Rating, Binary Rating
* xử lý Outlier: RobustScaler
 
## 6-class-ver2.1.ipynb
