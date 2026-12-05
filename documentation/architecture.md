# Olist Data Engineering — Architecture

## Project Architecture

The project uses Microsoft Fabric and follows the Medallion Architecture, consisting of Bronze, Silver and Gold data layers.

```mermaid
flowchart TD
    A["Olist Brazilian E-Commerce Dataset<br/>9 CSV files"]

    subgraph BR["Bronze Layer"]
        B["01 - Bronze Ingestion"]
        C["02 - Bronze Profiling & Validation"]
        D[("9 Bronze Delta Tables")]
    end

    subgraph SL["Silver Layer"]
        E["03 - Silver Transformation"]
        F["04 - Silver Validation"]
        G[("9 Silver Delta Tables")]
    end

    subgraph GL["Gold Layer"]
        H["05 - Gold Transformation"]
        I["06 - Gold Validation"]
        J[("gold_sales")]
        K[("gold_products")]
        L[("gold_delivery")]
    end

    A --> B
    B --> D
    D --> C
    D --> E
    E --> G
    G --> F
    G --> H
    H --> J
    H --> K
    H --> L
    J --> I
    K --> I
    L --> I
```

## Pipeline Orchestration

The `Olist_End_to_End_Data_Pipeline` orchestrates the six notebooks in the following order:

1. Bronze ingestion
2. Bronze profiling and validation
3. Silver transformation
4. Silver validation
5. Gold transformation
6. Gold validation

All six notebook activities completed successfully in the tested pipeline execution.

## Technology Stack

- Microsoft Fabric
- Fabric Lakehouse
- OneLake
- PySpark
- Python
- Delta Lake
- Fabric Data Pipelines