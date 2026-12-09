## Classical ML Learning Summary

In this repository, I document my journey through Classical Machine Learning, from data collection and feature engineering to machine learning algorithms and ensemble learning.

## About

Hi, I'm **Kaushik Mandal**, **IIT Bombay '27**. I created this repository as part of my placement preparation. I welcome corrections and contributions, so feel free to open a pull request.

## Credits

I based this learning journey on the **CampusX 100 Days of Machine Learning** playlist: [watch the playlist](https://youtube.com/playlist?list=PLKnIA16_Rmvbr7zKYQuBfsVkjoLcJgxHH&si=1KYp_GQheWLPh4--).

## 1. Foundation and Data Understanding

- **<span style="color:orange">D11</span>**: Tensor basics and core tensor concepts.
- **<span style="color:orange">D13</span>**: End-to-end ML pipeline overview.
- **<span style="color:orange">D15 to D18</span>**: Data collection methods for training.
  - CSV
  - JSON
  - API
  - Web Scraping
- **<span style="color:orange">D19 to D22</span>**: Exploratory Data Analysis (EDA).
  - Bivariate analysis
  - Multivariate analysis
  - Pandas profiling

At this stage, we learned how to collect data and perform basic EDA before moving to Feature Engineering.

## 2. Feature Engineering Overview

- **<span style="color:orange">D23</span>**: Introduction to Feature Engineering.
  1. Feature Transformation
  2. Feature Construction
  3. Feature Selection
  4. Feature Extraction

This summary currently covers the **Feature Transformation** part in detail.

## 3. Feature Transformation (Detailed Flow)

### 3.1 Feature Scaling

- **<span style="color:orange">D24</span>**: Standardization
- **<span style="color:orange">D25</span>**: Normalization

### 3.2 Handling Categorical Features

- **<span style="color:orange">D26</span>**: Ordinal Encoding and Label Encoding
- **<span style="color:orange">D27</span>**: One Hot Encoding
- **<span style="color:orange">D28</span>**: Column Transformer to make transformations efficient and easier to manage

### 3.3 Building Reusable Transformation Workflows

- **<span style="color:orange">D29</span>**: Sklearn Pipelines

### 3.4 Mathematical Transformation of Features

- **<span style="color:orange">D30</span>**: Function Transformer
  - Log Transformation
  - Reciprocal Transformation
  - Power Transformation
- **<span style="color:orange">D31</span>**: Power Transformer
  - Box-Cox Transformation
  - Yeo-Johnson Transformation

## <span style="color:green">Tip</span>

- If you are working with a model that relies on normally distributed data, first check whether columns are normally distributed.
- If they are not, apply transformation techniques to make them closer to normal distribution.
- You can try Function Transformation, but in many cases Power Transformation gives better results.
- Best practice: try both and compare model performance.

### 3.5 Encoding Numerical Features

- **<span style="color:orange">D32</span>**: Binning and Binarization

### 3.6 Handling Mixed Variables and Time Features

- **<span style="color:orange">D33</span>**: Handling mixed variables (numerical and categorical data in the same column)
- **<span style="color:orange">D34</span>**: Handling date and time features

### 3.7 Handling Missing Values

#### 3.7.1 Univariate Missing Value Methods

- **<span style="color:orange">D35</span>**: Complete Case Analysis (dropping missing values)
- **<span style="color:orange">D36</span>**: Imputing numerical data
- **<span style="color:orange">D37</span>**: Handling missing categorical data
- **<span style="color:orange">D38</span>**: Imputation for both numerical and categorical data
  - Random Sample Imputation (works for both numerical and categorical features)
  - Missing Indicator
  - Automatic imputation selection using **GridSearchCV**

#### 3.7.2 Multivariate Missing Value Methods

- **<span style="color:orange">D39</span>**: KNN Imputation
- **<span style="color:orange">D40</span>**: Iterative Imputation

### 3.8 Outlier Detection and Handling

- **<span style="color:orange">D41</span>**: Outlier Theory
- **<span style="color:orange">D42</span>**: Outlier detection and removal using Z-score
- **<span style="color:orange">D43</span>**: Outlier detection and removal using IQR
- **<span style="color:orange">D44</span>**: Outlier detection and removal using Percentile Capping

---

With Outlier Detection completed, the **Feature Transformation** part is now complete.

## 4. Next Part of Feature Engineering

### 4.1 Feature Construction and Feature Splitting

- **<span style="color:orange">D45</span>**: Feature Construction and Feature Splitting
  - Feature Construction: creating new features from existing ones manually (e.g., combining date features into a single datetime feature)
  - Feature Splitting: breaking down complex features into simpler components (e.g., splitting a datetime feature into year, month, day, etc.)

### 4.2 Progress Status

Feature construction and feature splitting are done.

Now Feature Selection and Feature Extraction are left to be covered in the next part of this journey, which is based on Curse of Dimensionality.

Feature Selection will be covered later after ML models, because it is often model-dependent.

## 5. Curse of Dimensionality and Feature Extraction

- **<span style="color:orange">D46</span>**: Curse of Dimensionality
- **<span style="color:orange">D47</span>**: Feature Extraction using PCA

## 6. Machine Learning Algorithms

- **<span style="color:orange">D48</span>**: Simple Linear Regression
- **<span style="color:orange">D49</span>**: Regression Metrics
- **<span style="color:orange">D50</span>**: Multiple Linear Regression
- **<span style="color:orange">D50.2</span>**: Assumptions of Linear Regression
- **<span style="color:orange">D51</span>**: Gradient Descent
- **<span style="color:orange">D52</span>**: Types of Gradient Descent
  - Batch Gradient Descent
  - Stochastic Gradient Descent
  - Mini-batch Gradient Descent
- **<span style="color:orange">D53</span>**: Polynomial Regression
- **<span style="color:orange">D54</span>**: Bias-Variance Tradeoff
- **<span style="color:orange">D55</span>**: Regularization Theory and Ridge Regression
- **<span style="color:orange">D56</span>**: Lasso Regression
- **<span style="color:orange">D57</span>**: Elastic Net
- **<span style="color:orange">D58</span>**: Logistic Regression
- **<span style="color:orange">D59</span>**: Classification Metrics
- **<span style="color:orange">D59.5</span>**: ROC Curve
- **<span style="color:orange">D60</span>**: Logistic Regression Contd.

## 7. Tree-Based Models and Ensemble Learning

### 7.1 Decision Trees

- **<span style="color:orange">D61</span>**: Decision Trees
  - Geometric intuition, terminology, and CART
  - Entropy, Information Gain, and Gini Impurity
  - Handling numerical data (threshold-based splits)
  - Hyperparameters: overfitting and underfitting, and how to prevent overfitting
  - Regression Trees and the `splitter` parameter (best vs random)
  - Visualization using **dtreeviz**

### 7.2 Ensemble Learning

- **<span style="color:orange">D62</span>**: Introduction to Ensemble Learning
  - Wisdom of the crowd and the core idea
  - Types: Voting, Stacking, Bagging, Boosting
  - Why ensembles work and their disadvantages
- **<span style="color:orange">D63</span>**: Voting Ensemble
  - Core idea, assumptions, and why voting works
  - Voting Classifier: Hard Voting, Soft Voting, Weighted Voting
  - Voting Regressor
- **<span style="color:orange">D64</span>**: Bagging Ensemble
  - Why bagging works (reducing variance)
  - Types: Bootstrap Aggregation (Bagging), Pasting, Random Subspaces, Random Patches
  - Bagging Classifier (including OOB score and GridSearchCV)
  - Bagging Regressor
- **<span style="color:orange">D65</span>**: Random Forest
  - Intuition and bias-variance tradeoff in Random Forest
  - Bagging vs Random Forest (column sampling at every split)
  - Hyperparameters and tuning using GridSearchCV / RandomizedSearchCV
  - OOB (Out-of-Bag) Score
  - Feature importance
- **<span style="color:orange">D66</span>**: AdaBoost
  - Geometric intuition and the step-by-step algorithm
  - Demonstration and hyperparameter tuning
- **<span style="color:orange">D67</span>**: Bagging vs. Boosting
  - Comparison of the two ensemble strategies
- **<span style="color:orange">D68</span>**: Gradient Boosting
  - Step-by-step intuition and comparison with AdaBoost
  - Gradient Boosting for regression and classification
- **<span style="color:orange">D69</span>**: XGBoost
  - Regression and classification
  - Mathematical foundations
- **<span style="color:orange">D70</span>**: Stacking and Blending
  - Theory and implementation

## 8. Clustering

- **<span style="color:orange">D71</span>**: K-Means Clustering
  - Geometric intuition and a worked demonstration
  - K-Means implemented from scratch

## 9. Other Algorithms (Folders Without Day Numbers Yet)

- **<span style="color:orange">KNN</span>**: K-Nearest Neighbors
  - Steps of the algorithm and how to select the value of K
  - Decision surface, overfitting and underfitting, and limitations
- **<span style="color:orange">Naive-Bayes-Classifier</span>**: Naive Bayes Classifier
  - Probability foundations: Conditional Probability, Independent Events, Mutually Exclusive Events
  - Bayes Theorem and problems based on it
  - Intuition and mathematical intuition of Naive Bayes
  - Code from scratch and handling numerical data (Gaussian assumption)
- **<span style="color:orange">SVM</span>**: Support Vector Machine (in progress)
  - Geometric intuition and support vectors
  - Hard-margin formulation and decision rule
