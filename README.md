### Hi, I'm Gabriel 👋

<!-- One line about you: role, what you like building, what you're looking for. -->
Backend engineer focused on real-time data pipelines, distributed systems and testable architecture.

📫 [LinkedIn](https://www.linkedin.com/in/gabriel-crestani)

---

#### 🔎 Featured project: [arbitrage-scanner](https://github.com/crestanigabriel/arbitrage-scanner)

Real-time cross-exchange crypto arbitrage scanner. A **Go** ingestor keeps the Kraken and Coinbase
order books in sync (checksums, sequence numbers, resyncs) and publishes them to **NATS JetStream**
as **Protobuf**. A **Python** detector prices both directions at real depth after taker fees,
tracks each opportunity from open to close, stores it in **TimescaleDB**, and **Grafana** shows it.

[![Market dashboard replaying the demo recording](https://raw.githubusercontent.com/crestanigabriel/arbitrage-scanner/main/docs/images/demo.gif)](https://github.com/crestanigabriel/arbitrage-scanner)

- One Protobuf schema for Go and Python, with buf breaking-change checks and cross-language golden files
- Deterministic record and replay below the exchange adapters; CI replays the demo through the whole stack
- Constructor injection behind small interfaces: every component unit tested with fakes
- Prometheus metrics and tested alert rules, Loki logs, three provisioned Grafana dashboards
- `make up-replay` runs the whole thing locally in Docker, no API keys

**Stack:** Go · Python · NATS JetStream · Protobuf/buf · TimescaleDB · Prometheus · Loki · Grafana · Docker Compose · GitHub Actions
