# Shell.ai Fuel Blend Properties Prediction Challenge 2023

**🏆 Globa## 🛠️ Technical Implementation

### Core Technologies
- **Deep Learning**: PyTorch Lightning, Transformers
- **Feature Engineering**: NumPy, Pandas, SciPy
- **Symbolic Regression**: PySR, SymPy
- **ML Tools**: Scikit-learn, PowerTransformer
- **Validation**: K-Fold CV, Early Stopping

### Key Components
```python
# Model Configuration
cfg = {
    'd_model': 160,    # Embedding dimension
    'depth': 7,        # Transformer depth
    'heads': 8,        # Attention heads
    'attn_dp': 0.17,   # Attention dropout
    'ff_dp': 0.17,     # Feed-forward dropout
    'lr': 1e-3,        # Learning rate
    'wd': 1e-3         # Weight decay
}

# Target Groups (Property Relationships)
target_groups = [
    ['BlendProperty1'],
    ['BlendProperty2', 'BlendProperty4', 'BlendProperty6'],
    ['BlendProperty8'],
    ['BlendProperty3'], ['BlendProperty7'],
    ['BlendProperty9'], ['BlendProperty10'],
    ['BlendProperty5']
]
```

## 📊 Performance Analysis

### Validation Strategy
- 7-fold cross-validation
- Group-wise prediction
- Out-of-fold validation
- Ensemble averaging

### Key Metrics
- **Final Score**: 95.33910
- **Global Rank**: 11th
- **Total Teams**: 7000+
- **Percentile**: Top 0.16%

## 🏗️ Repository Structure

```
├── data/
│   ├── train.csv             # Training dataset
│   ├── train_weighted.csv    # Preprocessed data
│   ├── test.csv             # Test dataset
│   └── sample_solution.csv   # Submission format
├── notebooks/
│   ├── 1_Exploratory_Data_Analysis.ipynb
│   ├── 2_Feature_Engineering_and_Baseline_Models.ipynb
│   ├── 3_Deep_Learning_Models.ipynb
│   ├── 4_Advanced_Stacking_Ensemble.ipynb
│   └── 5_Champion_Model_Solution.ipynb
└── requirements.txt          # Dependencies
```

## 🚀 Reproduction Guide

1. **Environment Setup**
   ```bash
   git clone https://github.com/[your-username]/shell_ai_fuel_blend_prediction.git
   cd shell_ai_fuel_blend_prediction
   pip install -r requirements.txt
   ```

2. **Execute Pipeline**
   - Run notebooks in sequence (1-5)
   - Follow inline documentation
   - Check diagnostic logs for progress

3. **Key Checkpoints**
   - Feature engineering completion
   - Symbolic regression results
   - Model training progress
   - Final ensemble performance

## 💡 Key Insights

1. **Feature Engineering**
   - Chemical interaction features crucial
   - Statistical moments capture distributions
   - PCA reduces redundancy effectively

2. **Model Architecture**
   - Transformer captures complex relationships
   - Group-wise prediction improves accuracy
   - Symbolic regression adds interpretability

3. **Validation Strategy**
   - 7-fold CV ensures robustness
   - Group-wise validation reduces leakage
   - OOF predictions guide ensemble weightsk: 11th Place (Score: 95.33910) out of 7000+ Teams**

## Project Overview

This repository contains our champion solution for the Shell.ai Fuel Blend Properties Prediction Challenge 2023. Our innovative approach, combining transformer architectures with symbolic regression, secured 11th place globally out of more than 7000 registered teams.

### Competition Task
- Predict 10 critical fuel blend properties
- Input: Chemical characteristics of 5 constituent components and their fractions
- Metric: Mean Absolute Percentage Error (MAPE)
- Challenge: Capture complex chemical interactions and non-linear relationships

### Our Solution
- Score: 95.33910
- Ranking: 11th place globally
- Teams: 7000+ participants
- Achievement: Top 0.16% performance

During the challenge, the code was executed on Kaggle notebooks, but here I have organized the codes into separate notebooks.

## 🔬 Champion Solution Architecture

Our winning solution combines several innovative approaches, documented across organized Jupyter notebooks:

### 1. Feature Engineering Masterclass
- **Chemical-Aware Features**
  - Weighted property aggregations
  - Component interaction modeling
  - Statistical moments analysis
  - Non-linear transformations
- **Advanced Transformations**
  - PCA-based decomposition
  - Power transformations for skewed targets
  - Ratio and cross-feature interactions
- **Domain-Specific Engineering**
  - Blend indices computation
  - Additive ratio analysis
  - Component relationship metrics

### 2. Transformer-Based Architecture
- **Feature Transformer (FT) Design**
  - Numerical tokenization layer
  - Multi-head self-attention
  - Adaptive learning components
- **Training Strategy**
  - Group-wise prediction
  - 7-fold cross-validation
  - Early stopping mechanism
  - Learning rate adaptation

### 3. Symbolic Regression Enhancement
- **PySR Integration**
  - Automated equation discovery
  - Interpretable feature generation
  - Ensemble of top equations
- **Feature Synthesis**
  - Dimensionality reduction
  - Mathematical expression mining
  - Non-linear pattern extraction

### 4. Implementation Pipeline
**Data Processing**
- `1_Exploratory_Data_Analysis.ipynb`: Quality checks and insights
- `2_Feature_Engineering_and_Baseline_Models.ipynb`: Core feature creation
- `3_Deep_Learning_Models.ipynb`: Neural architecture experiments
- `4_Advanced_Stacking_Ensemble.ipynb`: Model combination strategies
- `5_Champion_Model_Solution.ipynb`: Final winning implementation

## Repository Structure

-   `/notebooks`: Contains the narrative Jupyter notebooks detailing the project workflow.
-   `/data`: Contains the `.csv` files of the dataset provided.
-   `requirements.txt`: Lists all necessary Python packages to reproduce the environment.

## How to Run

1.  Clone the repository: `git clone https://github.com/your-username/Shell-AI-Fuel-Blend-Prediction.git`
2.  Install the required packages: `pip install -r requirements.txt`
3.  Run the notebooks in numerical order in the `/notebooks` directory.

## Technologies Used

-   Python
-   Pandas & NumPy for data manipulation
-   Scikit-learn for preprocessing and modeling
-   CatBoost, XGBoost, cuML for gradient boosting and random forests
-   TabPFN for transformer-based tabular modeling
-   PyTorch for neural networks
-   Optuna & FLAML for hyperparameter tuning and AutoML
-   Matplotlib & Seaborn for visualization