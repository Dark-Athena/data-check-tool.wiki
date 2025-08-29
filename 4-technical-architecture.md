# Technical Architecture

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [DataConsistencyChecker.java](DataConsistencyChecker.java)

</details>



This document provides a comprehensive analysis of the internal architecture, data flow, and technical implementation details of the Data Consistency Checker application. It covers the core application design, database integration patterns, concurrent execution model, and reporting mechanisms.

For information about building and running the application, see [Build and Execution](#5). For configuration options and settings, see [Configuration Reference](#3).

## Core Application Structure

The Data Consistency Checker is implemented as a single Java class `DataConsistencyChecker` that orchestrates the entire validation workflow. The application follows a pipeline architecture with distinct phases for configuration loading, task generation, concurrent execution, and reporting.

```mermaid
graph TB
    subgraph "Main Application Class"
        MAIN["DataConsistencyChecker"]
        CONFIG_LOADER["loadConfig()"]
        EXECUTOR["run()"]
        TASK_GEN["generateCheckTasks()"]
        CONCURRENT_EXEC["executeChecks()"]
        REPORT_GEN["generateReports()"]
    end
    
    subgraph "Core Data Structures"
        CHECKSUM_RESULT["ChecksumResult"]
        CUSTOM_SQL["CustomSql"]
        CHECK_TASK["CheckTask"]
    end
    
    subgraph "Storage Maps"
        ORACLE_RESULTS["oracleResults<br/>ConcurrentHashMap"]
        GAUSS_RESULTS["gaussResults<br/>ConcurrentHashMap"]
        ERRORS["errors<br/>ConcurrentHashMap"]
        SQL_ERRORS["sqlGenErrors<br/>ConcurrentHashMap"]
    end
    
    MAIN --> CONFIG_LOADER
    CONFIG_LOADER --> EXECUTOR
    EXECUTOR --> TASK_GEN
    TASK_GEN --> CONCURRENT_EXEC
    CONCURRENT_EXEC --> REPORT_GEN
    
    TASK_GEN --> CHECK_TASK
    CONCURRENT_EXEC --> CHECKSUM_RESULT
    CHECKSUM_RESULT --> ORACLE_RESULTS
    CHECKSUM_RESULT --> GAUSS_RESULTS
    
    style MAIN fill:#f9f9f9,stroke:#333,stroke-width:2px
    style ORACLE_RESULTS fill:#f9f9f9,stroke:#333,stroke-width:1px
    style GAUSS_RESULTS fill:#f9f9f9,stroke:#333,stroke-width:1px
```

The main execution entry point is the `main()` method [DataConsistencyChecker.java:47-59]() which initializes the checker, loads configuration, and starts the validation process. The core workflow is managed by the `run()` method [DataConsistencyChecker.java:205-244]() which orchestrates the following phases:

| Phase | Method | Purpose |
|-------|--------|---------|
| Schema Expansion | `expandSchemaListToTables()` | Auto-discover tables from configured schemas |
| Filtering | `applyExcludeTableFilters()` | Remove excluded tables |
| Sizing | `getSortedTablesBySize()` | Order tables by size for optimal processing |
| Task Generation | `generateCheckTasks()` | Create checksum SQL for each target |
| Execution | `executeChecks()` | Run validations concurrently |
| Reporting | `generateReports()` | Output detailed and summary reports |

Sources: [DataConsistencyChecker.java:12-59](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/DataConsistencyChecker.java#L12-L59), [DataConsistencyChecker.java:205-244](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/DataConsistencyChecker.java#L205-L244)

## Configuration System Architecture

The configuration system uses SnakeYAML to parse YAML files into Java objects. The `loadConfig()` method [DataConsistencyChecker.java:71-185]() handles the parsing and validation of database connections, performance settings, and check scope definitions.

```mermaid
graph LR
    subgraph "Configuration Sources"
        CONFIG_FILE["config.yml"]
        CMD_ARG["Command Line Args"]
    end
    
    subgraph "YAML Parser"
        SNAKE_YAML["SnakeYAML<br/>yaml.load()"]
    end
    
    subgraph "Configuration Objects"
        DB_CONFIG["databases<br/>oracle/gauss"]
        PERF_CONFIG["performance<br/>thread_count"]
        SCOPE_CONFIG["check_scope<br/>tables/schemas"]
        SCHEMA_MAP["schemaMapping<br/>Map<String,String>"]
    end
    
    subgraph "Application Fields"
        ORACLE_CONN["oracleUrl/User/Password"]
        GAUSS_CONN["gaussUrl/User/Password"]
        THREAD_COUNT["threadCount"]
        TABLE_LIST["tableList"]
        SCHEMA_LIST["schemaList"]
        EXCLUDE_LIST["excludeTableList"]
    end
    
    CONFIG_FILE --> SNAKE_YAML
    CMD_ARG --> SNAKE_YAML
    SNAKE_YAML --> DB_CONFIG
    SNAKE_YAML --> PERF_CONFIG
    SNAKE_YAML --> SCOPE_CONFIG
    
    DB_CONFIG --> ORACLE_CONN
    DB_CONFIG --> GAUSS_CONN
    PERF_CONFIG --> THREAD_COUNT
    SCOPE_CONFIG --> TABLE_LIST
    SCOPE_CONFIG --> SCHEMA_LIST
    SCOPE_CONFIG --> EXCLUDE_LIST
    SCOPE_CONFIG --> SCHEMA_MAP
```

The configuration validation is performed by `validateConfig()` [DataConsistencyChecker.java:190-200]() which ensures all required database connection parameters are present and at least one validation target (table or custom SQL) is configured.

Sources: [DataConsistencyChecker.java:71-185](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/DataConsistencyChecker.java#L71-L185), [DataConsistencyChecker.java:190-200](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/DataConsistencyChecker.java#L190-L200)

## SQL Generation Engine

The core technical innovation of the tool is its SQL generation engine that creates equivalent checksum queries for Oracle and GaussDB. The `generateFormattedSql()` method [DataConsistencyChecker.java:496-604]() uses Oracle's PL/SQL procedures to analyze query structure and generate platform-specific checksum calculations.

### SQL Generation Flow

```mermaid
flowchart TD
    BASE_SQL["Base SQL Query<br/>(SELECT * FROM table)"]
    ORACLE_CONN["Oracle Connection<br/>getOracleConnection()"]
    PLSQL_PROC["PL/SQL Procedure<br/>Dynamic SQL Analysis"]
    
    subgraph "PL/SQL Analysis Engine"
        CURSOR_OPEN["dbms_sql.open_cursor()"]
        SQL_PARSE["dbms_sql.parse()"]
        COL_DESC["dbms_sql.describe_columns()"]
        TYPE_CHECK["Column Type Analysis"]
        FORMAT_GEN["Format Column Generation"]
    end
    
    subgraph "Generated SQL Outputs"
        ORACLE_SQL["Oracle SQL<br/>JSON_OBJECT + DBMS_CRYPTO.HASH"]
        GAUSS_SQL["GaussDB SQL<br/>row_to_json + md5"]
    end
    
    SCHEMA_MAP["Schema Mapping<br/>applySchemaMapping()"]
    CHECK_TASK["CheckTask Object"]
    
    BASE_SQL --> ORACLE_CONN
    ORACLE_CONN --> PLSQL_PROC
    PLSQL_PROC --> CURSOR_OPEN
    CURSOR_OPEN --> SQL_PARSE
    SQL_PARSE --> COL_DESC
    COL_DESC --> TYPE_CHECK
    TYPE_CHECK --> FORMAT_GEN
    
    FORMAT_GEN --> ORACLE_SQL
    FORMAT_GEN --> GAUSS_SQL
    
    GAUSS_SQL --> SCHEMA_MAP
    SCHEMA_MAP --> CHECK_TASK
    ORACLE_SQL --> CHECK_TASK
```

The PL/SQL procedure [DataConsistencyChecker.java:499-575]() performs the following operations:

1. **Column Analysis**: Uses `dbms_sql.describe_columns()` to analyze the target query structure
2. **Type-Specific Formatting**: Applies different formatting rules based on Oracle data types:
   - Date types: `to_char(col,'yyyymmddhh24miss')`
   - Timestamp types: `to_char(col,'yyyymmddhh24missff6')`
   - Numeric types: `to_char(col,'fm99999999999999999999999999999.00000000')`
   - Character types: `rtrim(col)` if `G_RTRIM_CHAR='Y'`
3. **Checksum Generation**: Creates equivalent checksum calculations for both databases

Sources: [DataConsistencyChecker.java:496-604](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/DataConsistencyChecker.java#L496-L604), [DataConsistencyChecker.java:499-575](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/DataConsistencyChecker.java#L499-L575)

## Concurrent Execution Model

The application uses a dual thread pool architecture to maximize database concurrency while avoiding connection conflicts. The `executeChecks()` method [DataConsistencyChecker.java:630-712]() implements this concurrent execution strategy.

### Thread Pool Architecture

```mermaid
graph TB
    subgraph "Main Thread"
        TASK_LIST["List<CheckTask>"]
        COUNTDOWN["CountDownLatch<br/>(tasks.size() * 2)"]
    end
    
    subgraph "Oracle Thread Pool"
        ORACLE_EXECUTOR["ExecutorService<br/>newFixedThreadPool(dbThreadCount)"]
        ORACLE_WORKER1["Oracle-Worker-1"]
        ORACLE_WORKER2["Oracle-Worker-2"]
        ORACLE_WORKERN["Oracle-Worker-N"]
    end
    
    subgraph "GaussDB Thread Pool"
        GAUSS_EXECUTOR["ExecutorService<br/>newFixedThreadPool(dbThreadCount)"]
        GAUSS_WORKER1["GaussDB-Worker-1"]
        GAUSS_WORKER2["GaussDB-Worker-2"]
        GAUSS_WORKERN["GaussDB-Worker-N"]
    end
    
    subgraph "Result Storage"
        ORACLE_RESULTS_MAP["oracleResults<br/>ConcurrentHashMap"]
        GAUSS_RESULTS_MAP["gaussResults<br/>ConcurrentHashMap"]
        EXEC_TIMES["oracleExecutionTimes<br/>gaussExecutionTimes"]
        ERROR_MAP["errors<br/>ConcurrentHashMap"]
    end
    
    TASK_LIST --> ORACLE_EXECUTOR
    TASK_LIST --> GAUSS_EXECUTOR
    
    ORACLE_EXECUTOR --> ORACLE_WORKER1
    ORACLE_EXECUTOR --> ORACLE_WORKER2
    ORACLE_EXECUTOR --> ORACLE_WORKERN
    
    GAUSS_EXECUTOR --> GAUSS_WORKER1
    GAUSS_EXECUTOR --> GAUSS_WORKER2
    GAUSS_EXECUTOR --> GAUSS_WORKERN
    
    ORACLE_WORKER1 --> ORACLE_RESULTS_MAP
    GAUSS_WORKER1 --> GAUSS_RESULTS_MAP
    ORACLE_WORKER1 --> EXEC_TIMES
    GAUSS_WORKER1 --> EXEC_TIMES
    ORACLE_WORKER1 --> ERROR_MAP
    GAUSS_WORKER1 --> ERROR_MAP
    
    ORACLE_WORKER1 --> COUNTDOWN
    GAUSS_WORKER1 --> COUNTDOWN
```

Key architectural decisions in the concurrent execution model:

- **Thread Pool Separation**: Each database gets its own thread pool [DataConsistencyChecker.java:632-642]() to prevent connection conflicts
- **Thread Count Calculation**: `dbThreadCount = Math.max(1, threadCount / 2)` splits configured threads between databases
- **Thread Safety**: All result storage uses `ConcurrentHashMap` [DataConsistencyChecker.java:38-45]() for thread-safe operations
- **Graceful Shutdown**: Implements proper executor shutdown with timeout [DataConsistencyChecker.java:698-709]()

Sources: [DataConsistencyChecker.java:630-712](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/DataConsistencyChecker.java#L630-L712), [DataConsistencyChecker.java:38-45](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/DataConsistencyChecker.java#L38-L45)

## Database Connection Management

Database connections are managed through dynamic driver loading and connection factory methods. The application supports both Oracle and GaussDB through JDBC with configurable driver paths.

### Connection Architecture

```mermaid
graph LR
    subgraph "Driver Management"
        LOAD_DRIVER["loadDriver()"]
        ORACLE_JAR["oracleDriverJar<br/>ojdbc8-12.2.0.1.jar"]
        GAUSS_JAR["gaussDriverJar<br/>gsjdbc4-1.1.jar"]
    end
    
    subgraph "Connection Factories"
        GET_ORACLE["getOracleConnection()"]
        GET_GAUSS["getGaussConnection()"]
    end
    
    subgraph "JDBC Drivers"
        ORACLE_DRIVER["oracle.jdbc.driver.OracleDriver"]
        GAUSS_DRIVER["org.postgresql.Driver"]
    end
    
    subgraph "Database Connections"
        ORACLE_CONN["Oracle Connection"]
        GAUSS_CONN["GaussDB Connection"]
    end
    
    ORACLE_JAR --> LOAD_DRIVER
    GAUSS_JAR --> LOAD_DRIVER
    LOAD_DRIVER --> ORACLE_DRIVER
    LOAD_DRIVER --> GAUSS_DRIVER
    
    GET_ORACLE --> ORACLE_DRIVER
    GET_GAUSS --> GAUSS_DRIVER
    
    ORACLE_DRIVER --> ORACLE_CONN
    GAUSS_DRIVER --> GAUSS_CONN
```

The `loadDriver()` method [DataConsistencyChecker.java:974-989]() handles dynamic JAR loading with fallback logic that checks both specified paths and the `lib/` directory. Connection factories [DataConsistencyChecker.java:948-969]() provide database-specific connection creation with proper error handling.

Sources: [DataConsistencyChecker.java:948-989](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/DataConsistencyChecker.java#L948-L989)

## Data Validation Engine

The core validation logic is implemented in the `executeChecksum()` method [DataConsistencyChecker.java:717-731]() which executes the generated SQL and captures both row count and checksum values in a `ChecksumResult` object [DataConsistencyChecker.java:994-1015]().

### Checksum Calculation Flow

```mermaid
sequenceDiagram
    participant Worker as "Worker Thread"
    participant Conn as "Database Connection"
    participant SQL as "Generated SQL Query"
    participant Result as "ChecksumResult"
    
    Worker->>Conn: executeChecksum(conn, sql)
    Worker->>SQL: stmt.executeQuery(sql)
    SQL->>Conn: Execute checksum query
    Conn-->>SQL: ResultSet (cnt, cksum)
    SQL-->>Worker: rs.getLong(1), rs.getLong(2)
    Worker->>Result: new ChecksumResult(count, checksum)
    Worker->>Worker: Store in ConcurrentHashMap
    Note over Worker: Connection closed in finally block
```

The `ChecksumResult` class stores both the row count and calculated checksum value, enabling detection of both missing/extra rows and data corruption. The `equals()` method [DataConsistencyChecker.java:1004-1009]() compares both values to determine data consistency.

Sources: [DataConsistencyChecker.java:717-731](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/DataConsistencyChecker.java#L717-L731), [DataConsistencyChecker.java:994-1015](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/DataConsistencyChecker.java#L994-L1015)

## Reporting System

The reporting system generates both detailed and summary reports through the `generateReports()` method [DataConsistencyChecker.java:736-743](). Reports are written to the `reports/` directory with timestamp-based filenames.

### Report Generation Architecture

| Report Type | Method | Content |
|-------------|--------|---------|
| Detail Report | `generateDetailReport()` | Full SQL, results, execution times, error details |
| Summary Report | `generateSummaryReport()` | Statistics, consistency rates, item lists |

The detail report [DataConsistencyChecker.java:749-840]() includes:
- Generated SQL statements for both databases
- Execution results and timing information
- Error messages and stack traces
- Detailed consistency comparison results

The summary report [DataConsistencyChecker.java:862-943]() provides:
- Overall statistics and success rates
- Lists of inconsistent and failed items
- SQL generation error summaries

Sources: [DataConsistencyChecker.java:736-943](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/DataConsistencyChecker.java#L736-L943)