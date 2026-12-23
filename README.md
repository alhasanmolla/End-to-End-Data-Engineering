# Data Engineering with Scala

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Scala](https://img.shields.io/badge/Scala-learning-red.svg)
![Data Engineering](https://img.shields.io/badge/data-engineering-green.svg)

A practical data-engineering learning repository covering Scala, Apache Spark, PySpark, Apache Flink, Apache Kafka, Hadoop, Airflow, dbt, Snowflake, AWS, Databricks, databases, and real-time data pipelines.

This repository is a collection of notes, notebooks, scripts, and small examples. It is designed for learning and experimentation rather than being a single deployable application.

## Technology Stack

| Area | Technologies and examples |
|---|---|
| Languages | Scala, Python, SQL |
| Batch and stream processing | Apache Spark, PySpark, Apache Flink, PyFlink |
| Messaging | Apache Kafka |
| Workflow orchestration | Apache Airflow |
| SQL transformation | dbt |
| Cloud and data platforms | AWS, Snowflake, Databricks |
| Hadoop ecosystem | HDFS, Hive, Sqoop, Spark, Flume |
| Databases | MySQL, PostgreSQL, SQL Server |
| Storage and analytics | Amazon S3, AWS Glue, AWS Athena |
| Security examples | PyCryptodome, AWS SDK, encryption and decryption |

## Repository Overview

### Scala

The [`Scala (programming language)`](./Scala%20%28programming%20language%29/) directory contains Scala fundamentals and Databricks-style exercises, including:

- Printing and string interpolation
- Variables and data types
- Numeric types and limits
- Scala notebooks and exported HTML

### Spark, Delta Lake, and Databricks

[`Spark_DeltaLake_Databrick/`](./Spark_DeltaLake_Databrick/) contains a Scala-to-PySpark notebook and HTML export covering Spark programming concepts and migration between Scala and Python.

### Apache Hadoop Ecosystem

[`Hadoop Ecosystem/`](./Hadoop%20Ecosystem/) contains learning material for:

- [Hadoop Distributed File System (HDFS)](./Hadoop%20Ecosystem/Hadoop%20Distributed%20File%20System%20%28HDFS%29/)
- [Apache Hive](./Hadoop%20Ecosystem/Hive/)
- [Apache Sqoop](./Hadoop%20Ecosystem/Sqoop/)
- [Apache Spark](./Hadoop%20Ecosystem/Spark/)
- [Apache Flume](./Hadoop%20Ecosystem/Flume/)

The HTML files provide browser-readable reference notes.

### Apache Kafka

[`kafka_real_time_data/`](./kafka_real_time_data/) contains several Kafka examples:

| Example | Purpose |
|---|---|
| `complete example` | Kafka producer and PySpark Structured Streaming consumer |
| `Yfinace` | Yahoo Finance data production, consumption, and streaming |
| `databricks` | Kafka producer and consumer scripts for Databricks |
| `ecommerce-transactions` | Ecommerce transaction generation and consumption |
| `high-performance` | High-throughput Kafka and Spark streaming example |
| `pyspark_to_mysql` | Spark-to-MySQL streaming data example |
| `stock-market-kafka-data-engineering-project` | End-to-end stock-market pipeline with AWS and Kafka |

The stock-market project includes a pipeline architecture, Kafka notebooks, sample CSV data, and AWS architecture components such as S3, Glue, Athena, and EC2.

### PyFlink and PySpark

[`PyFlink_Basic/`](./PyFlink_Basic/) contains basic distributed-processing examples:

- `pyflink.py`: PyFlink word-count example
- `pyspark.py`: PySpark Streaming queue example
- `requirements.txt`: PyFlink dependencies
- `requirement_spark.txt`: PySpark and PyFlink dependencies

### Apache Airflow

[`Airflow_etl/`](./Airflow_etl/) contains Airflow DAG examples:

- Twitter/X data collection into CSV files
- MySQL-to-PostgreSQL ETL using pandas and PySpark

Replace all example credentials, database connections, and file paths before running these DAGs.

### dbt

[`dbt-mysql/`](./dbt-mysql/) contains multiple dbt project examples and generated dbt artifacts.

- Starter dbt projects demonstrate source models and schema configuration.
- `sales_data_transformation/` contains a sales summary model with source and schema definitions.

The repository includes logs and compiled artifacts for reference. For a clean project, generate these through dbt instead of committing them manually.

### Snowflake

[`Snowflake/`](./Snowflake/) contains:

- SQL Server-to-Snowflake ETL sample code
- Snowflake and Airflow experiment code
- JSON and Python configuration examples

Update connection details and table schemas before execution.

### AWS and Cryptography

[`cryptography/`](./cryptography/) contains Python examples for:

- AWS integration
- Cryptography basics
- Encryption and decryption
- Reusable helper modules

AWS credentials must be supplied through environment variables or an authenticated AWS profile. Never place access keys or secrets in source files.

## Dataset and Project Files

The repository includes example datasets and notebooks:

- `kafka_real_time_data/stock_data.csv`
- `kafka_real_time_data/stock-market-kafka-data-engineering-project/indexProcessed.csv`
- Stock-market pipeline notebooks
- Kafka producer and consumer scripts
- Hadoop and technology reference HTML exports

## Getting Started

Individual examples use different runtimes and dependencies. There is no single repository-wide virtual environment or build entry point.

### Python prerequisites

Install Python 3 and, for Kafka examples, the Kafka Python client:

```bash
python3 -m pip install --upgrade pip
python3 -m pip install kafka-python pyspark pandas
```

For a specific component, install that component's requirements file:

```bash
python3 -m pip install -r PyFlink_Basic/requirements.txt
python3 -m pip install -r Snowflake/etl_snowflake/requirements.txt
python3 -m pip install -r cryptography/requirements.txt
```

Additional tools may be required for complete examples:

- Apache Kafka and Java
- Apache Spark
- Apache Flink
- Apache Airflow
- dbt
- MySQL or PostgreSQL
- Snowflake
- AWS CLI and AWS account access
- Databricks workspace access

### Scala prerequisites

Use a Scala-enabled environment such as Databricks, IntelliJ IDEA with the Scala plugin, or Spark with Scala support.

## Running the Basic Examples

### PyFlink word count

```bash
cd PyFlink_Basic
python pyflink.py
```

### PySpark Streaming word count

```bash
cd PyFlink_Basic
python pyspark.py
```

### Kafka producer

Start Kafka and Zookeeper or Kafka KRaft locally, then create the required topic. A minimal local Kafka setup can use `kafka-topics.sh`:

```bash
bin/kafka-topics.sh \
  --create \
  --topic customer_activities \
  --bootstrap-server localhost:9092 \
  --partitions 3 \
  --replication-factor 1
```

Run the example producer:

```bash
python "kafka_real_time_data/complete example/kafka_producer.py"
```

The scripts contain placeholders and local connection values. Review each file before running it.

## Configuration and Security

Before using any pipeline:

1. Replace placeholder usernames, passwords, hosts, and database names.
2. Store secrets in environment variables or a secret manager.
3. Configure AWS credentials outside the repository.
4. Update table names and schemas for your database.
5. Verify Kafka topic names and broker addresses.
6. Use local or development resources before production deployment.

Do not commit credentials, private keys, API tokens, or sensitive datasets.

## Repository Structure

```text
.
├── Airflow_etl/
├── Hadoop Ecosystem/
├── PyFlink_Basic/
├── Scala (programming language)/
├── Snowflake/
├── Spark_DeltaLake_Databrick/
├── cryptography/
├── dbt-mysql/
└── kafka_real_time_data/
```

## Status

This repository is an evolving learning collection. Some examples are complete demonstrations, while others are introductory exercises or configuration templates. Individual scripts may require local services, cloud resources, credentials, or environment-specific adjustments.

## Contributing

Contributions are welcome. For focused changes:

1. Fork the repository.
2. Create a feature branch.
3. Keep examples self-contained.
4. Remove credentials and private data.
5. Document prerequisites and expected input/output.
6. Open a pull request.

## License

This project is licensed under the [MIT License](./LICENSE).

## Author

Created by [Al Hasan Molla](https://github.com/alhasanmolla).
