## Directory Organization

The project follows a modular architecture organized by data flow and processing stages:

```
pipeline/
├── extraction/          # Data ingestion & extraction scripts
├── transformation/      # dbt models and transformations
│   ├── staging_layers/     # Source system adaptors (layer 1)
│   ├── dimensional_models/ # Conformed dimensions (layer 2)
│   ├── fact_tables/        # Aggregated facts (layer 3)
│   ├── marts/              # Business-ready analytics tables (layer 4)
│   └── custom_analyses/    # Ad-hoc analyses and reports
├── validation/          # Data quality checks & anomaly detection
├── assets/              # Supporting dbt components
│   ├── macros/             # Reusable SQL functions
│   ├── tests/              # dbt tests & assertions
│   ├── seeds/              # Reference data
│   └── snapshots/          # Historical tracking
└── infrastructure/      # Configuration & deployment
