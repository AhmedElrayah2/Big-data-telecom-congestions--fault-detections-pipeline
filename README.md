# 📡 Big Data Telecom Congestion & Fault Detection Pipeline

<!-- Badges -->
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apache-kafka)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apache-spark)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana)


> 🚀 An end-to-end real-time pipeline for monitoring telecom network health, detecting congestion, and flagging faults across cell towers.

---

## 🏗️ Project Architecture

This end-to-end pipeline monitors network health in real-time.

* 🟢 **Ingestion:** Apache Kafka simulates tower streams.
* ⚡ **Processing:** Spark Structured Streaming handles in-memory windowing.
* 🗄️ **Storage:** PostgreSQL stores operational metrics.
* 📊 **Visualization:** Grafana tracks live states.

```text
┌──────────────┐    ┌──────────────────┐    ┌──────────────┐    ┌───────────┐
│  Cell Towers │───▶│  Apache Kafka    │───▶│ Spark Stream │───▶│PostgreSQL │
│  (Producer)  │    │  (Message Broker)│    │  (Windowing) │    │ (Storage) │
└──────────────┘    └──────────────────┘    └──────────────┘    └─────┬─────┘
                                                                      │
                                                                      ▼
                                                              ┌───────────────┐
                                                              │    Grafana    │
                                                              │ (Dashboards)  │
                                                              └───────────────┘
