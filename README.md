Predicting Nonlinear Dynamics with LSTM – Lorenz Attractor

This project demonstrates how to use Deep Learning (LSTM) to model and predict the behavior of the Lorenz Attractor, a famous chaotic nonlinear dynamic system.

The Lorenz system is often used in physics and mathematics to illustrate chaos and unpredictability. By applying ML to it, we show how AI can capture complex temporal patterns in nonlinear systems.

🚀 Features

Simulates the Lorenz Attractor equations.

Prepares time-series data for sequence learning.

Trains an LSTM Neural Network to predict future states.

Visualizes true vs. predicted trajectories in plots.

📂 Project Structure
NonlinearSystems_LSTM/
│── README.md
│── lorenz_lstm.ipynb       # Notebook with code
│── requirements.txt        # Dependencies
│── plots/                  # Prediction vs True plots

⚙️ Installation

Clone this repo and install the required dependencies:

pip install torch numpy matplotlib scikit-learn

📝 Workflow

Data Generation → Solve Lorenz equations to create chaotic time series.

Preprocessing → Normalize & shape into training sequences.

Model Training → Train LSTM to predict the next step in the sequence.

Evaluation → Compare predicted vs. real system trajectories.

Visualization → Plot results to show model accuracy.

📊 Results

Example prediction (X-coordinate):

Blue line → True Lorenz trajectory

Orange line → LSTM predictions

The model successfully learns short-term chaotic patterns.
