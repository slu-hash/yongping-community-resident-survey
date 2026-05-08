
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