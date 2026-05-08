# Yongping Road Community Personnel Management Dataset

## Data Source

This dataset was exported from the backend database of the smart community management platform of Yongping Road Community, Zhengdong New District, Zhengzhou City. The export time is April 28, 2026. The data covers community basic information, resident archives, access control entry/exit records, and visitor registration modules.

## Data Time Range

January 1, 2026 – April 28, 2026 (approximately 4 months)

## Data Tables Description

### Basic Information Tables

| File Name | Table Name | Description | Record Count |
|---|---|---|---|
| `community.csv` | Community Info | Community basic archive | 1 |
| `building.csv` | Building Info | Building-community association | 8 |
| `unit.csv` | Unit Info | Unit-building association | 20 |
| `room.csv` | Housing Info | Housing-unit association | 877 |

### Business Data Tables

| File Name | Table Name | Description | Record Count |
|---|---|---|---|
| `resident.csv` | Resident Info | Community resident archive (with profile tags) | ~2,200 |
| `access_control.csv` | Access Control Devices | Community turnstile gate information | 12 |
| `access_record.csv` | Access Records | Resident entry/exit gate logs | ~450,000 |
| `visitor.csv` | Visitor Registration | Visitor records | ~800 |

### Data Relationships

```
community (1) ──< building (N) ──< unit (N) ──< room (N) ──< resident (N)
community (1) ──< access_control (N) ──< access_record (N) >── resident (N)
community (1) ──< visitor (N)
```

## Field Descriptions

### resident

| Field | Type | Description |
|---|---|---|
| id | INT | Primary key |
| room_id | INT | Associated housing ID |
| name | VARCHAR | Name (hashed for privacy) |
| age | INT | Age |
| gender | ENUM | Gender (Male/Female) |
| type | ENUM | Residency type (Owner/Tenant) |
| phone | VARCHAR | Contact phone number (masked, some null) |
| family_size | INT | Number of family members living together |
| user_profile | VARCHAR | Behavioral profile tags (elderly living alone/empty nester/commuter/student/night returnee/preschool child) |

### access_record

| Field | Type | Description |
|---|---|---|
| id | INT | Primary key |
| resident_id | INT | Associated resident ID |
| access_control_id | INT | Associated access control device ID |
| direction | ENUM | Direction (Enter/Exit) |
| timestamp | DATETIME | Time of passage |
| vehicle_plate | VARCHAR | License plate number (for vehicle passage) |

### visitor

| Field | Type | Description |
|---|---|---|
| id | INT | Primary key |
| name | VARCHAR | Visitor name (hashed) |
| phone | VARCHAR | Contact phone number (masked, some null) |
| purpose | VARCHAR | Purpose of visit |
| visit_room_id | INT | Visited housing ID |
| check_in_time | DATETIME | Entry time |
| check_out_time | DATETIME | Exit time (some missing) |
| status | ENUM | Status (Visiting/Left) |

## Data Quality Notes

This dataset is an actual operational export from the community management system. The following known data quality issues exist:

1. **Missing values**: Some residents have no registered phone number or age; some visitors have no recorded exit time.
2. **Outliers**: A few age fields contain data entry errors (e.g., 0 years old, 101 years old, etc.).
3. **Duplicate records**: A small number of resident records were duplicated during system migration.
4. **Inconsistencies**: Some `family_size` values do not match the actual number of co-residents (due to unsynchronized updates after resident changes).
5. **Foreign key anomalies**: A few access records have invalid access control device IDs (devices removed but records not cleaned).
6. **Timestamp anomalies**: A small number of access records have timestamps outside the data time range (system clock synchronization issues).

## Privacy Statement

- Resident names have been hashed and cannot be reversed to real names.
- Phone numbers have been randomly replaced with virtual numbers.
- Geographic information such as house numbers and building names retains original data to support community spatial analysis.

## License

This dataset is for academic research and teaching demonstration purposes only. Commercial use is prohibited. Please cite the data source when referencing.
