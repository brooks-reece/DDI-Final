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

### **Confusion Matrices by Model**

![](Visualizations/Confusion_Matrix_for_Random_Forest_Classifier_Model.png)

![](Visualizations/Confusion_Matrix_for_XG_Boost_Classifier_Model.png)

![](Visualizations/Confusion_Matrix_for_Logistic_Regression_Model.png)

### **Error Analysis by Model**

![](Visualizations/Error_Analysis_by_Model.png)

### **Performance Comparison of Models**

![](Visualizations/Evaluation_Metrics_for_each_model.png)

### **Permutation Importance of Top Performing Models**

![](Visualizations/Permutation_Importance_Random_Forest_and_XGBoost_Classifiers.png)

### **Feature Importances of XG Boost Model**

![](Visualizations/Top_6_Feature_Importances_XGB.png)


### **Diving Deeper into FH_char12 and OH_DLLchar2f**

![](Visualizations/Feature_Distribution_FH_char12.png)

![](Visualizations/Feature_Distribution_OH_DLLchar2.png)

### **Probability of Malware Based on Combination of FH_char12 and OH_DLLchar2**

![](Visualizations/Probability_of_Malware_based_on_FH_Char12_and_OH_DLLchar2_Interaction.png)

### **Subsystems**

![](Visualizations/Distribution_of_Subsystems.png)

#### **File Entropy by Subsystem**

![](Visualizations/File_Entropy_vs_Subsystem.png)

#### **FH_char12 for NoPacker Files in Subsystem 2**

![](Visualizations/FH_char12_distribution_for_nopacker_files.png)

### **Filesize: Benign vs. Malware**

![](Visualizations/Violin_Plot_of_FileSize_by_Class.png)

### **The "Big Three" Malware Packers**

![](Visualizations/The_Big_Three_Packers.png)

### **Shapley Additive Explanation Plots by Model**

#### ***XGBoost Classifier***

![](Visualizations/Shapley_Additive_Explanations_(SHAP)_for_XG_Boost_Classifier_Model.png)

#### ***Random Forest Classifier***

![](Visualizations/Shapley_Additive_Explanations_(SHAP)_for_Random_Forest_Classifier_Model.png)

#### ***Logistic Regression***

![](Visualizations/Shapley_Additive_Explanations_(SHAP)_for_Logistic_Regression_Model.png)

---

# Additional Findings to Explain:

### **Size of Stack Reserve: Benign vs. Malware**

![](Visualizations/Feature_Distribution_Size_Of_Stack_Reserve.png)

### **Size of Heap Reserve: Benign vs. Malware**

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