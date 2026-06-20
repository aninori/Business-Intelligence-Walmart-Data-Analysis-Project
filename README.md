# Walmart Retail Data Warehouse

## Project Overview

This repository implements a **modern data warehouse** for Walmart retail data using **dbt**, **Snowflake**, and **AWS S3**. It demonstrates both **Slowly Changing Dimension Type 1 (SCD‑1)** for dimension tables and **Slowly Changing Dimension Type 2 (SCD‑2)** for historical fact tracking.

The project follows a classic **Bronze → Silver → Gold** architecture:

- **Bronze** – Raw data landing tables that mirror the source CSV files.
- **Silver** – Cleaned and transformed staging models (e.g., date and store dimensions).
- **Gold** – Business‑ready views and snapshots that provide versioned analytics.

## Table of Contents

- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

## Installation

### Prerequisites

- **Python 3.9+**
- **dbt Core** (`pip install dbt-core dbt-snowflake`)
- Access to a **Snowflake** account (account identifier, username/password or key‑pair authentication)
- **AWS S3** bucket containing the source CSV files (`department.csv`, `stores.csv`, `fact.csv`)
- (Optional) **dbt Cloud** account for CI/CD orchestration

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/your‑org/walmart-retail-data-warehouse.git
   cd walmart-retail-data-warehouse
   ```

2. **Create a virtual environment and install dependencies**
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   pip install -r requirements.txt  # Add a requirements file if needed later
   ```

3. **Install the Snowflake adapter for dbt**
   ```bash
   pip install dbt-snowflake
   ```

4. **Configure dbt profile**
   Edit or create `~/.dbt/profiles.yml` with your Snowflake credentials. Example:
   ```yaml
   walmart:
     target: dev
     outputs:
       dev:
         type: snowflake
         account: <your_account>
         user: <your_user>
         password: <your_password>   # Or use private_key_path for key‑pair auth
         role: <your_role>
         warehouse: <your_warehouse>
         database: <your_database>
         schema: <your_schema>
         threads: 4
   ```

5. **Set up AWS access**
   Ensure the Snowflake IAM role used by the account has permission to read from the S3 bucket, or configure an external stage in Snowflake that points to the bucket.

## Configuration

- **`dbt_project.yml`** – Contains model configurations, materializations, and pre‑hook macros.
- **`macros/copy_into_snowflake.sql`** – Macro that loads CSV files from S3 into Snowflake tables before each run.
- **`snapshots/walmart_fact_snapshot.sql`** – Defines the SCD‑2 snapshot logic for the fact table.

If you need to change the S3 bucket or file names, edit the macro and the corresponding model files.

## Usage

### Running dbt models

```bash
# Run the entire pipeline (bronze → silver → gold)
 dbt run

# Run only a specific layer
 dbt run --select bronze+   # bronze and downstream models
 dbt run --select silver+   # silver and downstream models
 dbt run --select gold      # only gold layer
```

### Testing

```bash
# Execute dbt tests defined in schema.yml files
 dbt test
```

### Generating snapshots (SCD‑2)

```bash
 dbt snapshot
```

Snapshots capture historical changes in the fact table and are materialized as versioned rows in the `gold` layer.

## Project Structure

```
├── dbt_project.yml                 # dbt project configuration
├── macros/
│   └── copy_into_snowflake.sql     # Macro to load CSVs from S3
├── models/
│   ├── bronze/
│   │   └── schema.yml              # Raw landing tables
│   ├── silver/
│   │   ├── walmart_date_dim.sql    # SCD‑1 dimension
│   │   ├── walmart_store_dim.sql   # SCD‑1 dimension with composite key
│   │   └── walmart_fact_table_source.sql
│   └── gold/
│       └── walmart_fact_view.sql  # Final SCD‑2 view
├── snapshots/
│   └── walmart_fact_snapshot.sql   # SCD‑2 snapshot definition
├── seeds/                          # (Optional) seed CSV files for testing
├── tests/                          # Additional dbt tests
└── README.md                       # This documentation
```

## Contributing

Contributions are welcome! Please follow these steps:

1. **Fork the repository** and clone your fork.
2. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes** and ensure all dbt tests pass:
   ```bash
   dbt test
   ```
4. **Commit your work** with a clear commit message.
5. **Push to your fork** and open a Pull Request against the `main` branch.

### Code Style

- Use uppercase for SQL keywords and snake_case for identifiers.
- Keep model files in the appropriate layer directory.
- Update `schema.yml` files when adding new models or tests.

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for details.

---

*Happy modeling!*




