# Quick Start Guide

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [build.sh](build.sh)
- [config.yml.example](config.yml.example)
- [run.sh](run.sh)

</details>



This guide provides the essential steps to get the Data Consistency Checker running for your first Oracle-to-GaussDB comparison. It covers the minimum required setup and initial execution to verify data consistency between databases.

For comprehensive system architecture details, see [Overview](#1). For detailed configuration options, see [Configuration Reference](#3). For complete build and execution information, see [Build and Execution](#5).

## Prerequisites

Before starting, ensure you have the following components available:

| Requirement | Version | Purpose |
|-------------|---------|---------|
| Java JDK | 1.8+ | Compilation and runtime environment |
| Oracle Database | 19c+ | Source database (12c not supported) |
| GaussDB | Any supported version | Target database |
| Oracle JDBC Driver | `ojdbc8-12.2.0.1.jar` | Database connectivity |
| GaussDB JDBC Driver | `gsjdbc4-1.1.jar` | Database connectivity |
| SnakeYAML Library | `snakeyaml-2.3.jar` | Configuration parsing |

**Required Oracle Permissions:**
- `SELECT` on `DBA_TABLES` view
- `EXECUTE` on `DBMS_CRYPTO` package
- `SELECT` access to all tables being checked

Sources: [README.md:24-33](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L24-L33), [build.sh:8-11](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/build.sh#L8-L11)

## Quick Setup Workflow

```mermaid
flowchart TD
    START["Start Setup"] --> PREPARE_DEPS["Prepare Dependencies<br/>lib/snakeyaml-2.3.jar<br/>lib/ojdbc8-12.2.0.1.jar<br/>lib/gsjdbc4-1.1.jar"]
    
    PREPARE_DEPS --> CREATE_CONFIG["Create config.yml<br/>from config.yml.example"]
    
    CREATE_CONFIG --> BUILD_CHOICE{"Choose Platform"}
    
    BUILD_CHOICE -->|Linux| BUILD_LINUX["./build.sh"]
    BUILD_CHOICE -->|Windows| BUILD_WIN["build.bat"]
    
    BUILD_LINUX --> COMPILE_CHECK["Verify DataConsistencyChecker.class<br/>generated successfully"]
    BUILD_WIN --> COMPILE_CHECK
    
    COMPILE_CHECK --> RUN_CHOICE{"Choose Platform"}
    
    RUN_CHOICE -->|Linux| RUN_LINUX["./run.sh"]
    RUN_CHOICE -->|Windows| RUN_WIN["run.bat"]
    
    RUN_LINUX --> CHECK_REPORTS["Check reports/ directory<br/>for output files"]
    RUN_WIN --> CHECK_REPORTS
    
    CHECK_REPORTS --> COMPLETE["Quick Start Complete"]
    
    style BUILD_LINUX fill:#e8f5e8
    style BUILD_WIN fill:#e8f5e8
    style RUN_LINUX fill:#e1f5fe
    style RUN_WIN fill:#e1f5fe
    style CHECK_REPORTS fill:#fff3e0
```

Sources: [README.md:34-70](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L34-L70), [build.sh:1-68](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/build.sh#L1-L68), [run.sh:1-85](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/run.sh#L1-L85)

## Step 1: Prepare Dependencies

Create the required directory structure and place the dependency JAR files:

```bash
mkdir -p lib
# Place the following files in lib/ directory:
# - snakeyaml-2.3.jar
# - ojdbc8-12.2.0.1.jar  
# - gsjdbc4-1.1.jar
```

The build scripts will verify these dependencies exist before compilation.

Sources: [build.sh:22-34](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/build.sh#L22-L34), [README.md:36-41](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L36-L41)

## Step 2: Create Configuration

Copy the example configuration and customize for your databases:

```bash
cp config.yml.example config.yml
```

Edit the minimal required sections in `config.yml`:

```yaml
databases:
  oracle:
    url: "jdbc:oracle:thin:@localhost:1521:orcl"
    user: "your_oracle_user"
    password: "your_oracle_password"
    driver_jar: "ojdbc8-12.2.0.1.jar"
  
  gauss:
    url: "jdbc:postgresql://localhost:5432/your_db"
    user: "your_gauss_user"
    password: "your_gauss_password"
    driver_jar: "gsjdbc4-1.1.jar"

performance:
  thread_count: 4

check_scope:
  tables:
    - "schema.table_name"  # Replace with actual table(s)
```

Sources: [config.yml.example:6-25](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/config.yml.example#L6-L25), [README.md:42-47](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L42-L47)

## Step 3: Build the Application

### Linux/macOS
```bash
chmod +x build.sh
./build.sh
```

### Windows
```cmd
build.bat
```

The build process performs these validations:
- Java environment detection
- Source file `DataConsistencyChecker.java` existence check
- Library dependency verification in `lib/` directory
- Compilation with UTF-8 encoding

Successful compilation generates `DataConsistencyChecker.class`.

Sources: [build.sh:8-49](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/build.sh#L8-L49), [README.md:48-55](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L48-L55)

## Step 4: Execute First Check

### Linux/macOS
```bash
chmod +x run.sh
./run.sh
```

### Windows
```cmd
run.bat
```

### With Custom Configuration
```bash
./run.sh my_custom_config.yml  # Linux
run.bat my_custom_config.yml   # Windows
```

Sources: [run.sh:7-9](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/run.sh#L7-L9), [README.md:57-70](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L57-L70)

## Understanding Output

### Console Output
The application provides real-time progress information:
- Configuration validation status
- Database connection establishment
- Table processing progress
- Error handling for failed checks
- Final summary statistics

### Generated Reports

The tool creates timestamped reports in the `reports/` directory:

| Report Type | Filename Pattern | Content |
|-------------|------------------|---------|
| Detailed Report | `detail_report_yyyyMMdd_HHmmss.txt` | Individual table results, checksums, consistency status |
| Summary Report | `summary_report_yyyyMMdd_HHmmss.txt` | Aggregate statistics, success rates, error summary |

```mermaid
graph LR
    MAIN_APP["DataConsistencyChecker"] --> ORACLE_DB[("Oracle Database")]
    MAIN_APP --> GAUSS_DB[("GaussDB")]
    
    ORACLE_DB --> CHECKSUM_CALC["MD5 Checksum<br/>Calculation"]
    GAUSS_DB --> CHECKSUM_CALC
    
    CHECKSUM_CALC --> COMPARISON["Result Comparison<br/>Engine"]
    
    COMPARISON --> DETAIL_REPORT["detail_report_<timestamp>.txt"]
    COMPARISON --> SUMMARY_REPORT["summary_report_<timestamp>.txt"]
    
    DETAIL_REPORT --> REPORTS_DIR["reports/"]
    SUMMARY_REPORT --> REPORTS_DIR
```

Sources: [README.md:247-261](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L247-L261), [run.sh:49-77](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/run.sh#L49-L77)

## Verification Steps

After execution, verify the setup worked correctly:

1. **Check Exit Code**: The script should complete with exit code 0
2. **Verify Reports**: Look for new files in `reports/` directory
3. **Review Summary**: Check the summary report for overall consistency statistics
4. **Examine Errors**: If any tables failed, review error messages in detailed report

Example successful output pattern:
```
=== Oracle and GaussDB Data Consistency Checker ===
Using config file: config.yml
Using Java version: [version info]
Found dependency library: lib/snakeyaml-2.3.jar
Found dependency library: lib/ojdbc8-12.2.0.1.jar
Found dependency library: lib/gsjdbc4-1.1.jar
Starting data consistency checker...
[processing messages]
Program execution completed
Please check report files in reports directory
```

Sources: [run.sh:5-84](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/run.sh#L5-L84)

## Next Steps

Once you have successfully completed your first check:

- **Expand Scope**: Add more tables or schemas to your configuration. See [Configuration Reference](#3) for schema auto-discovery and bulk table processing
- **Performance Tuning**: Adjust `thread_count` based on your database performance
- **Custom Queries**: Add specific SQL queries for partial data validation
- **Automation**: Integrate the scripts into your CI/CD pipeline or scheduling system

For comprehensive configuration options including schema mapping, exclusion patterns, and custom SQL queries, see [Configuration Reference](#3).

For detailed troubleshooting and advanced execution options, see [Running Consistency Checks](#5.2).

Sources: [README.md:149-220](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L149-L220), [config.yml.example:48-287](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/config.yml.example#L48-L287)