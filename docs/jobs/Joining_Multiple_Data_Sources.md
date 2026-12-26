# Joining_Multiple_Data_Sources

Joins a main customer dataset with a reference lookup dataset in `tMap`, captures lookup rejects, validates the result with a schema compliance check, and logs valid and rejected rows separately.

![Job screenshot](images/Joining_Multiple_Data_Sources.png)


## Flow

`Customer_Main` (tFileInputDelimited) + `Region_Lookup` (tFileInputDelimited) → `Join_and_Transform` (tMap, inner join on customer_id, unique match, load once) → `Verify_Customer_Schema` (tSchemaComplianceCheck) → valid rows to `out_Log_Valid_Customers` (tLogRow), schema rejects to a reject log (tLogRow), lookup rejects to `Lookup_Reject` (tLogRow). `warn_Subjob_Failure` (tWarn) fires OnSubjobError.

## Components

| Component | Label | Purpose |
|---|---|---|
| tFileInputDelimited | Customer_Main | Reads the primary customer dataset (repository schema `Customer_Updates_File`) |
| tFileInputDelimited | Region_Lookup | Reads the reference lookup dataset (repository schema `Customers_File`) |
| tMap | Join_and_Transform | Lookup join; splits matched records from rejected lookup rows |
| tSchemaComplianceCheck | Verify_Customer_Schema | Type/date/length/nullability validation |
| tLogRow ×3 | out_Log_Valid_Customers, reject log, Lookup_Reject | Log valid, schema-rejected, and lookup-rejected rows |
| tWarn | warn_Subjob_Failure | Warning on subjob error |

## Inputs

Synthetic samples: `data/input/customers_updated.csv`, `data/input/customers_dim.csv`.
