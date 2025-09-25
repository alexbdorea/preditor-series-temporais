# <!-- Powered by BMAD™ Core -->

# Technical Specifications: Expanded Data Source Support

## Executive Summary

This document provides detailed technical specifications for the expanded data source support in the Preditor de Séries Temporais platform. The specifications outline comprehensive input options that preserve existing file format capabilities while adding new database connectivity features.

## Core Architecture Overview

### Design Philosophy
- **Preserve Existing:** All current file format support maintained unchanged
- **Add New Capabilities:** Database connectivity as additional feature set
- **Unified Processing:** Common processing pipeline regardless of data source
- **User Choice:** Flexible data source selection based on user needs

### Data Source Classification
```
┌─────────────────────────────────────────────────────────────┐
│                    DATA SOURCE LAYER                        │
├─────────────────────┬───────────────────────────────────────┤
│  FILE INPUTS        │  DATABASE INPUTS                      │
│  (PRESERVED)        │  (ADDED)                              │
│                     │                                       │
│  • CSV Files        │  • PostgreSQL                        │
│  • TXT Files        │  • SQL Server                        │
│  • Parquet Files    │  • MySQL                             │
│  • Excel Files      │  • Oracle                            │
│                     │                                       │
│  - Drag & Drop     │  - Connection Manager                │
│  - File Browser    │  - Secure Credentials                 │
│  - Format Detection │  - Query Builder                      │
│  - Schema Inference │  - Table/View Selection               │
└─────────────────────┴───────────────────────────────────────┘
```

## File Input Specifications (PRESERVED)

### Supported File Formats

#### CSV Files
- **File Extensions:** `.csv`, `.txt`
- **Encoding Support:** UTF-8, ISO-8859-1, Windows-1252
- **Delimiter Detection:** Auto-detection with manual override
- **Quote Handling:** Double quotes, escape characters
- **Header Handling:** Auto-detection with manual specification
- **Performance:** < 10 seconds for 100MB files
- **Memory Usage:** < 500MB peak for standard operations

#### TXT Files
- **File Extensions:** `.txt`, `.dat`, `.log`
- **Encoding Support:** UTF-8, ISO-8859-1, Windows-1252
- **Delimiter Options:** Comma, tab, semicolon, pipe, custom
- **Fixed Width Support:** Column position specification
- **Comment Handling:** Skip comment lines (configurable)
- **Performance:** < 15 seconds for 100MB files
- **Memory Usage:** < 600MB peak for standard operations

#### Parquet Files
- **File Extensions:** `.parquet`, `.pq`
- **Compression Support:** Snappy, Gzip, LZO
- **Schema Support:** Automatic schema inference
- **Partition Support:** Hive-style partitioning
- **Performance:** < 5 seconds for 1GB files
- **Memory Usage:** < 400MB peak for standard operations

#### Excel Files
- **File Extensions:** `.xls`, `.xlsx`, `.xlsm`
- **Sheet Support:** Multi-sheet selection and processing
- **Cell Types:** Numbers, strings, dates, formulas
- **Range Selection:** Named ranges and cell ranges
- **Performance:** < 60 seconds for 50MB files
- **Memory Usage:** < 1GB peak for standard operations

### File Processing Pipeline

```
File Upload → Format Detection → Schema Inference → Data Validation → Processing
     ↓              ↓                 ↓                  ↓              ↓
Security Scan → Encoding Detection → Type Inference → Quality Checks → DataFrame
```

### File Security Features
- **Virus Scanning:** Integration with ClamAV or similar
- **File Size Limits:** Configurable limits per file type
- **Format Validation:** Strict format compliance checking
- **Malicious Content Detection:** Pattern-based blocking
- **User Authentication:** File access tied to user accounts

## Database Connectivity Specifications (ADDED)

### Supported Database Systems

#### PostgreSQL
- **Versions:** 12.x, 13.x, 14.x, 15.x
- **Authentication:** Username/Password, SSL/TLS
- **Connection Pooling:** SQLAlchemy connection pooling
- **Performance:** < 2 seconds average query time
- **Features:** Time series extensions, JSON support

#### SQL Server
- **Versions:** 2016, 2017, 2019, 2022
- **Authentication:** Windows Auth, SQL Server Auth
- **Connection Pooling:** SQLAlchemy connection pooling
- **Performance:** < 3 seconds average query time
- **Features:** T-SQL support, stored procedures

#### MySQL
- **Versions:** 5.7, 8.0
- **Authentication:** Username/Password, SSL/TLS
- **Connection Pooling:** SQLAlchemy connection pooling
- **Performance:** < 2 seconds average query time
- **Features:** JSON support, window functions

#### Oracle
- **Versions:** 12c, 18c, 19c, 21c
- **Authentication:** Username/Password, SSL/TLS
- **Connection Pooling:** SQLAlchemy connection pooling
- **Performance:** < 4 seconds average query time
- **Features:** PL/SQL support, advanced analytics

### Database Connection Architecture

```
Connection Manager → Authentication → Connection Pool → Query Execution → Result Processing
        ↓                  ↓                 ↓                  ↓                  ↓
Secure Storage → Credential Validation → Pool Management → SQL Execution → DataFrame
```

### Database Security Features
- **Credential Management:** Encrypted storage in environment variables
- **Connection Security:** SSL/TLS encryption for all connections
- **Authentication:** Multi-factor authentication support
- **Authorization:** Role-based access control
- **Audit Logging:** Comprehensive connection and query logging

## Unified Data Processing Pipeline

### Source-Agnostic Processing
```
Data Source → Schema Detection → Validation → Normalization → Feature Engineering → ML Processing
     ↓              ↓              ↓             ↓                ↓                  ↓
File/DB → Schema Inference → Quality Checks → Standardization → Time Series Features → Models
```

### Data Type Mapping
| Source Type | Internal Type | Processing Type |
|-------------|---------------|----------------|
| File String | String | Categorical/Numerical |
| File Number | Float64 | Numerical |
| File Date | DateTime | Temporal |
| DB VARCHAR | String | Categorical/Numerical |
| DB INTEGER | Int64 | Numerical |
| DB TIMESTAMP | DateTime | Temporal |

### Schema Detection & Inference
- **Automatic Detection:** Schema inference from source data
- **Type Conversion:** Intelligent type mapping between sources
- **Schema Validation:** Consistency checking across sources
- **Metadata Extraction:** Column names, data types, constraints

## Multi-Source Integration Capabilities

### Data Source Combinations
- **File + File:** Multiple files combined in single analysis
- **Database + Database:** Multiple database tables combined
- **File + Database:** Hybrid analysis across source types
- **Multi-Source:** Complex combinations of multiple sources

### Integration Methods
```
Source A → Processing → Intermediate Results → ML Analysis → Output
Source B → Processing →     Merging       →    Models   → Results
Source C → Processing →                    →    Training → Visualization
```

### Performance Requirements
- **File Processing:** < 60 seconds for 1GB files
- **Database Queries:** < 5 seconds for complex queries
- **Multi-Source Integration:** < 120 seconds for hybrid datasets
- **Real-time Switching:** < 10 seconds between source types

## User Interface Specifications

### Unified Data Source Interface
```
┌─────────────────────────────────────────────────────────────┐
│                DATA SOURCE SELECTION                        │
├─────────────────────────────────────────────────────────────┤
│  [📁] Upload File(s)       [🔗] Connect to Database        │
│                                                             │
│  File Type: [CSV▼]        Database Type: [PostgreSQL▼]      │
│  Browse...                Connection Name: [____________]  │
│  Selected: data.csv       Host: [localhost________]        │
│                           Port: [5432]                     │
│                           Database: [postgres___]          │
│                           Username: [___________]          │
│                           Password: [••••••••••••]         │
│                                                             │
│  [Test Connection]        [Upload File]                    │
│                                                             │
│  [Advanced Options ▼]     [Saved Connections ▼]           │
└─────────────────────────────────────────────────────────────┘
```

### Multi-Source Management Interface
```
┌─────────────────────────────────────────────────────────────┐
│                MULTI-SOURCE MANAGER                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Active Data Sources:                                      │
│  ├─ 📁 sales_data.csv (Primary)                            │
│  ├─ 🔗 products_db (PostgreSQL)                            │
│  ├─ 📁 customer_info.xlsx                                  │
│  └─ 🔗 analytics_db (SQL Server)                           │
│                                                             │
│  [Add Source] [Remove] [Combine Sources] [Preview]         │
│                                                             │
│  Data Preview:                                             │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │ Product_ID │ Sales │ Date      │ Region    │ Revenue   │ │
│  ├────────────┼───────┼───────────┼───────────┼───────────┤ │
│  │ P001       │ 150   │ 2024-01-01 │ North     │ $1,500    │ │
│  │ P002       │ 200   │ 2024-01-01 │ South     │ $2,000    │ │
│  │ P003       │ 175   │ 2024-01-01 │ East      │ $1,750    │ │
│  └────────────┴───────┴───────────┴───────────┴───────────┘ │
│                                                             │
│  [Analyze] [Export] [Schedule]                             │
└─────────────────────────────────────────────────────────────┘
```

## Performance Specifications

### File Processing Performance
- **CSV Files:** < 10 seconds for 100MB files
- **TXT Files:** < 15 seconds for 100MB files  
- **Parquet Files:** < 5 seconds for 1GB files
- **Excel Files:** < 60 seconds for 50MB files

### Database Connectivity Performance
- **Connection Time:** < 3 seconds for initial connection
- **Query Performance:** < 2 seconds for standard queries
- **Data Retrieval:** < 30 seconds for 1M rows
- **Connection Pool:** < 100ms for pooled connections

### Multi-Source Integration Performance
- **Source Detection:** < 5 seconds for schema inference
- **Data Validation:** < 15 seconds for quality checks
- **Integration Processing:** < 60 seconds for hybrid datasets
- **Real-time Switching:** < 10 seconds between sources

## Security Specifications

### File Security
- **Upload Security:** Virus scanning, malware detection
- **File Validation:** Format compliance, size limits
- **Access Control:** User-based file access permissions
- **Audit Logging:** Complete file access and processing logs

### Database Security
- **Connection Security:** SSL/TLS encryption, certificate validation
- **Authentication:** Multi-factor authentication, credential rotation
- **Authorization:** Role-based access control, privilege management
- **Audit Logging:** Connection logs, query audit trails

### Unified Security
- **Data Protection:** Encryption at rest and in transit
- **Compliance:** GDPR, LGPD, HIPAA support
- **Monitoring:** Real-time security monitoring and alerts
- **Incident Response:** Automated threat detection and response

## Scalability Specifications

### Data Volume Scalability
- **File Processing:** Support up to 10GB files
- **Database Queries:** Support up to 10M rows per query
- **Multi-Source:** Support up to 50 combined data sources
- **Concurrent Users:** Support up to 100 simultaneous users

### Performance Scalability
- **Linear Scaling:** Performance scales linearly with data size
- **Resource Management:** Efficient memory and CPU utilization
- **Load Balancing:** Automatic load distribution across sources
- **Caching Strategy:** Intelligent caching for frequently accessed data

## Technical Implementation Details

### Technology Stack
- **File Processing:** Pandas, Polars, OpenPyXL, PyArrow
- **Database Connectivity:** SQLAlchemy, psycopg2, pymssql, mysql-connector-python, cx_Oracle
- **Security:** SSL/TLS, cryptography libraries, environment variables
- **Performance:** Connection pooling, caching, parallel processing

### Integration Points
- **ML Pipeline:** Source-agnostic data processing
- **User Interface:** Unified data source management
- **Security System:** Integrated authentication and authorization
- **Monitoring:** Comprehensive performance and security monitoring

### Error Handling
- **File Errors:** Graceful handling of corrupt or invalid files
- **Database Errors:** Automatic reconnection and failover
- **Integration Errors:** Comprehensive error reporting and recovery
- **User Experience:** Clear error messages and guidance

## Testing Requirements

### Unit Testing
- **File Processing:** Test all supported file formats and edge cases
- **Database Connectivity:** Test all database types and connection scenarios
- **Security Testing:** Test authentication, authorization, and encryption
- **Performance Testing:** Test performance under various load conditions

### Integration Testing
- **Multi-Source Integration:** Test combinations of file and database sources
- **End-to-End Workflows:** Test complete user scenarios
- **Security Integration:** Test integrated security features
- **Performance Integration:** Test performance across integrated systems

### User Acceptance Testing
- **File Workflows:** Test existing file-based workflows remain unchanged
- **Database Workflows:** Test new database connectivity features
- **Multi-Source Workflows:** Test combined data source scenarios
- **Performance Validation:** Test performance meets user expectations

## Deployment Specifications

### Environment Requirements
- **Development:** Local development environment with all database types
- **Testing:** Comprehensive testing environment with mock and real databases
- **Staging:** Pre-production environment for final validation
- **Production:** High-availability production environment

### Configuration Management
- **Database Configuration:** Centralized configuration for all database types
- **File Processing Configuration:** Configurable file processing parameters
- **Security Configuration:** Centralized security and access control
- **Performance Configuration:** Tunable performance parameters

### Monitoring and Maintenance
- **Performance Monitoring:** Real-time performance metrics and alerts
- **Security Monitoring:** Continuous security monitoring and threat detection
- **Error Monitoring:** Comprehensive error tracking and reporting
- **User Activity:** User behavior and feature usage monitoring

## Conclusion

These technical specifications provide a comprehensive framework for implementing expanded data source support while preserving existing file format capabilities. The specifications ensure:

1. **Preserved Functionality:** All existing file format support maintained
2. **Added Capabilities:** New database connectivity features
3. **Unified Processing:** Consistent processing across all data sources
4. **User Choice:** Flexible data source selection
5. **Scalable Architecture:** Support for future growth and expansion

The implementation follows best practices for security, performance, and user experience, ensuring a robust and reliable platform for time series analysis.