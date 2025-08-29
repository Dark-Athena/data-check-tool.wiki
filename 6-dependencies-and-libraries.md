# Dependencies and Libraries

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [lib/gsjdbc4-1.1.jar](lib/gsjdbc4-1.1.jar)
- [lib/ojdbc8-12.2.0.1.jar](lib/ojdbc8-12.2.0.1.jar)
- [lib/snakeyaml-2.3.jar](lib/snakeyaml-2.3.jar)

</details>



This document covers the external libraries and dependencies required by the Data Consistency Checker tool. It details the specific JAR files, their versions, purposes, and how they integrate with the main application for database connectivity and configuration management.

For information about building and compiling with these dependencies, see [Building the Application](#5.1). For details about runtime configuration that uses these libraries, see [Configuration Reference](#3).

## Dependency Overview

The Data Consistency Checker relies on three core external libraries located in the `lib/` directory. These dependencies provide essential functionality for database connectivity and configuration parsing.

```mermaid
graph TB
    subgraph "Application Layer"
        DCC["DataConsistencyChecker.class"]
    end
    
    subgraph "Dependencies (lib/)"
        ORACLE["ojdbc8-12.2.0.1.jar"]
        GAUSS["gsjdbc4-1.1.jar"] 
        YAML["snakeyaml-2.3.jar"]
    end
    
    subgraph "Target Systems"
        ORACLE_DB[("Oracle Database")]
        GAUSS_DB[("GaussDB")]
        CONFIG["config.yml"]
    end
    
    DCC --> ORACLE
    DCC --> GAUSS
    DCC --> YAML
    
    ORACLE --> ORACLE_DB
    GAUSS --> GAUSS_DB
    YAML --> CONFIG
```

**Dependency Structure and Integration**

Sources: [lib/ojdbc8-12.2.0.1.jar:1-1](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/lib/ojdbc8-12.2.0.1.jar#L1-L1), [lib/gsjdbc4-1.1.jar:1-1](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/lib/gsjdbc4-1.1.jar#L1-L1), [lib/snakeyaml-2.3.jar:1-1](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/lib/snakeyaml-2.3.jar#L1-L1)

## Database Connectivity Libraries

### Oracle JDBC Driver (ojdbc8-12.2.0.1.jar)

| Property | Value |
|----------|-------|
| **File** | `lib/ojdbc8-12.2.0.1.jar` |
| **Version** | 12.2.0.1 |
| **Purpose** | Oracle Database connectivity |
| **Driver Class** | `oracle.jdbc.driver.OracleDriver` |

The Oracle JDBC driver enables the application to connect to Oracle databases as the source system for data consistency checks. This driver supports Oracle Database 12c and later versions.

### GaussDB JDBC Driver (gsjdbc4-1.1.jar)

| Property | Value |
|----------|-------|
| **File** | `lib/gsjdbc4-1.1.jar` |
| **Version** | 1.1 |
| **Purpose** | GaussDB connectivity |
| **Driver Class** | `org.postgresql.Driver` |

The GaussDB JDBC driver provides connectivity to GaussDB instances as the target system. Based on the PostgreSQL protocol, this driver allows the application to execute queries and retrieve data from GaussDB databases for comparison operations.

**Key Driver Registration:**
From [lib/gsjdbc4-1.1.jar:22-23](), the driver registers itself as:
```
org.postgresql.Driver
```

Sources: [lib/ojdbc8-12.2.0.1.jar:1-1](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/lib/ojdbc8-12.2.0.1.jar#L1-L1), [lib/gsjdbc4-1.1.jar:1-1](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/lib/gsjdbc4-1.1.jar#L1-L1)

## Configuration Parsing Library

### SnakeYAML (snakeyaml-2.3.jar)

| Property | Value |
|----------|-------|
| **File** | `lib/snakeyaml-2.3.jar` |
| **Version** | 2.3 |
| **Purpose** | YAML configuration parsing |
| **Main Classes** | `org.yaml.snakeyaml.*` |

SnakeYAML handles parsing of the `config.yml` file that contains database connection parameters, schema mappings, and operational settings. This library converts YAML configuration into Java objects that the main application can process.

```mermaid
graph LR
    subgraph "Configuration Flow"
        CONFIG_FILE["config.yml"]
        SNAKEYAML["snakeyaml-2.3.jar"]
        APP_CONFIG["Application Configuration Objects"]
    end
    
    CONFIG_FILE --> SNAKEYAML
    SNAKEYAML --> APP_CONFIG
    
    subgraph "Parsed Configuration"
        DB_URLS["Database URLs"]
        CREDENTIALS["Connection Credentials"]
        SCHEMA_MAP["Schema Mappings"]
        PERF_SETTINGS["Performance Settings"]
    end
    
    APP_CONFIG --> DB_URLS
    APP_CONFIG --> CREDENTIALS
    APP_CONFIG --> SCHEMA_MAP
    APP_CONFIG --> PERF_SETTINGS
```

**Configuration Processing Flow**

Sources: [lib/snakeyaml-2.3.jar:1-1](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/lib/snakeyaml-2.3.jar#L1-L1)

## Classpath and Runtime Dependencies

### Build-Time Classpath

The build scripts reference all dependencies in the compilation classpath. The libraries must be present in the `lib/` directory during compilation to resolve imports and method calls.

### Runtime Classpath

All three JAR files must be available in the classpath when executing the application:

```mermaid
graph TB
    subgraph "Runtime Environment"
        JAVA_CMD["java command"]
        CLASSPATH["-cp classpath"]
    end
    
    subgraph "Required JARs"
        MAIN_CLASS["DataConsistencyChecker.class"]
        LIB_ORACLE["lib/ojdbc8-12.2.0.1.jar"]
        LIB_GAUSS["lib/gsjdbc4-1.1.jar"]
        LIB_YAML["lib/snakeyaml-2.3.jar"]
    end
    
    JAVA_CMD --> CLASSPATH
    CLASSPATH --> MAIN_CLASS
    CLASSPATH --> LIB_ORACLE
    CLASSPATH --> LIB_GAUSS
    CLASSPATH --> LIB_YAML
```

**Runtime Classpath Configuration**

## Version Compatibility

### Java Version Requirements

| Library | Minimum Java Version |
|---------|---------------------|
| `ojdbc8-12.2.0.1.jar` | Java 8+ |
| `gsjdbc4-1.1.jar` | Java 8+ |
| `snakeyaml-2.3.jar` | Java 8+ |

### Database Compatibility

| Driver | Supported Database Versions |
|--------|----------------------------|
| Oracle JDBC 12.2.0.1 | Oracle 12c, 18c, 19c, 21c |
| GaussDB JDBC 1.1 | GaussDB 100+ |

All dependencies are compatible with Java 8 and later versions, aligning with the application's minimum Java requirement.

## Dependency Verification

The libraries can be verified using standard JAR inspection tools:

```bash
# Verify JAR contents
jar -tf lib/ojdbc8-12.2.0.1.jar | head
jar -tf lib/gsjdbc4-1.1.jar | head  
jar -tf lib/snakeyaml-2.3.jar | head
```

Each JAR contains the necessary driver classes and supporting libraries required for their respective functions.

Sources: [lib/ojdbc8-12.2.0.1.jar:1-1](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/lib/ojdbc8-12.2.0.1.jar#L1-L1), [lib/gsjdbc4-1.1.jar:1-1](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/lib/gsjdbc4-1.1.jar#L1-L1), [lib/snakeyaml-2.3.jar:1-1](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/lib/snakeyaml-2.3.jar#L1-L1)