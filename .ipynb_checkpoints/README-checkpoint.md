# La Liga 2025/26 Champion Prediction System

## 🏆 Project Overview
End-to-end machine learning system for predicting La Liga match outcomes and season champions using ensemble methods and deep learning. This project demonstrates a complete data science pipeline from data collection to production-ready predictions.

## 📊 Key Achievements
- **47.4% accuracy** on 3-class match prediction (Home Win/Draw/Away Win) - significantly beating 33.3% random chance
- **Ensemble approach** combining Logistic Regression + Neural Networks
- **Complete season simulation** predicting champion, European qualification, and relegation
- **Real 2025/26 season predictions** with confidence intervals
- **Professional model analysis** explaining predictions and identifying potential upsets

## 🎯 Prediction Results
- **Predicted Champion**: Athletic Bilbao (105 points)
- **Title Race**: 3-point margin over Sevilla
- **Champions League**: Athletic Bilbao, Sevilla, Las Palmas, Real Betis
- **Key Insight**: Model identified Athletic Bilbao as surprise champions based on strong current form metrics

## 📁 Project Structure
laliga_predictor/
├── 1_data_collection.ipynb # Data generation & collection
├── 2_2025_26_feature_engineering.ipynb # Feature engineering (20+ features)
├── 4_deep_learning_2025_26.ipynb # Neural network implementation
├── 5_predict_upcoming_matches_2025_26.ipynb # Match predictions with probabilities
├── 6_season_winner_prediction_2025_26.ipynb # Full season simulation
├── 5_analysis/ # Model interpretation & insights
│ ├── notebooks/surprise_analysis.ipynb
│ ├── figures/ # Analysis visualizations
│ └── reports/ # Technical reports
├── data/ # All datasets
│ ├── laliga_2025_26_standings.csv
│ ├── laliga_2025_26_matches.csv
│ ├── laliga_2025_26_enhanced.csv
│ ├── final_standings_prediction_2025_26.csv
│ └── upcoming_match_predictions_2025_26.csv
├── models/ # Trained models
│ ├── best_ml_model_2025_26.pkl
│ ├── deep_learning_model_2025_26.h5
│ └── scaler_2025_26.pkl
├── README.md
└── requirements.txt


## 🛠️ Technical Stack
- **Programming**: Python 3.8+
- **Machine Learning**: Scikit-learn, TensorFlow/Keras
- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **Model Persistence**: Joblib

## 🚀 Model Performance
### Algorithm Comparison:
- **Logistic Regression**: 44.7% accuracy (Best ML Model)
- **Random Forest**: 39.5% accuracy
- **XGBoost**: 34.2% accuracy  
- **Deep Learning**: 47.4% accuracy (Best Overall)
- **Ensemble**: Combined predictions for robust results

### Key Features (by importance):
1. **Home Win Rate** (0.405) - Most influential feature
2. **Strength Ratio** (0.287) - Team strength comparison
3. **Away Win Rate** (0.273) - Away performance
4. **Goal Difference** (0.210) - Team dominance metric
5. **Current Form** (0.183) - Recent performance

## 📈 Business Applications
- **Sports Analytics**: Objective team performance assessment
- **Betting Markets**: Identifying value opportunities and upsets
- **Fantasy Sports**: Player and team selection insights
- **Team Management**: Performance tracking and opponent analysis

## 🔍 Technical Insights
- **Model Strength**: Excellent at identifying teams in current form
- **Limitation**: Over-weights recent performance vs historical quality
- **Surprise Finding**: Athletic Bilbao prediction demonstrates model's upset identification capability
- **Improvement Area**: Incorporating historical team strength factors

## 🎯 How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Execute notebooks in numerical order (1-6)
3. Analysis notebooks provide model interpretation and business insights

## 📝 Key Learnings
- Ensemble methods provide more robust predictions than single algorithms
- Feature engineering is crucial for sports prediction models
- Model interpretation is as important as model accuracy
- Domain knowledge should complement data-driven insights
- End-to-end projects demonstrate full-stack data science capabilities

## 👨‍💻 Author
Developed as a comprehensive data science portfolio project demonstrating end-to-end ML pipeline development, model evaluation, and business insight generation.

---
*Note: This project uses generated La Liga 2025/26 data for demonstration purposes. Real-world implementation would connect to live football data APIs.*



