# Development Guide

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitignore](.gitignore)
- [LICENSE](LICENSE)
- [README.md](README.md)

</details>



This document provides comprehensive information for developers who want to contribute to, modify, or extend the Data Consistency Checker tool. It covers project structure, development environment setup, build processes, and coding practices. For end-user instructions on building and running the application, see [Building the Application](#5.1) and [Running Consistency Checks](#5.2). For configuration details, see [Configuration Reference](#3).

## Project Structure Overview

The Data Consistency Checker follows a simple, flat project structure optimized for easy development and deployment across multiple platforms.

### Directory Layout

```mermaid
graph TD
    ROOT["/ (Project Root)"] --> SOURCE_FILES["Source Files"]
    ROOT --> BUILD_SYSTEM["Build System"]
    ROOT --> RUNTIME_SYSTEM["Runtime System"]
    ROOT --> DEPENDENCIES["Dependencies"]
    ROOT --> DEVELOPMENT_CONFIG["Development Configuration"]
    ROOT --> OUTPUT["Output Directory"]
    
    SOURCE_FILES --> JAVA_SOURCE["DataConsistencyChecker.java"]
    SOURCE_FILES --> CONFIG_TEMPLATE["config.yml.example"]
    
    BUILD_SYSTEM --> BUILD_LINUX["build.sh"]
    BUILD_SYSTEM --> BUILD_WINDOWS["build.bat"]
    
    RUNTIME_SYSTEM --> RUN_LINUX["run.sh"]
    RUNTIME_SYSTEM --> RUN_WINDOWS["run.bat"]
    RUNTIME_SYSTEM --> USER_CONFIG["config.yml"]
    
    DEPENDENCIES --> LIB_DIR["lib/"]
    LIB_DIR --> ORACLE_JDBC["ojdbc8-12.2.0.1.jar"]
    LIB_DIR --> GAUSS_JDBC["gsjdbc4-1.1.jar"]
    LIB_DIR --> YAML_PARSER["snakeyaml-2.3.jar"]
    
    DEVELOPMENT_CONFIG --> GITIGNORE[".gitignore"]
    DEVELOPMENT_CONFIG --> LICENSE_FILE["LICENSE"]
    DEVELOPMENT_CONFIG --> README["README.md"]
    
    OUTPUT --> REPORTS_DIR["reports/"]
    OUTPUT --> COMPILED_CLASS["DataConsistencyChecker.class"]
```

Sources: [.gitignore:1-3](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/.gitignore#L1-L3), [README.md:15-22](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L15-L22)

### Core Files and Their Purposes

| File Type | File Name | Purpose | Development Role |
|-----------|-----------|---------|------------------|
| Source Code | `DataConsistencyChecker.java` | Main application logic | Primary development target |
| Configuration | `config.yml.example` | Configuration template | Reference for config structure |
| Build Scripts | `build.sh`, `build.bat` | Cross-platform compilation | Build automation |
| Runtime Scripts | `run.sh`, `run.bat` | Cross-platform execution | Deployment automation |
| Documentation | `README.md` | User and developer documentation | Project documentation |
| Legal | `LICENSE` | Mulan PSL v2 license terms | Legal framework |
| Version Control | `.gitignore` | Git ignore patterns | Development workflow |

Sources: [README.md:15-22](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L15-L22), [LICENSE:1-195](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/LICENSE#L1-L195), [.gitignore:1-3](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/.gitignore#L1-L3)

## Development Environment Setup

### Prerequisites

The development environment requires specific versions and components for consistent builds across platforms.

```mermaid
graph LR
    DEV_ENV["Development Environment"] --> JAVA_REQ["Java Requirements"]
    DEV_ENV --> PLATFORM_REQ["Platform Requirements"]
    DEV_ENV --> DATABASE_REQ["Database Requirements"]
    DEV_ENV --> DEPS_REQ["Dependencies"]
    
    JAVA_REQ --> JDK_VERSION["JDK 1.8+"]
    JDK_VERSION --> JAVAC["javac compiler"]
    JDK_VERSION --> JAVA_RUNTIME["java runtime"]
    
    PLATFORM_REQ --> WINDOWS_SUPPORT["Windows (cmd)"]
    PLATFORM_REQ --> LINUX_SUPPORT["Linux (bash)"]
    
    DATABASE_REQ --> ORACLE_ACCESS["Oracle 19c+ access"]
    DATABASE_REQ --> GAUSS_ACCESS["GaussDB access"]
    DATABASE_REQ --> DBA_PERMISSIONS["DBA_TABLES permissions"]
    DATABASE_REQ --> CRYPTO_PERMISSIONS["dbms_crypto permissions"]
    
    DEPS_REQ --> LIB_DIRECTORY["lib/ directory"]
    LIB_DIRECTORY --> JDBC_DRIVERS["JDBC drivers"]
    LIB_DIRECTORY --> YAML_LIBRARY["SnakeYAML library"]
```

Sources: [README.md:24-32](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L24-L32), [README.md:36-41](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L36-L41)

### Required Dependencies

The application depends on three external JAR libraries that must be placed in the `lib/` directory:

| Library | File Name | Version | Purpose |
|---------|-----------|---------|---------|
| Oracle JDBC Driver | `ojdbc8-12.2.0.1.jar` | 12.2.0.1 | Oracle database connectivity |
| GaussDB JDBC Driver | `gsjdbc4-1.1.jar` | 1.1 | GaussDB database connectivity |
| SnakeYAML | `snakeyaml-2.3.jar` | 2.3 | YAML configuration parsing |

Sources: [README.md:36-41](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L36-L41)

## Build System Architecture

The build system provides cross-platform compilation capabilities through platform-specific scripts that follow identical logic.

### Build Process Flow

```mermaid
flowchart TD
    START["Developer Initiates Build"] --> PLATFORM_CHOICE{"Select Platform"}
    
    PLATFORM_CHOICE -->|Windows| BUILD_BAT["build.bat"]
    PLATFORM_CHOICE -->|Linux| BUILD_SH["build.sh"]
    
    BUILD_BAT --> CHECK_JAVA_WIN["Check Java JDK availability"]
    BUILD_SH --> CHECK_JAVA_LIN["Check Java JDK availability"]
    
    CHECK_JAVA_WIN --> VERIFY_SOURCE_WIN["Verify DataConsistencyChecker.java exists"]
    CHECK_JAVA_LIN --> VERIFY_SOURCE_LIN["Verify DataConsistencyChecker.java exists"]
    
    VERIFY_SOURCE_WIN --> CHECK_LIB_WIN["Check lib/ directory and JARs"]
    VERIFY_SOURCE_LIN --> CHECK_LIB_LIN["Check lib/ directory and JARs"]
    
    CHECK_LIB_WIN --> COMPILE_WIN["javac -cp lib/* DataConsistencyChecker.java"]
    CHECK_LIB_LIN --> COMPILE_LIN["javac -cp lib/* DataConsistencyChecker.java"]
    
    COMPILE_WIN --> SUCCESS["DataConsistencyChecker.class generated"]
    COMPILE_LIN --> SUCCESS
    
    CHECK_JAVA_WIN -->|Missing| ERROR_JAVA["Error: JDK not found"]
    CHECK_JAVA_LIN -->|Missing| ERROR_JAVA
    
    VERIFY_SOURCE_WIN -->|Missing| ERROR_SOURCE["Error: Source file not found"]
    VERIFY_SOURCE_LIN -->|Missing| ERROR_SOURCE
    
    CHECK_LIB_WIN -->|Missing| ERROR_DEPS["Error: Dependencies not found"]
    CHECK_LIB_LIN -->|Missing| ERROR_DEPS
```

Sources: [README.md:48-55](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L48-L55)

### Build Script Implementation

Both build scripts implement identical validation and compilation logic:

1. **Environment Validation**: Verify JDK availability and version compatibility
2. **Source Verification**: Confirm `DataConsistencyChecker.java` exists
3. **Dependency Checking**: Validate all required JAR files in `lib/` directory
4. **Compilation**: Execute `javac` with appropriate classpath configuration
5. **Error Handling**: Provide clear error messages for missing components

Sources: [README.md:48-55](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L48-L55)

## Source Code Organization

The application follows a single-file architecture with the main logic contained in `DataConsistencyChecker.java`. This design choice optimizes for simplicity and ease of deployment.

### Application Components

```mermaid
graph TB
    MAIN_CLASS["DataConsistencyChecker.java"] --> CONFIG_LOADER["Configuration Loading"]
    MAIN_CLASS --> CONNECTION_MANAGER["Database Connection Management"]
    MAIN_CLASS --> SCHEMA_PROCESSOR["Schema Processing"]
    MAIN_CLASS --> SQL_GENERATOR["SQL Generation Engine"]
    MAIN_CLASS --> EXECUTION_ENGINE["Concurrent Execution Engine"]
    MAIN_CLASS --> COMPARISON_ENGINE["Result Comparison"]
    MAIN_CLASS --> REPORT_GENERATOR["Report Generation"]
    
    CONFIG_LOADER --> YAML_PARSER["SnakeYAML Integration"]
    CONFIG_LOADER --> VALIDATION["Configuration Validation"]
    
    CONNECTION_MANAGER --> ORACLE_DRIVER["Oracle JDBC Driver"]
    CONNECTION_MANAGER --> GAUSS_DRIVER["GaussDB JDBC Driver"]
    
    SCHEMA_PROCESSOR --> DBA_TABLES_QUERY["DBA_TABLES Query"]
    SCHEMA_PROCESSOR --> SCHEMA_EXPANSION["Automatic Schema Expansion"]
    
    SQL_GENERATOR --> METADATA_ANALYSIS["Column Metadata Analysis"]
    SQL_GENERATOR --> CHECKSUM_SQL["MD5 Checksum SQL Generation"]
    
    EXECUTION_ENGINE --> THREAD_POOL["Configurable Thread Pool"]
    EXECUTION_ENGINE --> CONCURRENT_QUERIES["Parallel Query Execution"]
    
    COMPARISON_ENGINE --> RESULT_MATCHING["Oracle vs GaussDB Matching"]
    COMPARISON_ENGINE --> INCONSISTENCY_DETECTION["Inconsistency Detection"]
    
    REPORT_GENERATOR --> DETAIL_REPORTS["detail_report_*.txt"]
    REPORT_GENERATOR --> SUMMARY_REPORTS["summary_report_*.txt"]
```

Sources: [README.md:17](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L17)

### Key Implementation Areas

1. **Configuration Management**: YAML parsing and validation using SnakeYAML
2. **Database Connectivity**: Multi-database connection handling with JDBC drivers
3. **Metadata Processing**: Oracle `DBA_TABLES` integration for schema discovery
4. **SQL Generation**: Dynamic SQL generation for checksum calculations
5. **Concurrency Control**: Thread pool management for parallel execution
6. **Result Processing**: Checksum comparison and inconsistency detection
7. **Report Generation**: Structured output generation with timestamps

Sources: [README.md:87-148](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L87-L148)

## Version Control Configuration

The project uses Git for version control with specific ignore patterns defined in `.gitignore`.

### Git Ignore Patterns

```mermaid
graph LR
    GITIGNORE[".gitignore"] --> REPORTS_IGNORE["/reports/*"]
    GITIGNORE --> CLASS_IGNORE["/*.class"]
    GITIGNORE --> GITHUB_IGNORE["/.github/*"]
    
    REPORTS_IGNORE --> PREVENT_REPORT_TRACKING["Prevents tracking of generated reports"]
    CLASS_IGNORE --> PREVENT_BINARY_TRACKING["Prevents tracking of compiled Java classes"]
    GITHUB_IGNORE --> PREVENT_GITHUB_CONFIG["Prevents tracking of GitHub configuration"]
```

Sources: [.gitignore:1-3](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/.gitignore#L1-L3)

### Tracked vs Ignored Files

| File Category | Tracking Status | Rationale |
|---------------|----------------|-----------|
| Source Code (`*.java`) | Tracked | Core development artifacts |
| Configuration Templates (`*.example`) | Tracked | Reference implementations |
| Build Scripts (`*.sh`, `*.bat`) | Tracked | Build automation |
| Documentation (`*.md`) | Tracked | Project documentation |
| Legal Files (`LICENSE`) | Tracked | Legal compliance |
| Compiled Classes (`*.class`) | Ignored | Generated artifacts |
| Runtime Configuration (`config.yml`) | Ignored | User-specific settings |
| Generated Reports (`reports/*`) | Ignored | Runtime output |
| GitHub Configuration (`.github/*`) | Ignored | Platform-specific automation |

Sources: [.gitignore:1-3](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/.gitignore#L1-L3)

## Legal and Licensing Framework

The project operates under the Mulan Permissive Software License, Version 2 (Mulan PSL v2), which provides a comprehensive legal framework for contributions and distribution.

### License Overview

```mermaid
graph TD
    LICENSE["Mulan PSL v2"] --> COPYRIGHT_GRANT["Copyright License Grant"]
    LICENSE --> PATENT_GRANT["Patent License Grant"]
    LICENSE --> RESTRICTIONS["Distribution Restrictions"]
    LICENSE --> DISCLAIMERS["Warranty Disclaimers"]
    
    COPYRIGHT_GRANT --> PERPETUAL["Perpetual, worldwide, royalty-free"]
    COPYRIGHT_GRANT --> NON_EXCLUSIVE["Non-exclusive, irrevocable"]
    COPYRIGHT_GRANT --> REPRODUCTION["Rights: reproduce, use, modify, distribute"]
    
    PATENT_GRANT --> PATENT_SCOPE["Limited to contributor's patents"]
    PATENT_GRANT --> TERMINATION_CLAUSE["Terminates on patent litigation"]
    
    RESTRICTIONS --> LICENSE_COPY["Must provide license copy"]
    RESTRICTIONS --> RETAIN_NOTICES["Retain copyright/patent notices"]
    
    DISCLAIMERS --> NO_WARRANTY["No express or implied warranties"]
    DISCLAIMERS --> LIABILITY_LIMIT["No liability for damages"]
```

Sources: [LICENSE:111-135](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/LICENSE#L111-L135), [LICENSE:22-35](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/LICENSE#L22-L35)

### Copyright Attribution

The project copyright is attributed to `darkathena@qq.com` for the years 2025-2028, as specified in the license file:

```
Copyright (c) [2025-2028] [darkathena@qq.com]
[data-check-tool] is licensed under Mulan PSL v2.
```

Sources: [LICENSE:70-71](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/LICENSE#L70-L71), [LICENSE:185-186](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/LICENSE#L185-L186)

### Contribution Guidelines

Contributors must understand that their contributions will be subject to the Mulan PSL v2 license terms, which include:

1. **Copyright Grant**: Contributions become part of the licensed software
2. **Patent Grant**: Contributors grant patent licenses for their contributions
3. **License Compatibility**: All contributions must be compatible with Mulan PSL v2
4. **Attribution Requirements**: Maintain copyright and license notices

Sources: [LICENSE:111-135](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/LICENSE#L111-L135)

## Development Workflow

### Code Modification Process

1. **Environment Setup**: Ensure JDK 1.8+ and required dependencies
2. **Source Modification**: Edit `DataConsistencyChecker.java`
3. **Configuration Testing**: Verify changes with `config.yml.example`
4. **Build Validation**: Test compilation on target platforms
5. **Functional Testing**: Validate against Oracle and GaussDB instances
6. **Documentation Updates**: Update `README.md` if necessary

### Testing Considerations

The application requires access to both Oracle and GaussDB databases for comprehensive testing:

- **Oracle Requirements**: 19c+ with `DBA_TABLES` access and `dbms_crypto` permissions
- **GaussDB Requirements**: Compatible instance with table access permissions
- **Test Data**: Representative schemas and tables for validation
- **Performance Testing**: Validate thread pool configuration and concurrent execution

Sources: [README.md:24-32](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L24-L32), [README.md:264-294](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L264-L294)