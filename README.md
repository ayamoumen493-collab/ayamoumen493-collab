# Aya Moumen

**Data Science student · Big Data & Machine Learning**
Bachelor in Data Science at the Higher School of Technology of El Kelaa des Sraghna (ESTK), Cadi Ayyad University, Morocco.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aya%20Moumen-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aya-moumen-4771372a3)
[![Email](https://img.shields.io/badge/Email-ayamoumen493%40gmail.com-24292F?style=flat-square&logo=gmail&logoColor=white)](mailto:ayamoumen493@gmail.com)
![Open to internships](https://img.shields.io/badge/Open%20to-3--month%20internship%20in%20Data%20%2F%20AI-2EA043?style=flat-square)

---

## About me

I am a data science student who enjoys building complete data pipelines, from raw data to a dashboard someone can actually use. My recent work focuses on Big Data engineering (Spark, Kafka, Hadoop, Cassandra) applied to real problems: drought monitoring in Morocco and port congestion from ship tracking data.

I am currently looking for a **3-month internship in Data Science, Data Engineering or AI**.

---

## Education

| Period | Degree | School |
|---|---|---|
| 2026 – 2027 | **Bachelor in Data Science** (in progress) | ESTK, Cadi Ayyad University |
| 2024 – 2026 | **DUT in Data Engineering** | ESTK, Cadi Ayyad University |

---

## Experience

**Intern — OCP Group, Benguerir** · July – August 2025
Built *OCP Laverie Assistant*, an AI virtual assistant for the site's laundry service, using Next.js and the Llama 3.1 language model served through Groq.

**Team Leader & Communication — Jeunes Leaders Marocains (JLM), ESTK chapter** · Volunteer
Lead a student team and manage the club's communication.

---

## Featured projects

> These repositories are private (academic work). Code and documentation are available on request.

### Morocco Climate & Water — Big Data platform
End-to-end data platform that turns 10 years of hourly climate data for 20 Moroccan cities (about 1.75 million rows) into drought, heatwave and water-deficit indicators, plus a live weather stream.

- Data lake on HDFS (raw → bronze → silver → gold) with 11 data-quality rules and a quality gate
- Batch processing with Spark on YARN, a MapReduce job cross-checked against Spark, Hive tables for SQL access
- Live stream with Kafka and Spark Structured Streaming (deduplication, time windows, alerts)
- Next-day temperature forecast with Spark MLlib, orchestration with Airflow
- Web dashboard (FastAPI + React), 15 Docker containers started with one command, tests and CI

`Hadoop` `Spark` `Hive` `Kafka` `Airflow` `PostgreSQL` `FastAPI` `React` `Docker`

### Port Logistics — Measuring waiting times and congestion
Measures how long ships wait and how congested the port of Piraeus (Greece) is, using AIS ship-tracking data from May to December 2017, to help freight forwarders anticipate delays.

- Raw AIS messages replayed into Kafka, cleaned and deduplicated with Spark Structured Streaming
- Detection of ship stop episodes and hourly congestion per zone, stored in Cassandra
- Episode detection validated against an independent reference (7,237 of 7,238 episodes identical)
- Waiting-time and congestion forecasts with Spark MLlib, benchmarked against simple baselines
- Three Grafana dashboards generated from configuration, with tests and CI

`Kafka` `Spark` `Cassandra` `Spark MLlib` `Grafana` `Docker` `Python`

### OCP Laverie Assistant — AI virtual assistant
Virtual assistant built during my internship at OCP Benguerir to answer staff questions about the laundry service.

`Next.js` `Llama 3.1` `Groq`

### Maze game — Object-oriented programming
Desktop maze game designed in pairs to apply object-oriented design (classes, inheritance, polymorphism) with a graphical interface.

`Java` `Swing` `OOP`

---

## Skills

| Area | Tools |
|---|---|
| **Languages** | Python, SQL, R, Java, JavaScript |
| **Data analysis & visualization** | Pandas, NumPy, Matplotlib, Seaborn, Plotly, SciPy, Statsmodels |
| **Machine learning** | Scikit-learn, XGBoost, Spark MLlib · basics of TensorFlow / Keras |
| **Big Data** | Apache Spark (PySpark), Kafka, Hadoop (HDFS, YARN, MapReduce), Hive, Airflow |
| **Databases** | PostgreSQL, MySQL, Cassandra, MongoDB |
| **BI & dashboards** | Power BI, Grafana, Excel (Power Query) |
| **Web & apps** | React, Next.js, Node.js, FastAPI, Streamlit |
| **Tools** | Git, GitHub, Docker, Linux, Jupyter, VS Code |

---

## Languages

Arabic · French · English
