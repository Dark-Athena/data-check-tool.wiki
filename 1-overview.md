# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [LICENSE](LICENSE)
- [README.md](README.md)

</details>



## Purpose and Scope

The Data Consistency Checker is a Java-based tool designed to verify data consistency between Oracle and GaussDB databases using MD5 checksum comparison. This tool connects to both database systems simultaneously, generates checksums for corresponding tables and custom SQL queries, and produces detailed reports highlighting any data discrepancies.

For detailed configuration options, see [Configuration Reference](#3). For step-by-step setup instructions, see [Quick Start Guide](#2). For information about building and running the application, see [Build and Execution](#5).

## System Architecture

The tool follows a straightforward architecture with clear separation between configuration, execution, and reporting components:

### Core System Components

```mermaid
graph TB
    subgraph "Configuration Layer"
        config_yml["config.yml<br/>Database connections<br/>Check scope<br/>Performance settings"]
        config_example["config.yml.example<br/>Configuration template"]
        yaml_parser["SnakeYAML-2.3.jar<br/>YAML configuration parser"]
    end
    
    subgraph "Application Core"
        main_app["DataConsistencyChecker.java<br/>Main application logic<br/>Checksum generation<br/>Comparison engine"]
        compiled_class["DataConsistencyChecker.class<br/>Compiled bytecode"]
    end
    
    subgraph "Database Connectivity"
        oracle_driver["ojdbc8-12.2.0.1.jar<br/>Oracle JDBC driver"]
        gauss_driver["gsjdbc4-1.1.jar<br/>GaussDB JDBC driver"]
    end
    
    subgraph "Build System"
        build_sh["build.sh<br/>Linux build script"]
        build_bat["build.bat<br/>Windows build script"]
    end
    
    subgraph "Runtime System" 
        run_sh["run.sh<br/>Linux execution script"]
        run_bat["run.bat<br/>Windows execution script"]
    end
    
    subgraph "Target Databases"
        oracle_db[("Oracle Database<br/>Source data<br/>DBA_TABLES metadata")]
        gauss_db[("GaussDB<br/>Target data<br/>Comparison target")]
    end
    
    subgraph "Output"
        reports_dir["reports/<br/>Output directory"]
        detail_report["detail_report_yyyyMMdd_HHmmss.txt"]
        summary_report["summary_report_yyyyMMdd_HHmmss.txt"]
    end
    
    config_yml --> yaml_parser
    yaml_parser --> main_app
    main_app --> compiled_class
    
    build_sh --> compiled_class
    build_bat --> compiled_class
    
    run_sh --> compiled_class
    run_bat --> compiled_class
    
    oracle_driver --> oracle_db
    gauss_driver --> gauss_db
    
    compiled_class --> oracle_db
    compiled_class --> gauss_db
    
    compiled_class --> detail_report
    compiled_class --> summary_report
    
    detail_report --> reports_dir
    summary_report --> reports_dir
    
    config_example -.-> config_yml
```

**Sources: ** [README.md:1-316](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L1-L316), [LICENSE:70-71](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/LICENSE#L70-L71), system architecture diagrams

## Data Processing Workflow

The application implements a multi-threaded data consistency checking workflow:

### Execution Flow

```mermaid
flowchart TD
    start([Application Start]) --> load_config["Load config.yml<br/>Parse YAML configuration<br/>Validate database connections"]
    
    load_config --> expand_schemas["Schema Expansion<br/>Query DBA_TABLES<br/>Auto-discover tables"]
    
    expand_schemas --> generate_tasks["Generate Check Tasks<br/>Format table queries<br/>Process custom SQL<br/>Sort by table size"]
    
    generate_tasks --> create_threads["Create Thread Pool<br/>Configurable concurrency<br/>Initialize workers"]
    
    create_threads --> parallel_exec["Parallel Execution<br/>Execute Oracle queries<br/>Execute GaussDB queries<br/>Calculate MD5 checksums"]
    
    parallel_exec --> compare_results["Compare Results<br/>Match checksums<br/>Identify inconsistencies<br/>Record errors"]
    
    compare_results --> generate_reports["Generate Reports<br/>Create detail report<br/>Create summary report<br/>Calculate statistics"]
    
    generate_reports --> complete([Process Complete])
    
    subgraph "MD5 Checksum Process"
        extract_data["Extract column data<br/>Format by data type<br/>Handle NULL values"]
        format_text["Format to long text<br/>JSON returning BLOB<br/>Support >4000 chars"]
        calc_md5["Calculate MD5 hash<br/>Split into 4 integers<br/>Sum column values"]
        
        extract_data --> format_text
        format_text --> calc_md5
    end
    
    parallel_exec --> extract_data
```

**Sources: ** [README.md:7-13](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L7-L13), [README.md:221-228](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L221-L228)

## Key Application Components

### Main Application Structure

| Component | File | Purpose |
|-----------|------|---------|
| **Core Application** | `DataConsistencyChecker.java` | Main application logic, checksum generation, database connectivity |
| **Configuration** | `config.yml` | Runtime configuration for database connections and check scope |
| **Configuration Template** | `config.yml.example` | Detailed configuration example with all available options |
| **Build Scripts** | `build.sh`, `build.bat` | Platform-specific compilation scripts |
| **Runtime Scripts** | `run.sh`, `run.bat` | Platform-specific execution scripts |

**Sources: ** [README.md:15-23](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L15-L23), [README.md:47-70](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L47-L70)

### Database Integration

The tool integrates with two database systems using JDBC drivers:

```mermaid
graph LR
    subgraph "Oracle Integration"
        oracle_jdbc["ojdbc8-12.2.0.1.jar<br/>Oracle JDBC driver"]
        oracle_features["DBA_TABLES queries<br/>DBMS_CRYPTO functions<br/>JSON BLOB support"]
    end
    
    subgraph "GaussDB Integration" 
        gauss_jdbc["gsjdbc4-1.1.jar<br/>GaussDB JDBC driver"]
        gauss_features["PostgreSQL compatibility<br/>Standard SQL support"]
    end
    
    subgraph "Application Core"
        data_checker["DataConsistencyChecker<br/>Connection management<br/>Query execution<br/>Result comparison"]
    end
    
    oracle_jdbc --> data_checker
    gauss_jdbc --> data_checker
    
    data_checker --> oracle_features
    data_checker --> gauss_features
```

**Sources: ** [README.md:28-32](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L28-L32), [README.md:36-41](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L36-L41)

## Dependencies and Build System

### External Dependencies

| Library | File | Version | Purpose |
|---------|------|---------|---------|
| **Oracle JDBC** | `ojdbc8-12.2.0.1.jar` | 12.2.0.1 | Oracle database connectivity |
| **GaussDB JDBC** | `gsjdbc4-1.1.jar` | 1.1 | GaussDB database connectivity |
| **SnakeYAML** | `snakeyaml-2.3.jar` | 2.3 | YAML configuration parsing |

**Sources: ** [README.md:30-31](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L30-L31), [README.md:39-40](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L39-L40), dependencies diagrams

### System Requirements

- **Java Runtime:** JDK 1.8 or higher
- **Oracle Server:** 19c or higher (12c not supported)
- **Database Permissions:** 
  - Oracle: `DBA_TABLES` view access, `DBMS_CRYPTO` execution rights
  - GaussDB: Table read permissions
- **Platform Support:** Windows (cmd) and Linux (bash)

**Sources: ** [README.md:24-32](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L24-L32), [README.md:264-294](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L264-L294)

## Output and Reporting

The application generates timestamped reports in the `reports/` directory:

### Report Types

| Report Type | File Pattern | Content |
|-------------|--------------|---------|
| **Detailed Report** | `detail_report_yyyyMMdd_HHmmss.txt` | Individual check results, checksum values, consistency status, error details |
| **Summary Report** | `summary_report_yyyyMMdd_HHmmss.txt` | Overall statistics, consistency rates, error classifications, project counts |

**Sources: ** [README.md:247-261](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L247-L261)

### Error Handling Strategy

The tool implements comprehensive error handling with graceful degradation:

- **Non-blocking execution:** Failed checks don't stop remaining operations
- **Error classification:** Distinguishes SQL generation errors from execution errors  
- **Detailed logging:** All errors recorded in reports and console output
- **Graceful degradation:** Application continues processing despite individual failures

**Sources: ** [README.md:230-244](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L230-L244)

## License and Legal Framework

This project is licensed under the Mulan Permissive Software License, Version 2 (Mulan PSL v2), a Chinese open-source license with international legal effect. The tool is copyrighted by `darkathena@qq.com` for the period 2025-2028.

For complete licensing information, see [Legal and Licensing](#7.2).

**Sources: ** [LICENSE:70-71](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/LICENSE#L70-L71), [LICENSE:185-194](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/LICENSE#L185-L194)