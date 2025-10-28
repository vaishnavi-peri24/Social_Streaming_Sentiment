# Social Streaming Sentiment 

## Overview
Producer → Kafka topic → Consumer (VADER sentiment) → MongoDB  → Streamlit dashboard.

## Prereqs
- Python 3.9+
- Kafka (Docker or local)
- MongoDB (Docker or local)
- Docker & Docker Compose (optional)
- PowerShell / Terminal

## Run
1. Start Kafka/Zookeeper (docker-compose or local).
2. Create topic (optional): 
   `.\kafka-topics.bat --create --topic social_feed --bootstrap-server localhost:9092`
3. Start consumer to Mongo:
   `python kafka-consumer\consumer_to_mongo.py --broker localhost:9092`
4. Start producer:
   `python kafka-producer\producer.py --broker localhost:9092`
5. Start dashboard:
   `streamlit run dashboard\app.py`

