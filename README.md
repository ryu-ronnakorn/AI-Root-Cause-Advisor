# AI Root Cause Advisor

> A concept for production-line monitoring that reads machine and quality KPIs, spots abnormal behaviour, and suggests the most likely root causes so engineers can act faster.

![Status](https://img.shields.io/badge/status-in%20design-orange)
![Domain](https://img.shields.io/badge/domain-industrial%20automation-orange)

> **Project status: In design.** This repository describes the problem, the proposed architecture and the plan for a proof of concept. <!-- TODO: update when a demo exists -->

## 📌 Overview

When OEE drops or scrap rises on a production line, finding *why* often means manually digging through PLC alarms, downtime logs and quality records. That takes time, and the answer depends on who's on shift.

The AI Root Cause Advisor idea:

1. **Collect** line data (PLC tags, alarms, downtime reasons, quality results).
2. **Detect** when a KPI moves outside its normal range.
3. **Correlate** the deviation with the signals that changed at the same time.
4. **Suggest** ranked likely causes with the evidence behind each one. An engineer always makes the final call.

## 🎯 Objectives

- Compute standard KPIs: **OEE** (Availability × Performance × Quality), MTBF, MTTR, scrap rate
- Detect KPI anomalies automatically
- Rank candidate root causes from correlated signals and known failure patterns
- Present results in a dashboard that operators and engineers can read quickly

## ⚙️ Proposed Architecture

```mermaid
flowchart LR
    PLC["PLC / Sensors"] -->|OPC UA / Modbus TCP| GW["Data collector"]
    MES["Downtime &amp; quality logs"] --> GW
    GW --> DB["Time-series DB"]
    DB --> KPI["KPI engine<br/>OEE · MTBF · MTTR"]
    KPI --> AD["Anomaly detection"]
    AD --> RCA["Root-cause ranking<br/>rules + ML / LLM"]
    RCA --> DASH["Dashboard<br/>alerts · ranked causes · evidence"]
```

## 💻 Candidate Technologies

| Layer | Options |
|---|---|
| Data acquisition | OPC UA, Modbus TCP, MQTT |
| Storage | InfluxDB / TimescaleDB / CSV for PoC |
| Analysis | Python (pandas, scikit-learn) |
| Anomaly detection | Statistical control limits (SPC), Isolation Forest |
| Root-cause ranking | Rule base from FMEA + correlation analysis; optional LLM to explain findings in plain language |
| Dashboard | Grafana / Streamlit |

## 🔄 Example Scenario

1. OEE on Line 2 drops from 82 % to 68 % during the night shift.
2. The KPI engine shows the loss is mostly **Performance** (slower cycles), not stops.
3. Correlation finds cycle time rose together with **motor current** on Conveyor C and a rise in **"jam" micro-stops**.
4. Advisor output: *Likely cause #1: Conveyor C mechanical drag (bearing / belt tension). Evidence: current +18 %, micro-stops ×3. Suggested check: inspect belt tension and bearing.*

<!-- TODO: replace with your own scenario, or with real/simulated data once you have it -->

## 🧪 Proof-of-Concept Plan

- [ ] Build a simulated production dataset (normal + injected faults)
- [ ] KPI calculation in Python
- [ ] Anomaly detection on the simulated data
- [ ] Root-cause ranking; measure how often the injected fault ranks #1
- [ ] Simple dashboard

## ⚠️ Limitations

- Correlation is not causation. The tool suggests causes and does not confirm them
- Needs good-quality, time-synchronized data
- Real plant data is usually confidential, so the PoC would use simulated data

## 👨‍💻 My Contribution

- Defined the problem: slow root-cause finding on a feed-mill production line when OEE or energy use (kWh/ton) drops
- Designed the system flow: PLC and sensor data → KPI engine → anomaly detection → root-cause ranking → dashboard, with manager approval for higher-impact actions

## 📚 References

- ISO 22400 – KPIs for manufacturing operations management

## 📄 Project Status

`In Design`

## 📜 License

© 2026 Ronnakorn Suthapornnakul. All rights reserved.
