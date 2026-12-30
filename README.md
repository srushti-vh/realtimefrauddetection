# Real-Time Financial Fraud Detection

A demo of a real-time fraud detection system. A producer streams simulated card transactions through Apache Kafka, a Random Forest model scores each transaction, and a Streamlit dashboard shows live statistics and fraud alerts.

## How it works

1. `train_model.py` trains a Random Forest classifier (class-weighted for imbalance) on synthetic data and saves it as `model.pkl`.
2. `producer.py` generates transactions (amount and how often the card was used) and publishes them to the Kafka topic `transactions`.
3. `consumer.py` reads transactions from Kafka, scores them with the model and prints whether each looks like fraud. It runs on its own in a terminal.
4. `app.py` is a Streamlit dashboard. It reads the same Kafka topic, scores each transaction and shows live counts, charts, the latest fraud alert and a table of recent transactions. The sidebar also has a manual check where you enter an amount and frequency.

## Tech stack

Python, scikit-learn, Apache Kafka (kafka-python), Streamlit, Pandas, NumPy

## Run locally

```bash
pip install -r requirements.txt
python train_model.py
# Start Zookeeper and Kafka (localhost:9092) and create the topic "transactions", then:
python producer.py
streamlit run app.py
```

On Windows, `start.bat` starts Zookeeper, Kafka, the producer and the dashboard. Edit `KAFKA_HOME` in the file to point at your Kafka folder.

## Limits

- **The data is synthetic.** `train_model.py` generates 1,000 rows (800 normal, 200 fraud) using two features, `amount` and `frequency`. The fraud and normal rows barely overlap, so the model scores 100% on its test split. That number shows the pipeline works end to end. It says nothing about how the model would do on real transactions.
- Only two features are used, and there is no real dataset. To use real data, replace the data-generation step in `train_model.py` and the fields in `producer.py`.
- There is no database. Transactions are kept in memory in the dashboard (the last 200) and are lost when it stops.
- There is no Spark. The consumer and the dashboard read Kafka directly with `kafka-python`.
- There are no automated tests yet.
