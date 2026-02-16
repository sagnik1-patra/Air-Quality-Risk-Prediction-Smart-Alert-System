🌍 Air Quality Risk Prediction using Hybrid AIS + PSO (PIS Model)
📌 Project Overview

This project implements a Hybrid Artificial Immune System (AIS) + Particle Swarm Optimization (PSO) based machine learning framework for:

🌫 Air Quality Risk Prediction

📊 Pollution Level Forecasting

⚙ Hyperparameter Optimization

📍 Pollution Heatmap Visualization

The hybrid optimizer improves model performance by combining:

🧬 AIS → Local search (mutation-based refinement)

🐦 PSO → Global search (velocity-based optimization)

The final optimized model is saved using the prefix:

pis_

🧠 Hybrid Model Architecture
1️⃣ Artificial Immune System (AIS)

Performs mutation-based local refinement

Explores nearby hyperparameter space

Enhances exploitation capability

2️⃣ Particle Swarm Optimization (PSO)

Uses particle velocity updates

Maintains personal best & global best

Enables global exploration

🔁 Hybrid Strategy (PIS)

Initialize particle population

Apply PSO update rules

Apply AIS mutation refinement

Evaluate fitness (RMSE)

Update global best

Train final optimized model

📂 Dataset Used
3b01bcb8-0b14-4abf-b6f2-c1bfd384ba69.csv


Location:

C:\Users\NXTWAVE\Downloads\Air Quality Risk Prediction & Smart Alert System


The dataset contains numeric pollution indicators which are aggregated into a unified pollution risk target variable.

⚙ Technologies Used

Python

NumPy

Pandas

Scikit-learn

Matplotlib

Seaborn

Folium

Joblib

📦 Installation
pip install pandas numpy matplotlib seaborn scikit-learn joblib folium

🚀 How to Run
python pis_air_quality_pipeline.py

📊 Output Files Generated

All files are saved inside:






![Confusion Matrix Heatmap](comparison_graph.png)






C:\Users\NXTWAVE\Downloads\Air Quality Risk Prediction & Smart Alert System

🧠 Model Files
pis_model.pkl
pis_scaler.pkl

📈 Performance & Results
pis_results.csv
pis_prediction.json

JSON Format Example:
{
    "Hybrid_AIS_PSO": {
        "Best_Params": {
            "n_estimators": 143,
            "max_depth": 18
        },
        "RMSE": 12.54,
        "R2": 0.87
    }
}

📊 Graphs Generated
pis_prediction_graph.png
pis_result_graph.png
pis_comparison_graph.png

1️⃣ Prediction Graph

Actual vs Predicted

2️⃣ Scatter Plot

Prediction distribution accuracy

3️⃣ RMSE Comparison Graph

Model performance summary

🌍 Heatmap
pis_heatmap.html


Interactive pollution heatmap (if latitude & longitude columns exist).

Open in browser to view.

📐 Evaluation Metrics
Metric	Description
RMSE	Root Mean Squared Error
R2	Coefficient of Determination

Lower RMSE = Better performance
Higher R2 (closer to 1) = Better model fit

🏗 Project Structure
Air Quality Risk Prediction & Smart Alert System/
│
├── 3b01bcb8-0b14-4abf-b6f2-c1bfd384ba69.csv
├── pis_air_quality_pipeline.py
├── README.md
│
├── pis_model.pkl
├── pis_scaler.pkl
├── pis_results.csv
├── pis_prediction.json
│
├── pis_prediction_graph.png
├── pis_result_graph.png
├── pis_comparison_graph.png
├── pis_heatmap.html

🔬 Research Contribution

This project demonstrates:

Hybrid Metaheuristic Optimization

Smart Hyperparameter Tuning

Pollution Risk Forecasting

Explainable Performance Evaluation

Geospatial Visualization

The hybrid AIS + PSO model enhances predictive accuracy by combining exploration and exploitation strategies.

🎯 Real-World Applications

Smart City Monitoring

Government Air Quality Surveillance

Health Risk Alert Systems

Environmental Policy Planning

Urban Pollution Control

📈 Future Enhancements

🔥 Add LSTM + Hybrid Optimization

🚨 Real-time Alert Engine

📊 Multi-model comparison (GA, CSA, ACO)

📍 IoT sensor integration

🌐 Streamlit Dashboard deployment

📄 IEEE Research Paper Formatting

👨‍💻 Author
Sagnik Patra
Air Quality Risk Prediction & Smart Alert System
Hybrid AIS + PSO Optimization (PIS Model).
