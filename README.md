# Malware Classification: Analysis and Machine Learning Modeling

# **Background**
---
Malware — short for malicious software — refers to any program or file intentionally designed to disrupt, damage, or gain unauthorized access to a computer system. It encompasses a wide range of threats, including viruses, trojans, ransomware, spyware, and worms, each capable of causing significant harm to individuals, organizations, and critical infrastructure alike. In both military and civilian contexts, a single successful malware intrusion can compromise sensitive data, disrupt operations, or provide an adversary with persistent access to a network.

Traditional malware detection has historically relied on signature-based methods — essentially a database of known malware fingerprints that antivirus software compares files against. While effective against known threats, this approach falls short against novel or obfuscated malware that doesn't match any existing signature. This limitation has driven the field toward machine learning-based detection, which can identify malicious patterns without requiring an exact prior match.

Malware detection broadly falls into two categories: dynamic analysis, which observes a program's behavior as it executes (e.g., network calls, file system changes), and static analysis, which examines the file itself without ever running it. This project focuses on the latter — specifically, the metadata embedded in Portable Executable (PE) Headers, which are structural components present in every Windows executable file. Because PE Header data is readable before a file is ever executed, static analysis offers a powerful and safe means of detection: the malware never gets the chance to interact with the system or network before a verdict is reached.

By applying machine learning to these static features, this project demonstrates that meaningful and accurate malware classification is achievable at the file level — a lightweight, proactive approach with real-world applicability in cybersecurity pipelines.

# **Dataset Overview**
---
The dataset used in this project is ClaMP (Classification of Malware with PE Headers), containing 5,210 total samples — 2,722 labeled as Malware (Class 1) and 2,488 labeled as Benign (Class 0) — across 70 features derived exclusively from Portable Executable (PE) Header metadata.

It's worth noting that PE Headers are a Windows-only format, meaning every sample in this dataset — both malicious and benign — is exclusive to Windows executables. The malware samples were sourced from well-known repositories such as VirusTotal and VirusShare, while the benign samples were collected from standard Windows system applications, all verified by researchers to ensure legitimacy.

The core motivation behind this project is straightforward: can we detect malware without ever letting it touch the system? By training models purely on static PE Header features — metadata that exists before a file is ever executed — this project demonstrates that meaningful malware classification is possible at the file level alone, with no dynamic analysis or network interaction required.

![](Visualizations/Dataset_Overview.png)

# **Model Setup**
---
This project tackles malware classification as a binary supervised learning problem, using a dataset of Windows PE (Portable Executable) file header features sourced from Kaggle and ScienceDirect. The pipeline was built with Python, leveraging pandas and NumPy for data manipulation and outlier handling during EDA, scikit-learn for preprocessing (OneHotEncoding, ColumnTransformer, and Pipeline construction), and Matplotlib/Seaborn for visualization. Three classification models were trained and evaluated: a Random Forest Classifier, an XGBoost Classifier, and a Logistic Regression model — each assessed on accuracy, precision, recall, and F1-score with confusion matrices for further insight.

To optimize model performance, GridSearchCV was used for hyperparameter tuning. Model interpretability was explored through multiple lenses: built-in Feature Importance from tree-based models, Permutation Importance applied across all three models to identify the most predictive features, and SHAP (SHapley Additive exPlanations) to better understand how individual features influenced predictions — together revealing key discriminators between malware and benign files such as FH_char12, Subsystem, and filesize.

### **Error Analysis by Model**

This project evaluated three machine learning models for the binary classification task of distinguishing malware from benign files: Logistic Regression, Random Forest, and XGBoost. Logistic Regression served as the interpretable baseline, while Random Forest and XGBoost — both ensemble, tree-based methods — leveraged the structured nature of PE Header features to deliver strong predictive performance.

Each model was assessed using accuracy, precision, recall, and F1-score. In a security context, these metrics carry real weight: false negatives (malware classified as benign) are particularly costly, as they represent threats that slip through undetected, while false positives (benign files flagged as malware) can disrupt legitimate operations. Both tree-based models performed exceptionally well across all four metrics, with XGBoost and Random Forest each achieving high precision and recall — minimizing both failure modes. Logistic Regression, while slightly behind in raw performance, offered greater transparency into which features were driving predictions, making it a valuable complement for interpretability.

![](Visualizations/Error_Analysis_by_Model.png)

### **Performance Comparison of Models**

In this Point Plot, the different performance scores are presented, showing the two models I mentioned before outperforming the third model by a significant amount. When looking at this information, they predict correctly at nearly 99% of the time.

To give a brief overview of the different statistical scores and how they relate:

**Accuracy:** Percentage of total guesses right (overall grade)

**Precision:** “Of all the files I flagged as malware, how many were actually malware?”

**Recall:** “Of all the actual malware in the dataset, how many did I find?”

**F1 Score:** A middle-ground between precision and recall that is a single number which tell you how well you are balancing that trade-off.

![](Visualizations/Evaluation_Metrics_for_each_model.png)

### **Permutation Importance of Top Performing Models**

Taking the two models that performed best, I took a look at the permutation importance, which is essentially a method to “stress test” it. This helps me to visualize which are the most critical inputs. This is essentially how I was able to dive deeper into my findings, by drawing these out and highlighting them. I will go into more detail in the following slides for the top 3, and touch on a couple of others as well.

![](Visualizations/Permutation_Importance_Random_Forest_and_XGBoost_Classifiers.png)

### **Feature Importances of XG Boost Model**

Feature importance is a separate way to measure the features impact on the model, and based off of this model, these are the most influential predictors to predict whether something is malware or not.

I was able to make some pretty interesting discoveries between #2 and #3 here.

![](Visualizations/Top_6_Feature_Importances_XGB.png)

### **Diving Deeper into FH_char12 and OH_DLLchar2f**

FH_char12 corresponds to the IMAGE_FILE_DLL bit. When the bit is turned on (1), the file is a Dynamic Link Library (DLL). When the bit is turned off (0), the file is an Executable (EXE). So, it is essentially a DLL vs. EXE classifier in a single bit.

OH_DLL char2 corresponds to the IMAGE_DLLCHARACTERISTICS_NO_SEH bit. This flag indicates that the executable contains no Structured Exception Handling (SEH). SEH provides a framework for programs to gain control after events that would otherwise cause a crash. This seems counterintuitive at first since malware disables SEH to bypass mitigations, but what’s likely happening is that many legitimate DLL’s don’t use SEH and set this flag properly, while malware tends to not set it explicitly.

So, when we look at each of these features side by side, we can see that they almost look identical.

![](Visualizations/Feature_Distribution_FH_char12.png)

![](Visualizations/Feature_Distribution_OH_DLLchar2.png)

### **Probability of Malware Based on Combination of FH_char12 and OH_DLLchar2**

When both bits are set to 1, it is essentially a perfect benign indicator (573 benign, 1 malware) – 99.8% accurate

When both bits are set to 0, there is a very strong malware signal at nearly 90% (2,523 malware vs 292 benign)
Together, they form an incredibly powerful combined signal.

When both bits are 0 — the default for normal executables — our model still flags malware with 90% accuracy, demonstrating that even seemingly unremarkable header states carry predictive signal when combined with other features.

![](Visualizations/Probability_of_Malware_based_on_FH_Char12_and_OH_DLLchar2_Interaction.png)

### **Subsystems**

Next up, we have the Subsystem feature. The subsystem is the environment required for the malware to run. The overwhelming majority of malware samples are within the Windows Graphical User Interface (GUI). This makes a lot of intuitive sense with malware, because a majority of malware disguises itself as standard GUI applications. The CUI on the other hand presents itself as somewhat of a “safe haven”.

![](Visualizations/Distribution_of_Subsystems.png)

#### **File Entropy by Subsystem**

Digging deeper into the Subsystem and measuring it up with File Entropy, it revealed more significant findings.
File entropy measures randomness or disorder of data within a file, on a scale of 0 to 8. 0 means it is highly ordered and 8 means highly random. High entropy (usually >7.0) indicates a file is packed, encrypted, or compressed, which malware creators use to disguise code and evade detection. This visualization clearly shows the large difference in file entropy for benign files (0) compared to malware (1).

![](Visualizations/File_Entropy_vs_Subsystem.png)

#### **FH_char12 for NoPacker Files in Subsystem 2**

Next up, we dig a bit deeper into Subsystem 2, the Windows GUI, where most malware is found. I then looked into character 12 for the large amount of files that did not have a packer included with them. A packer in malware is a tool that compresses, encrypts, or obfuscates files to conceal malicious code, many times allowing it to evade antivirus detection and reverse engineering. Though this helps malware obfuscate itself, many times malware doesn’t use a packer due to a multitude of reasons – it’s not trying to hide, packing can trigger suspicion, or its relying on other evasion techniques.

Ultimately, this is the “smoking gun” for the model’s logic.
By digging into these different components, we can see why the models rely so heavily on them for prediction.

FH_char12 acts as a near-perfect discriminator for the “NoPacker” files in Subsystem 2.
For benign files, 95% that aren’t packed have this flag set to 1.
For malware files, 78% that aren’t packed have this flag set to 0.

While the violin plot may appear to show a large spread for benign files, this is due to the smoothing technique used to draw the shape — the data itself tells a different story. In reality, 95% of benign unpacked files have FH_char12 set to 1, meaning the wide lower bulge represents only a small 5% of files scattered across a broader range.

That said, the fingerprint that’s been discovered is:
Benign: Subsystem 2 + NoPacker + Char12 Flag ON
Malware: Subsystem 2 + NoPacker + Char12 Flag OFF (or high entropy if packed).
This explains why both models aligned on these features – they are the cleanest, most statistically significant ways to separate the “messy” GUI application data.

![](Visualizations/FH_char12_distribution_for_nopacker_files.png)

### **Filesize: Benign vs. Malware**

Finally, filesize was the third most important characteristic that the two models agreed upon.
This violin plot confirms malware has a tighter, lower distribution while benign has a longer upper tail with more outliers. There’s significant overlap in the middle, but the key takeaway here is that malware tends to skew smaller which makes sense with the need to find ways to obfuscate.

So, while benign files vary wildly in size, malware in this dataset is remarkably consistent (~116 KB), which helped the model's accuracy.

![](Visualizations/Violin_Plot_of_FileSize_by_Class.png)

### **The "Big Three" Malware Packers**

This is a quick, yet complex, visual representation that shows the effect that packer types have on whether a file is benign or malicious.

![](Visualizations/The_Big_Three_Packers.png)

### **Shapley Additive Explanation Plots by Model**

These are a few visual representations that show the effect that packer types have on whether a file is benign or malicious.

#### ***XGBoost Classifier***

![](Visualizations/Shapley_Additive_Explanations_(SHAP)_for_XG_Boost_Classifier_Model.png)

#### ***Random Forest Classifier***

![](Visualizations/Shapley_Additive_Explanations_(SHAP)_for_Random_Forest_Classifier_Model.png)

#### ***Logistic Regression***

![](Visualizations/Shapley_Additive_Explanations_(SHAP)_for_Logistic_Regression_Model.png)

---

# **Result Analysis**
---
Here's an expanded results analysis:

Results & Key Findings
The primary goal of this project was to determine whether machine learning models could reliably distinguish between benign software and malware using only static PE Header features — no execution, no behavioral monitoring, no network analysis. The results confirmed that this is not only possible, but achievable with high accuracy across multiple model architectures.

**Model Performance**

All three models demonstrated strong classification ability, with the two ensemble tree-based models — Random Forest and XGBoost — outperforming the Logistic Regression baseline in overall accuracy, precision, recall, and F1-score. This is consistent with the nature of the data: PE Header features contain complex, non-linear relationships that tree-based methods are well-suited to capture. Logistic Regression, while slightly behind in raw metrics, remained valuable for its interpretability and served as a meaningful benchmark.

**Key Discriminating Features**

Several features emerged as the strongest predictors of malware across models, validated through Feature Importance, Permutation Importance, and SHAP analysis:

- FH_char12 (File Header Characteristic Flag 12) — This bit flag indicates whether a file is a DLL or a standalone executable. The analysis revealed that nearly all malware samples in the dataset are standard executables (flag = 0), while a large portion of benign files are system DLLs (flag = 1), making this one of the cleanest discriminators in the dataset.

- Subsystem — The subsystem field, which defines the Windows environment a file is designed to run in, proved to be a critical contextual feature. Subsystem 3 (Console) files were overwhelmingly benign, while Subsystem 2 (Windows GUI) files required deeper inspection — particularly in combination with FH_char12.

- filesize and E_file (File Entropy) — File size and entropy were strong secondary signals, with malware tending to exhibit distinct entropy distributions compared to benign files, often reflecting compression or encryption used during packing.

- Packer Type — The presence and type of packer used to compress or obfuscate an executable provided additional signal. Packed malware showed distinct behavioral fingerprints even at the static header level, with the top malware-associated packers identifiable through frequency analysis.

**The Malware Fingerprint**

Perhaps the most notable finding was the discovery of a near-deterministic "fingerprint" for classifying GUI-based files: a Subsystem 2 file with no packer and FH_char12 = 1 is highly likely benign, while the same file with FH_char12 = 0 carries a high probability of being malware. This pattern was independently surfaced by both Random Forest and XGBoost through Permutation Importance, lending strong confidence to its validity.

# **Conclusions**

The results of this project reinforce a compelling reality in modern cybersecurity: malware cannot fully conceal itself. While threat actors may obfuscate code, disguise file names, or exploit social engineering to bypass human detection, the structural footprint embedded in a file's PE Header tells a different story. Features like FH_char12, Subsystem, and filesize — invisible to the average user — proved to be powerful discriminators that machine learning models can reliably exploit.

By training Random Forest, XGBoost, and Logistic Regression models purely on static PE Header metadata, this project demonstrates that accurate malware classification is achievable before a file is ever executed — no sandbox, no network monitoring, no dynamic analysis required. This approach has meaningful real-world implications: a lightweight static classifier can serve as a first line of defense in a security pipeline, flagging suspicious files at the point of entry and reducing the window of exposure significantly.

Looking ahead, this foundation opens the door to further exploration — whether that's deploying the model as an interactive tool via Streamlit, tracking experiments with MLflow, or expanding the dataset to capture emerging malware families and evasion techniques. The core takeaway remains: machine learning, applied thoughtfully to the right features, can turn a file's own structure against it.

# **References**
- https://www.sciencedirect.com/science/article/pii/S1319157817300149
- https://data.mendeley.com/datasets/xvyv59vwvz/1
- https://www.kaggle.com/datasets/saurabhshahane/classification-of-malwares/data