# Walmart Retail Data Warehouse Project Documentation

## Overview

This repository contains a **dbt** project that implements a modern data warehouse for Walmart retail data using **Snowflake** and **AWS S3**.  The pipeline follows a **Bronze → Silver → Gold** architecture and demonstrates:

- Loading raw CSV files from S3 into Snowflake via Snowpipe.
- Using a custom dbt macro (`copy_into_snowflake`) to automate the copy step.
- Implementing **SCD1** for dimension tables (e.g., `walmart_date_dim`).
- Implementing **SCD2** snapshots for historical fact tracking (`walmart_fact_snapshot`).
- Providing a final view (`walmart_fact_view`) that surfaces versioned fact data.

The project showcases best‑practice data modeling, incremental loading, and snapshotting with dbt, making it a solid reference for anyone building a data warehouse on Snowflake.

---

## Installation

### Prerequisites

1. **Python 3.9+**
2. **dbt Core** (or dbt Cloud) – install via pip:
   ```bash
   pip install dbt-core dbt-snowflake
   ```
3. **Snowflake account** with a role that can create databases, schemas, stages, and tables.
4. **AWS S3 bucket** containing the source CSV files (`department.csv`, `stores.csv`, `fact.csv`).
5. **Git** for version control.

### Clone the Repository

```bash
git clone https://github.com/<your‑org>/walmart-retail-dbt.git
cd walmart-retail-dbt
```

### Configure dbt

1. Copy the example profile:
   ```bash
   cp ~/.dbt/profiles.yml.example ~/.dbt/profiles.yml
   ```
2. Edit `~/.dbt/profiles.yml` with your Snowflake connection details:
   ```yaml
   walmart:
     target: dev
     outputs:
       dev:
         type: snowflake
         account: <your_account>
         user: <your_user>
         password: <your_password>
         role: <your_role>
         database: <your_database>
         warehouse: <your_warehouse>
         schema: <your_schema>
         threads: 4
   ```
3. Ensure the S3 bucket name and IAM role ARN are correctly set in the `dbt_project.yml` macro variables.

---

## Usage Examples

### 1. Run the full pipeline

```bash
# Compile and run all models (Bronze → Silver → Gold)
dbt run
```

### 2. Run only a specific layer

```bash
# Bronze layer only
 dbt run --models bronze+   # the `+` includes downstream models if needed

# Silver layer only
 dbt run --models silver+
```

### 3. Execute snapshots (SCD2)

```bash
# Generate or refresh the SCD2 snapshot
 dbt snapshot
```

### 4. Test models

```bash
# Run tests defined in schema.yml files
 dbt test
```

### 5. Generate documentation site

```bash
# Build and serve the dbt docs site locally
 dbt docs generate && dbt docs serve
```

---

## Contribution Guidelines

We welcome contributions! Please follow these steps:

1. **Fork the repository**.
2. **Create a feature branch**:
   ```bash
   git checkout -b feature/<short‑description>
   ```
3. **Make your changes**.  Keep code style consistent (PEP‑8 for Python, standard SQL formatting).
4. **Add or update tests** where applicable (`tests/` directory).
5. **Run the full test suite**:
   ```bash
   dbt test
   ```
6. **Commit with a clear message** and push to your fork.
7. **Open a Pull Request** against the `main` branch.  Include:
   - A brief description of the change.
   - Any relevant issue numbers (e.g., `Closes #12`).
   - Screenshots or query results if the change affects output.

### Code of Conduct

Please be respectful and inclusive.  Follow the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

*For more detailed information, refer to the `README.md` and the dbt documentation.*