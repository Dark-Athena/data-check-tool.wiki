# Build and Execution

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [build.bat](build.bat)
- [build.sh](build.sh)
- [run.bat](run.bat)
- [run.sh](run.sh)

</details>



This document provides comprehensive guidance for building and running the Data Consistency Checker application across different platforms. It covers the compilation process, runtime execution, dependency management, and platform-specific considerations.

For detailed information about individual build steps, see [Building the Application](#5.1). For execution specifics and troubleshooting, see [Running Consistency Checks](#5.2).

## Prerequisites

The Data Consistency Checker requires the following environment setup:

| Requirement | Version | Purpose |
|-------------|---------|---------|
| Java JDK | 1.8+ | Compilation and runtime environment |
| SnakeYAML | 2.3 | YAML configuration parsing |
| Oracle JDBC Driver | 12.2.0.1 | Oracle database connectivity |
| GaussDB JDBC Driver | 1.1 | GaussDB database connectivity |

### File Structure Requirements

```
project-root/
├── DataConsistencyChecker.java    # Source file
├── config.yml                     # Runtime configuration
├── lib/                          # Dependencies directory
│   ├── snakeyaml-2.3.jar        # Required for all builds
│   ├── ojdbc8-12.2.0.1.jar      # Oracle JDBC driver
│   └── gsjdbc4-1.1.jar          # GaussDB JDBC driver
├── build.sh / build.bat         # Build scripts
├── run.sh / run.bat             # Execution scripts
└── reports/                     # Generated output directory
```

Sources: [build.sh:16-34](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/build.sh#L16-L34), [build.bat:19-40](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/build.bat#L19-L40), [run.sh:20-36](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/run.sh#L20-L36), [run.bat:26-48](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/run.bat#L26-L48)

## Build Process Overview

### Build Workflow

```mermaid
flowchart TD
    START["User Initiates Build"] --> PLATFORM_CHECK{"Platform Detection"}
    
    PLATFORM_CHECK -->|"Linux"| BUILD_SH["build.sh"]
    PLATFORM_CHECK -->|"Windows"| BUILD_BAT["build.bat"]
    
    BUILD_SH --> JAVA_CHECK_L["Java Environment Check<br/>java -version"]
    BUILD_BAT --> JAVA_CHECK_W["Java Environment Check<br/>java -version"]
    
    JAVA_CHECK_L --> SOURCE_CHECK_L["Source File Validation<br/>DataConsistencyChecker.java"]
    JAVA_CHECK_W --> SOURCE_CHECK_W["Source File Validation<br/>DataConsistencyChecker.java"]
    
    SOURCE_CHECK_L --> LIB_CHECK_L["Library Directory Check<br/>lib/ directory"]
    SOURCE_CHECK_W --> LIB_CHECK_W["Library Directory Check<br/>lib/ directory"]
    
    LIB_CHECK_L --> SNAKE_CHECK_L["SnakeYAML Dependency<br/>lib/snakeyaml-2.3.jar"]
    LIB_CHECK_W --> SNAKE_CHECK_W["SnakeYAML Dependency<br/>lib/snakeyaml-2.3.jar"]
    
    SNAKE_CHECK_L --> CLASSPATH_L["Build Classpath<br/>Include all lib/*.jar"]
    SNAKE_CHECK_W --> CLASSPATH_W["Build Classpath<br/>Include all lib/*.jar"]
    
    CLASSPATH_L --> COMPILE_L["javac Compilation<br/>-cp CLASSPATH -encoding UTF-8"]
    CLASSPATH_W --> COMPILE_W["javac Compilation<br/>-cp CLASSPATH -encoding UTF-8"]
    
    COMPILE_L --> RESULT["DataConsistencyChecker.class"]
    COMPILE_W --> RESULT
    
    RESULT --> CONFIG_WARN["Configuration Warning<br/>Check config.yml exists"]
    CONFIG_WARN --> SUCCESS["Build Complete"]
```

Sources: [build.sh:7-67](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/build.sh#L7-L67), [build.bat:8-72](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/build.bat#L8-L72)

### Platform-Specific Build Commands

**Linux:**
```bash
./build.sh
```

**Windows:**
```cmd
build.bat
```

Both scripts perform identical validation and compilation steps but use platform-appropriate syntax for environment checks and classpath construction.

Sources: [build.sh:36-48](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/build.sh#L36-L48), [build.bat:42-51](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/build.bat#L42-L51)

## Execution Process Overview

### Runtime Workflow

```mermaid
flowchart TD
    START["User Initiates Execution"] --> CONFIG_PARAM["Configuration Parameter<br/>Default: config.yml"]
    
    CONFIG_PARAM --> PLATFORM_RUN{"Platform Detection"}
    
    PLATFORM_RUN -->|"Linux"| RUN_SH["run.sh [config_file]"]
    PLATFORM_RUN -->|"Windows"| RUN_BAT["run.bat [config_file]"]
    
    RUN_SH --> JAVA_RUNTIME_L["Java Runtime Check<br/>java -version"]
    RUN_BAT --> JAVA_RUNTIME_W["Java Runtime Check<br/>java -version"]
    
    JAVA_RUNTIME_L --> CLASS_CHECK_L["Compiled Class Check<br/>DataConsistencyChecker.class"]
    JAVA_RUNTIME_W --> CLASS_CHECK_W["Compiled Class Check<br/>DataConsistencyChecker.class"]
    
    CLASS_CHECK_L --> CONFIG_CHECK_L["Configuration File Check<br/>config.yml or specified file"]
    CLASS_CHECK_W --> CONFIG_CHECK_W["Configuration File Check<br/>config.yml or specified file"]
    
    CONFIG_CHECK_L --> RUNTIME_CP_L["Runtime Classpath<br/>Include . and lib/*.jar"]
    CONFIG_CHECK_W --> RUNTIME_CP_W["Runtime Classpath<br/>Include . and lib/*.jar"]
    
    RUNTIME_CP_L --> REPORTS_DIR_L["Reports Directory<br/>mkdir -p reports"]
    RUNTIME_CP_W --> REPORTS_DIR_W["Reports Directory<br/>mkdir reports"]
    
    REPORTS_DIR_L --> EXECUTE["Java Execution<br/>java -cp CLASSPATH DataConsistencyChecker CONFIG"]
    REPORTS_DIR_W --> EXECUTE
    
    EXECUTE --> OUTPUT_CHECK["Report Generation<br/>detail_report_*.txt<br/>summary_report_*.txt"]
    OUTPUT_CHECK --> COMPLETE["Execution Complete"]
```

Sources: [run.sh:7-84](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/run.sh#L7-L84), [run.bat:8-92](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/run.bat#L8-L92)

### Runtime Dependencies and Environment

```mermaid
graph TB
    subgraph "Runtime Environment"
        JAVA_RUNTIME["Java Runtime Environment<br/>JRE 1.8+"]
        CLASS_FILE["DataConsistencyChecker.class<br/>Compiled Application"]
        CONFIG_FILE["config.yml<br/>Database Configuration"]
    end
    
    subgraph "Library Dependencies"
        SNAKEYAML["lib/snakeyaml-2.3.jar<br/>Configuration Parser"]
        ORACLE_DRIVER["lib/ojdbc8-12.2.0.1.jar<br/>Oracle JDBC Driver"]
        GAUSS_DRIVER["lib/gsjdbc4-1.1.jar<br/>GaussDB JDBC Driver"]
    end
    
    subgraph "Output Generation"
        REPORTS_DIR["reports/<br/>Output Directory"]
        DETAIL_REPORT["detail_report_yyyyMMdd_HHmmss.txt<br/>Detailed Comparison Results"]
        SUMMARY_REPORT["summary_report_yyyyMMdd_HHmmss.txt<br/>Summary Statistics"]
    end
    
    JAVA_RUNTIME --> CLASS_FILE
    CONFIG_FILE --> CLASS_FILE
    SNAKEYAML --> CLASS_FILE
    ORACLE_DRIVER --> CLASS_FILE
    GAUSS_DRIVER --> CLASS_FILE
    
    CLASS_FILE --> REPORTS_DIR
    CLASS_FILE --> DETAIL_REPORT
    CLASS_FILE --> SUMMARY_REPORT
```

Sources: [run.sh:38-77](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/run.sh#L38-L77), [run.bat:40-89](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/run.bat#L40-L89)

## Platform Support

### Cross-Platform Compatibility

The application supports both Linux and Windows environments through dedicated scripts:

| Platform | Build Script | Run Script | Classpath Separator | Path Separator |
|----------|--------------|------------|-------------------|----------------|
| Linux | `build.sh` | `run.sh` | `:` | `/` |
| Windows | `build.bat` | `run.bat` | `;` | `\` |

### Script Features Comparison

| Feature | Linux Implementation | Windows Implementation |
|---------|---------------------|----------------------|
| Java Check | `command -v java` | `java -version > nul 2>&1` |
| File Existence | `[ -f "file" ]` | `if exist "file"` |
| Directory Check | `[ -d "dir" ]` | `if exist "dir"` |
| Classpath Building | `for jar in lib/*.jar` | `for %%f in (lib\*.jar)` |
| Variable Expansion | Direct | `setlocal enabledelayedexpansion` |

Sources: [build.sh:8-11](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/build.sh#L8-L11), [build.bat:9-14](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/build.bat#L9-L14), [run.sh:12-15](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/run.sh#L12-L15), [run.bat:16-21](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/run.bat#L16-L21)

## Configuration and Execution Options

### Command Line Usage

Both execution scripts accept an optional configuration file parameter:

**Default Configuration:**
```bash
# Linux
./run.sh

# Windows  
run.bat
```

**Custom Configuration:**
```bash
# Linux
./run.sh custom-config.yml

# Windows
run.bat custom-config.yml
```

The scripts automatically handle:
- Configuration file validation
- Classpath construction
- Reports directory creation
- Output file listing

Sources: [run.sh:7-9](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/run.sh#L7-L9), [run.bat:8-13](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/run.bat#L8-L13)

### Error Handling and Validation

The build and execution scripts include comprehensive error checking:

| Validation Step | Error Condition | Exit Behavior |
|----------------|-----------------|---------------|
| Java Environment | `java` command not found | Exit with code 1 |
| Source File | `DataConsistencyChecker.java` missing | Exit with code 1 |
| Library Directory | `lib/` directory missing | Exit with code 1 |
| SnakeYAML Dependency | `snakeyaml-2.3.jar` missing | Exit with code 1 |
| Compilation | `javac` compilation failure | Exit with code 1 |
| Class File | `DataConsistencyChecker.class` missing | Exit with code 1 |
| Configuration | Config file missing | Exit with code 1 |
| Execution | Java runtime failure | Exit with code 1 |

Sources: [build.sh:8-34](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/build.sh#L8-L34), [build.bat:9-40](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/build.bat#L9-L40), [run.sh:12-36](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/run.sh#L12-L36), [run.bat:16-48](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/run.bat#L16-L48)