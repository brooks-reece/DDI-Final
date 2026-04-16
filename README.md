# Malware Classification: Analysis and Machine Learning Modeling

# **Background**
---
Reference beginning of sciencedirect paper and give an abstract/background similar but more concise

# **Dataset Overview**
---
Talk about rows and columns and where dataset came from and the "disclaimer" I wrote on the Word doc

# **Model Setup**
---
Reference 4.2 of sciencedirect paper
Talk about using scikitlearn library, numpy, pandas, etc.
Then talk about each of the 3 models I used
Go into detail about GridSearch, SHAP, Permutation Importance, Feature Importance, etc.
Figure out how to get feature importance results into clean graphs to place here

![](Visualizations/Confusion_Matrix_for_Random_Forest_Classifier_Model.png)

![](Visualizations/Confusion_Matrix_for_XG_Boost_Classifier_Model.png)

![](Visualizations/Confusion_Matrix_for_Logistic_Regression_Model.png)

![](Visualizations/Error_Analysis_by_Model.png)

![](Visualizations/Evaluation_Metrics_for_each_model.png)

![](Visualizations/Permutation_Importance_Random_Forest_and_XGBoost_Classifiers.png)

![](Visualizations/Top_6_Feature_Importances_XGB.png)

![](Visualizations/Feature_Distribution_FH_char12.png)

![](Visualizations/Feature_Distribution_OH_DLLchar2.png)

![](Visualizations/Probability_of_Malware_based_on_FH_Char12_and_OH_DLLchar2_Interaction.png)

![](Visualizations/Distribution_of_Subsystems.png)

![](Visualizations/File_Entropy_vs_Subsystem.png)

![](Visualizations/FH_char12_distribution_for_nopacker_files.png)

![](Visualizations/Violin_Plot_of_FileSize_by_Class.png)

![](Visualizations/The_Big_Three_Packers.png)

![](Visualizations/Shapley_Additive_Explanations_(SHAP)_for_XG_Boost_Classifier_Model.png)

![](Visualizations/Shapley_Additive_Explanations_(SHAP)_for_Random_Forest_Classifier_Model.png)

![](Visualizations/Shapley_Additive_Explanations_(SHAP)_for_Logistic_Regression_Model.png)

Additional Findings to Explain:

![](Visualizations/Feature_Distribution_Size_Of_Stack_Reserve.png)

![](Visualizations/Feature_Distribution_Size_Of_Heap_Reserve.png)

# **Result Analysis**
---
Reference 4.3 of sciencedirect paper
Touch on results of each model and best hyperparameters of each by use of GridSearch
Talk about top 4-5 feature importances and what they mean, as well as the top 3 packer types and what a packer means

# **Conclusions**
Reference section 5 of sciencedirect paper

# **References**
Cite the sciencedirect paper
Cite the tech-zealots website (research about malware done here)