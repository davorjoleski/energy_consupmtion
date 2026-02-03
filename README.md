Energy Consumption Forecasting with LSTM

This project implements a time-series forecasting model for energy consumption using LSTM neural networks. The goal is to predict future energy demand based on historical consumption and weather-related features.

Dataset

52,000+ records collected at 10-minute intervals

Features include: Weather Temperature (WT), Humidity (WH), Wind Speed (WS), General Diffuse Flow (GDF), Diffuse Flows (DF)

Target: Consumption

Workflow

Data Preprocessing

Merged multiple datasets and converted timestamps to datetime

Aggregated 10-minute observations into hourly intervals

Created lag features (t-6 to t-1) to capture temporal dependencies

Feature Engineering & Scaling

Selected relevant weather and environmental features

Scaled features and target using StandardScaler

Modeling

Built an LSTM neural network with 50 units and ReLU activation

Trained the model for 10 epochs with validation split

Evaluation

Calculated MAE, MSE, RMSE for performance

Visualized predictions vs actual consumption

Results

The model effectively captures temporal dependencies and provides accurate forecasts

Loss curves for training and validation show stable convergence

Prediction plots demonstrate alignment with actual consumption trends

Technologies

Python, Pandas, NumPy, TensorFlow/Keras, Matplotlib
