# OPEN-ENDED-LAB-1: Student Performance Prediction 🎓

**Name:** MOIZ AHMED MANSOORI
**Roll No.:** 22F-BSAI-32

---

## 1. Project Objective
[cite_start]This project aims to build and evaluate machine learning models to **predict student academic performance** by classifying their final grades into three distinct categories: **Low**, **Medium**, or **High**[cite: 3, 4, 7, 16].

[cite_start]The analysis uses combined data from two courses (Mathematics and Portuguese) to identify key demographic, social, and academic factors that influence overall student success[cite: 5, 12].

## 2. Dataset Description
[cite_start]The project utilizes the **Student Performance Data Set (UCI)**[cite: 12].

Two datasets were combined:
* `student-mat.csv`: Student performance in Mathematics.
* `student-por.csv`: Student performance in Portuguese.

[cite_start]The combined dataset includes various features such as `studytime`, `failures`, `absences`, family attributes, and initial grades (`G1`, `G2`)[cite: 32, 33]. The final grade (`G3`) was used to engineer the target variable.

## 3. Methodology and Data Preprocessing

[cite_start]The raw data was processed to ensure quality and compatibility with machine learning algorithms[cite: 14].

### Preprocessing Steps:
1.  **Data Combination:** The Math and Portuguese datasets were combined vertically (`pd.concat`) as they share the same structure.
2.  **Missing Values & Duplicates:** Verified that there were no missing or duplicate records in the combined data.
3.  [cite_start]**Target Variable Creation:** The numerical final grade (`G3`) was converted into a categorical target variable, **'Performance'**, with three classes[cite: 11]:
    * **Low:** $G3 < 10$
    * **Medium:** $10 \leq G3 < 15$
    * **High:** $G3 \geq 15$
4.  **Outlier Handling:** Outliers in the numerical feature `absences` were **capped at the 95th percentile** to mitigate their influence on model training.
5.  [cite_start]**Categorical Encoding:** All remaining object/string features (e.g., `school`, `sex`, `Mjob`) were converted to numerical representations using **Label Encoding**[cite: 16].
6.  **Train-Test Split:** The dataset was split into training and testing sets using a **stratified approach (80% train, 20% test)** to ensure all performance categories were evenly represented.
7.  [cite_start]**Feature Scaling:** Features were scaled using `StandardScaler` to normalize the data, which is essential for distance-based models like SVM[cite: 14].

## 4. Model Implementation and Evaluation

[cite_start]Two different classification models were implemented and compared to determine the best predictive solution[cite: 7, 17, 29].

### Implemented Models:
1.  **Decision Tree Classifier:** Chosen for its **interpretability** and ability to identify clear feature-based rules.
2.  **Support Vector Machine (SVM):** Chosen for its strength in classification and **generalization ability** on scaled data.

### Model Comparison

| Model | Accuracy Score |
| :--- | :--- |
| **Decision Tree** | **0.8756** |
| **SVM** | 0.8708 |

[cite_start]The models were evaluated using **Accuracy**, **Precision**, **Recall**, and **F1-Score**, as shown in the classification reports and confusion matrices[cite: 17, 30].

**Conclusion:** The **Decision Tree Classifier** achieved a marginally higher overall accuracy on the test set.

## 5. Visualizations

### SVM Confusion Matrix
A confusion matrix for the SVM model was generated to show the detailed breakdown of correct and incorrect predictions across the three classes:


### Model Accuracy Comparison
A bar plot visually comparing the performance of the two models:

---