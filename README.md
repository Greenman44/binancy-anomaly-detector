# binancy-anomaly-detector
A lightweight, open-source data pipeline that ingests live Binance trade streams via WebSocket, processes them in real time using Kafka and Faust, detects statistical price anomalies (e.g., flash crashes, pump-and-dumps), stores time-series data in TimescaleDB, and visualizes everything in Grafana — all runnable locally with Docker.
