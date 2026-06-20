# Decision Tree Regressor

A machine learning project demonstrating the implementation and evaluation of a **Decision Tree Regressor** model using scikit-learn on the diabetes dataset. This project showcases how to train, evaluate, and visualize decision tree models for regression tasks.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Model Details](#model-details)
- [Results & Evaluation](#results--evaluation)
- [Visualization](#visualization)
- [Key Metrics](#key-metrics)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This project implements a **Decision Tree Regressor** to predict diabetes progression based on medical measurements. Decision trees are interpretable machine learning models that make predictions by learning simple decision rules inferred from data features. This implementation demonstrates:

- Loading and preprocessing medical data
- Splitting data into training and testing sets
- Training a decision tree regressor with optimized hyperparameters
- Evaluating model performance using multiple metrics
- Visualizing the decision tree structure

## ✨ Features

- **Data Loading**: Uses scikit-learn's built-in diabetes dataset
- **Data Preprocessing**: Proper train-test split (70-30 ratio)
- **Model Training**: Decision tree with optimized hyperparameters
  - `max_depth=7`: Controls tree depth to prevent overfitting
  - `min_samples_leaf=20`: Ensures leaf nodes have sufficient samples
- **Performance Evaluation**: Multiple metrics (MSE, R² Score)
- **Visualization**: Interactive tree structure visualization
- **Easy to Understand**: Well-commented Jupyter notebook

## 📊 Dataset

**Diabetes Dataset** from scikit-learn:
- **Samples**: 442 instances
- **Features**: 10 physical and physiological features
- **Target**: Quantitative measure of disease progression one year after baseline
- **Source**: Original source is http://www4.stat.ncsu.edu/~boos/var.select/diabetes.html

### Features:
1. Age
2. Sex
3. Body mass index
4. Average blood pressure
5. S1 (Serum measurement 1)
6. S2 (Serum measurement 2)
7. S3 (Serum measurement 3)
8. S4 (Serum measurement 4)
9. S5 (Serum measurement 5)
10. S6 (Serum measurement 6)

## 📁 Project Structure

```
DecisionTree-Regressor/
├── decision_tree_regressor.ipynb    # Main Jupyter notebook
├── README.md                         # Project documentation
└── .gitignore                        # Git ignore file
```

## 🚀 Installation

### Prerequisites
- Python 3.7 or higher
- pip or conda package manager

### Required Libraries
```bash
pip install numpy pandas scikit-learn matplotlib
```

Or install all at once:
```bash
pip install -r requirements.txt
```

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/DecisionTree-Regressor.git
   cd DecisionTree-Regressor
   ```

2. **Create a virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook decision_tree_regressor.ipynb
   ```

## 📖 Usage

The entire workflow is contained in a single Jupyter notebook. Follow these steps:

1. **Load Libraries**: Imports necessary packages for data loading, modeling, and visualization
   
2. **Load Dataset**: Uses `load_diabetes(as_frame=True)` to load data into a pandas DataFrame
   
3. **Explore Data**: View first few rows and dataset shape
   
4. **Prepare Data**: 
   - Separate features (X) from target variable (y)
   - Split into 70% training and 30% testing sets
   
5. **Train Model**: Create and fit the Decision Tree Regressor
   
6. **Evaluate**: Calculate performance metrics (MSE and R² Score)
   
7. **Visualize**: Display the complete decision tree structure with feature names

## 🤖 Model Details

### Algorithm: Decision Tree Regressor

A decision tree regressor is a non-parametric supervised learning method that:
- Recursively splits the feature space
- Creates a tree-like model of decisions and their consequences
- Makes predictions by following paths down the tree

### Hyperparameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `max_depth` | 7 | Maximum depth of the tree (prevents overfitting) |
| `min_samples_leaf` | 20 | Minimum samples required at leaf node |
| `random_state` | 42 | For reproducibility |
| `test_size` | 0.3 | 30% data reserved for testing |

## 📈 Results & Evaluation

### Performance Metrics

The model is evaluated using two key metrics:

1. **Mean Squared Error (MSE)**
   - Measures average squared difference between predicted and actual values
   - Lower MSE indicates better performance
   - Formula: MSE = (1/n) × Σ(y_actual - y_predicted)²

2. **R² Score (Coefficient of Determination)**
   - Indicates proportion of variance explained by the model
   - Range: 0 to 1 (higher is better)
   - Formula: R² = 1 - (SS_res / SS_tot)
   - R² = 1: Perfect prediction
   - R² = 0: Model performs no better than mean baseline

### Training vs Testing Performance

- **Training Metrics**: Evaluate model on training data
- **Testing Metrics**: Evaluate model on unseen test data
- Good model: Similar performance on both sets (no overfitting)

## 🌳 Visualization

The project generates a detailed visualization of the trained decision tree showing:
- All decision nodes with split conditions
- Leaf nodes with predicted values
- Feature importance through tree structure
- Color-coded nodes (intensity indicates prediction values)

The visualization helps understand:
- How the model makes predictions
- Which features are most important
- The complexity of decision boundaries

## 🔑 Key Metrics Explained

### MSE (Mean Squared Error)
```
Lower is better
Penalizes larger errors more heavily
Units: Same as target variable squared
```

### R² Score
```
0 ≤ R² ≤ 1
Measures goodness of fit
1.0 = Perfect fit
0.5 = Model explains 50% of variance
0.0 = Model is no better than predicting mean
```

## 💡 When to Use Decision Trees

**Advantages:**
- ✅ Highly interpretable and explainable
- ✅ Requires minimal data preprocessing
- ✅ Works with both numerical and categorical data
- ✅ No assumptions about data distribution
- ✅ Computationally efficient

**Disadvantages:**
- ❌ Prone to overfitting without proper tuning
- ❌ Can be unstable with small data variations
- ❌ May create biased trees with imbalanced datasets
- ❌ Generally doesn't perform as well as ensemble methods

## 📚 Learning Resources

- [Scikit-learn Decision Tree Documentation](https://scikit-learn.org/stable/modules/tree.html)
- [Decision Tree Regressor API](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeRegressor.html)
- [Diabetes Dataset Details](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_diabetes.html)

## 🔍 Troubleshooting

| Issue | Solution |
|-------|----------|
| ImportError for sklearn | Run `pip install scikit-learn` |
| Jupyter not found | Run `pip install jupyter` |
| Large tree visualization | Increase figure size or use `max_depth` parameter |
| Memory issues | Reduce dataset size or use streaming approach |

## 🤝 Contributing

Contributions are welcome! Here's how to contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Commit changes (`git commit -m 'Add improvement'`)
5. Push to branch (`git push origin feature/improvement`)
6. Open a Pull Request

### Ideas for Enhancement:
- Implement cross-validation for better evaluation
- Compare with other regression models
- Add hyperparameter tuning with GridSearchCV
- Implement feature importance analysis
- Add more datasets for comparison



---

**⭐ If you found this project helpful, please consider giving it a star!**

Last Updated: 2026-06-21