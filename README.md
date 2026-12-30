# Real-Time Financial Fraud Detection

A real-time fraud detection system that streams simulated credit-card transactions through Apache Kafka, scores each transaction with a Random Forest model, and visualises results in a Streamlit dashboard.

## How it works

1. `train_model.py` trains a Random Forest classifier (class-weighted for imbalance) and saves it as `model.pkl`.
2. `producer.py` generates transactions and publishes them to the Kafka topic `transactions`.
3. `consumer.py` reads transactions from Kafka, scores them with the trained model, and flags likely fraud.
4. `app.py` is a Streamlit dashboard showing live transactions, fraud alerts, and summary statistics.

## Tech stack

Python, scikit-learn, Apache Kafka, Streamlit, Pandas, NumPy

## Run locally

```bash
pip install -r requirements.txt
python train_model.py
# Start Kafka locally (localhost:9092), then:
python producer.py
streamlit run app.py
```

On Windows, `start.bat` automates starting Zookeeper, Kafka, the producer, and the dashboard.

## Notes

The training data in `train_model.py` is synthetic, generated to demonstrate the streaming + scoring pipeline end to end. The same pipeline can be pointed at a real transaction dataset by replacing the data-generation step.
