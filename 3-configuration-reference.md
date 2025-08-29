# Configuration Reference

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [config.yml](config.yml)
- [config.yml.example](config.yml.example)

</details>



This document provides a comprehensive reference for all configuration options available in the Data Consistency Checker tool. The configuration system uses YAML format to define database connections, check scope, performance settings, and advanced options for comparing data between Oracle and GaussDB databases.

For information about building and running the tool, see [Build and Execution](#5). For details about the internal application architecture, see [Technical Architecture](#4).

## Configuration File Structure Overview

The Data Consistency Checker uses a YAML-based configuration file that defaults to `config.yml` in the project root. The configuration is organized into several main sections that control different aspects of the tool's operation.

### Configuration Schema Diagram

```mermaid
graph TB
    ConfigFile["config.yml"]
    
    subgraph "Main Configuration Sections"
        DatabasesSection["databases"]
        PerformanceSection["performance"] 
        CheckScopeSection["check_scope"]
    end
    
    subgraph "Database Configuration"
        OracleConfig["oracle"]
        GaussConfig["gauss"]
        OracleUrl["url"]
        OracleUser["user"]
        OraclePassword["password"]
        OracleDriver["driver_jar"]
        GaussUrl["url"]
        GaussUser["user"]
        GaussPassword["password"]
        GaussDriver["driver_jar"]
    end
    
    subgraph "Performance Configuration"
        ThreadCount["thread_count"]
    end
    
    subgraph "Check Scope Configuration"
        SchemaMapping["schema_mapping"]
        Schemas["schemas"]
        Tables["tables"]
        CustomSqls["custom_sqls"]
        ExcludeTables["exclude_tables"]
    end
    
    ConfigFile --> DatabasesSection
    ConfigFile --> PerformanceSection
    ConfigFile --> CheckScopeSection
    
    DatabasesSection --> OracleConfig
    DatabasesSection --> GaussConfig
    
    OracleConfig --> OracleUrl
    OracleConfig --> OracleUser
    OracleConfig --> OraclePassword
    OracleConfig --> OracleDriver
    
    GaussConfig --> GaussUrl
    GaussConfig --> GaussUser
    GaussConfig --> GaussPassword
    GaussConfig --> GaussDriver
    
    PerformanceSection --> ThreadCount
    
    CheckScopeSection --> SchemaMapping
    CheckScopeSection --> Schemas
    CheckScopeSection --> Tables
    CheckScopeSection --> CustomSqls
    CheckScopeSection --> ExcludeTables
```

Sources: [config.yml:1-72](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/config.yml#L1-L72), [config.yml.example:1-287](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/config.yml.example#L1-L287)

## Database Connection Configuration

The `databases` section defines connection parameters for both Oracle and GaussDB instances. Each database configuration requires URL, credentials, and JDBC driver specification.

### Database Configuration Structure

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `url` | String | Yes | JDBC connection URL |
| `user` | String | Yes | Database username |
| `password` | String | Yes | Database password |
| `driver_jar` | String | Yes | JDBC driver JAR filename |

### Oracle Database Configuration

```yaml
databases:
  oracle:
    url: "jdbc:oracle:thin:@hostname:port:service"
    user: "username"
    password: "password"
    driver_jar: "ojdbc8-12.2.0.1.jar"
```

**Supported Oracle URL Formats:**
- SID format: `jdbc:oracle:thin:@hostname:port:sid`
- Service name format: `jdbc:oracle:thin:@//hostname:port/service_name`
- Local connection: `jdbc:oracle:thin:@localhost:1521:orcl`

### GaussDB Configuration

```yaml
databases:
  gauss:
    url: "jdbc:postgresql://hostname:port/database"
    user: "username" 
    password: "password"
    driver_jar: "gsjdbc4-1.1.jar"
```

**GaussDB URL Parameters:**
- Base format: `jdbc:postgresql://hostname:port/database`
- With options: `jdbc:postgresql://hostname:port/database?loggerLevel=off`

### Database Connection Flow

```mermaid
graph TD
    ConfigLoad["Configuration Loading"]
    OracleConnParams["Oracle Connection Parameters"]
    GaussConnParams["GaussDB Connection Parameters"]
    DriverLoad["JDBC Driver Loading"]
    ConnTest["Connection Testing"]
    ConnPool["Connection Pool Creation"]
    
    ConfigLoad --> OracleConnParams
    ConfigLoad --> GaussConnParams
    
    OracleConnParams --> DriverLoad
    GaussConnParams --> DriverLoad
    
    DriverLoad --> ConnTest
    ConnTest --> ConnPool
    
    subgraph "Oracle Connection"
        OracleUrl["oracle.url"]
        OracleUser["oracle.user"]
        OraclePassword["oracle.password"]
        OracleJar["oracle.driver_jar"]
    end
    
    subgraph "GaussDB Connection"
        GaussUrl["gauss.url"]
        GaussUser["gauss.user"]
        GaussPassword["gauss.password"]
        GaussJar["gauss.driver_jar"]
    end
    
    OracleConnParams --> OracleUrl
    OracleConnParams --> OracleUser
    OracleConnParams --> OraclePassword
    OracleConnParams --> OracleJar
    
    GaussConnParams --> GaussUrl
    GaussConnParams --> GaussUser
    GaussConnParams --> GaussPassword
    GaussConnParams --> GaussJar
```

Sources: [config.yml:4-16](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/config.yml#L4-L16), [config.yml.example:6-24](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/config.yml.example#L6-L24)

## Performance Configuration

The `performance` section controls the tool's execution characteristics, particularly concurrent processing behavior.

### Performance Parameters

| Parameter | Type | Default | Range | Description |
|-----------|------|---------|-------|-------------|
| `thread_count` | Integer | 4 | 1-20 | Number of concurrent threads for processing |

```yaml
performance:
  thread_count: 4
```

**Thread Count Guidelines:**
- **Small datasets (< 1000 tables)**: 2-4 threads
- **Medium datasets (1000-10000 tables)**: 4-8 threads  
- **Large datasets (> 10000 tables)**: 8-16 threads
- **Resource-constrained environments**: 1-2 threads

Sources: [config.yml:17-19](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/config.yml#L17-L19), [config.yml.example:29-32](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/config.yml.example#L29-L32)

## Check Scope Configuration

The `check_scope` section defines what data to compare between the databases. It supports multiple approaches for specifying tables and queries.

### Check Scope Methods

```mermaid
graph TD
    CheckScope["check_scope"]
    
    subgraph "Configuration Methods"
        Tables["tables"]
        Schemas["schemas"] 
        CustomSqls["custom_sqls"]
        ExcludeTables["exclude_tables"]
    end
    
    subgraph "Table Discovery"
        ExplicitTables["Explicit Table List"]
        AutoDiscovery["Schema Auto-Discovery"]
        CustomQueries["Custom SQL Queries"]
    end
    
    subgraph "Processing Pipeline"
        TableExpansion["Schema Table Expansion"]
        TableFiltering["Table Exclusion Filtering"]
        SqlGeneration["SQL Generation"]
        CheckExecution["Check Execution"]
    end
    
    CheckScope --> Tables
    CheckScope --> Schemas
    CheckScope --> CustomSqls
    CheckScope --> ExcludeTables
    
    Tables --> ExplicitTables
    Schemas --> AutoDiscovery
    CustomSqls --> CustomQueries
    
    ExplicitTables --> TableExpansion
    AutoDiscovery --> TableExpansion
    
    TableExpansion --> TableFiltering
    ExcludeTables --> TableFiltering
    
    TableFiltering --> SqlGeneration
    CustomQueries --> SqlGeneration
    
    SqlGeneration --> CheckExecution
```

### Explicit Table Configuration

The `tables` array specifies individual tables to check, supporting schema-qualified names.

```yaml
check_scope:
  tables:
    - hr.employees
    - hr.departments
    - system.test_table
    - schema.table_name
```

**Table Name Formats:**
- Schema-qualified: `schema.table_name`
- Unqualified: `table_name` (uses current schema)
- Case-sensitive: Oracle identifiers are case-sensitive

### Schema Auto-Discovery

The `schemas` array enables automatic discovery of all tables within specified schemas.

```yaml
check_scope:
  schemas:
    - hr
    - sales
    - finance
```

**Auto-Discovery Process:**
1. Queries Oracle `DBA_TABLES` view for specified schemas
2. Retrieves all table names in each schema
3. Applies schema mapping transformations
4. Filters tables through exclusion rules

### Custom SQL Configuration

The `custom_sqls` array allows specification of arbitrary SQL queries for comparison.

```yaml
check_scope:
  custom_sqls:
    - name: "Recent Orders"
      sql: |
        SELECT * FROM orders 
        WHERE order_date >= DATE '2023-01-01'
          AND status = 'ACTIVE'
    
    - name: "User Statistics"
      sql: |
        SELECT user_id, COUNT(*) as order_count
        FROM orders 
        GROUP BY user_id
        HAVING COUNT(*) > 5
```

**Custom SQL Parameters:**
- `name`: Descriptive identifier for the query
- `sql`: SQL query text (supports multi-line YAML format)

Sources: [config.yml:21-72](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/config.yml#L21-L72), [config.yml.example:49-135](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/config.yml.example#L49-L135)

## Schema Mapping Configuration

Schema mapping enables translation of Oracle schema names to corresponding GaussDB schema names during the comparison process.

### Schema Mapping Structure

```yaml
check_scope:
  schema_mapping:
    oracle_schema: gauss_schema
    system: public
    hr: hr_schema
    finance: fin_db
```

### Schema Mapping Application Flow

```mermaid
graph LR
    OracleSchema["Oracle Schema Names"]
    MappingConfig["schema_mapping Configuration"]
    GaussSchema["GaussDB Schema Names"]
    SqlGeneration["SQL Generation"]
    
    subgraph "Mapping Process"
        LookupMapping["Lookup Mapping"]
        ApplyMapping["Apply Transformation"]
        DefaultMapping["Use Original Name"]
    end
    
    OracleSchema --> LookupMapping
    MappingConfig --> LookupMapping
    
    LookupMapping --> ApplyMapping
    LookupMapping --> DefaultMapping
    
    ApplyMapping --> GaussSchema
    DefaultMapping --> GaussSchema
    
    GaussSchema --> SqlGeneration
```

**Mapping Rules:**
- If mapping exists: Use mapped schema name
- If no mapping: Use original Oracle schema name
- Case-sensitive matching
- Applied to both explicit tables and auto-discovered tables

Sources: [config.yml:24-27](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/config.yml#L24-L27), [config.yml.example:37-44](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/config.yml.example#L37-L44)

## Table Exclusion Configuration

The `exclude_tables` array provides pattern-based filtering to exclude unwanted tables from checks.

### Exclusion Patterns

```yaml
check_scope:
  exclude_tables:
    - system.logmnr*              # Wildcard pattern
    - system.mview$*              # System tables
    - "*.temp_*"                  # Cross-schema pattern
    - hr.temp_employees           # Exact match
```

### Exclusion Pattern Types

| Pattern Type | Example | Description |
|--------------|---------|-------------|
| Exact Match | `system.help` | Matches specific table exactly |
| Wildcard | `system.logmnr*` | Matches tables starting with prefix |
| Cross-Schema | `*.temp_*` | Matches pattern across all schemas |
| Suffix Match | `*_log` | Matches tables ending with suffix |

### Exclusion Processing Flow

```mermaid
graph TD
    TableList["Discovered Table List"]
    ExclusionRules["exclude_tables Rules"]
    
    subgraph "Filtering Process"
        ExactMatch["Exact Match Filter"]
        WildcardMatch["Wildcard Pattern Filter"]
        RegexMatch["Regex Pattern Filter"]
    end
    
    FilteredList["Filtered Table List"]
    
    TableList --> ExactMatch
    ExclusionRules --> ExactMatch
    
    ExactMatch --> WildcardMatch
    ExclusionRules --> WildcardMatch
    
    WildcardMatch --> RegexMatch
    ExclusionRules --> RegexMatch
    
    RegexMatch --> FilteredList
```

Sources: [config.yml:40-45](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/config.yml#L40-L45), [config.yml.example:139-165](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/config.yml.example#L139-L165)

## Configuration Loading and Validation

The application processes configuration through a structured loading and validation pipeline.

### Configuration Processing Flow

```mermaid
graph TB
    ConfigFile["config.yml File"]
    YamlParser["SnakeYAML Parser"]
    ConfigObject["Configuration Object"]
    
    subgraph "Validation Steps"
        DatabaseValidation["Database Connection Validation"]
        PerformanceValidation["Performance Parameter Validation"]
        ScopeValidation["Check Scope Validation"]
        SchemaValidation["Schema Mapping Validation"]
    end
    
    subgraph "Processing Steps"
        SchemaExpansion["Schema Table Expansion"]
        MappingApplication["Schema Mapping Application"]
        ExclusionFiltering["Table Exclusion Filtering"]
        SqlGeneration["SQL Generation"]
    end
    
    ConfigValidated["Validated Configuration"]
    ProcessedConfig["Processed Configuration"]
    
    ConfigFile --> YamlParser
    YamlParser --> ConfigObject
    
    ConfigObject --> DatabaseValidation
    ConfigObject --> PerformanceValidation
    ConfigObject --> ScopeValidation
    ConfigObject --> SchemaValidation
    
    DatabaseValidation --> ConfigValidated
    PerformanceValidation --> ConfigValidated
    ScopeValidation --> ConfigValidated
    SchemaValidation --> ConfigValidated
    
    ConfigValidated --> SchemaExpansion
    SchemaExpansion --> MappingApplication
    MappingApplication --> ExclusionFiltering
    ExclusionFiltering --> SqlGeneration
    
    SqlGeneration --> ProcessedConfig
```

### Configuration Error Handling

The application implements comprehensive error handling for configuration issues:

**Database Configuration Errors:**
- Invalid JDBC URL format
- Missing required parameters
- Driver JAR file not found
- Connection test failures

**Check Scope Errors:**
- Empty check scope (no tables, schemas, or custom SQL)
- Invalid table name formats
- SQL syntax errors in custom queries
- Schema access permission issues

**Performance Configuration Errors:**
- Thread count outside valid range
- Invalid numeric values

Sources: [README.md:87-147](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L87-L147), [config.yml.example:249-287](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/config.yml.example#L249-L287)

## Advanced Configuration Examples

### Complete Production Configuration

```yaml
databases:
  oracle:
    url: "jdbc:oracle:thin:@prod-oracle:1521:prod"
    user: "consistency_user"
    password: "secure_password"
    driver_jar: "ojdbc8-12.2.0.1.jar"
  
  gauss:
    url: "jdbc:postgresql://prod-gauss:5432/prod_db?loggerLevel=off"
    user: "consistency_user"
    password: "secure_password"
    driver_jar: "gsjdbc4-1.1.jar"

performance:
  thread_count: 8

check_scope:
  schema_mapping:
    system: public
    hr: human_resources
    finance: financial_data
  
  schemas:
    - hr
    - finance
  
  tables:
    - system.critical_config
    - audit.transaction_log
  
  custom_sqls:
    - name: "Active Customer Accounts"
      sql: |
        SELECT customer_id, account_status, last_activity
        FROM customers 
        WHERE account_status = 'ACTIVE'
          AND last_activity >= SYSDATE - 90
  
  exclude_tables:
    - system.logmnr*
    - system.mview$*
    - "*.temp_*"
    - "*.backup_*"
    - hr.test_*
```

### Minimal Development Configuration

```yaml
databases:
  oracle:
    url: "jdbc:oracle:thin:@localhost:1521:xe"
    user: "hr"
    password: "hr"
    driver_jar: "ojdbc8-12.2.0.1.jar"
  
  gauss:
    url: "jdbc:postgresql://localhost:5432/testdb"
    user: "postgres"
    password: "postgres"
    driver_jar: "gsjdbc4-1.1.jar"

performance:
  thread_count: 2

check_scope:
  tables:
    - hr.employees
    - hr.departments
  
  custom_sqls: []
  exclude_tables: []
```

Sources: [config.yml.example:170-248](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/config.yml.example#L170-L248), [README.md:149-219](https://github.com/Dark-Athena/data-check-tool/blob/30b30cfd/README.md#L149-L219)