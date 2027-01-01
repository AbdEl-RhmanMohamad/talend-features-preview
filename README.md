# Talend Features Preview

A showcase of **Talend Studio 8.0.1** job features, built to demonstrate how the workflows were designed: joining multiple data sources with lookup rejects, schema compliance checking, positional (fixed-width) file parsing, and file lifecycle control with FTP transfer and SSH archiving.

> **Privacy and security note:** Sensitive data, credentials, server names, host addresses, and local file paths have been altered or replaced with placeholders for privacy and security. Sample input files are synthetic dummy data. Set your own values in the `Directory_Stages` context group and component settings before running.

## Stack

- Talend Studio 8.0.1 (Standard jobs)
- Delimited CSV files and positional (fixed-width) text files
- FTP file transfer (`tFTPPut`) and SSH remote commands (`tSSH`)
- Context variables for landing / staging / archive / error directories

## Features demonstrated

- **Multi-source join with lookup rejects** — main customer dataset joined to a reference lookup in `tMap` (inner join, unique match, load once), with unmatched rows captured on the reject flow.
- **Schema compliance / data quality** — `tSchemaComplianceCheck` validates types, date patterns, lengths, and nullability; valid and rejected rows are logged separately with error code/message.
- **Positional file parsing** — `tFileInputPositional` reads a fixed-width file using a repository positional schema (9 columns), then maps it through `tMap`.
- **File lifecycle control** — `tFileList` iterates a landing directory, `tFTPPut` transfers files to a staging directory, and `tSSH` archives processed files into a password-protected zip, with directories and the zip password driven by context variables.
- **Error handling** — `tWarn` on subjob failure, reject flows, and labelled components with comments.

## Jobs

| Job | Purpose | Documentation |
|---|---|---|
| `Joining_Multiple_Data_Sources` | Join customer data with a region lookup, schema-check, log valid/reject | [docs/jobs/Joining_Multiple_Data_Sources.md](docs/jobs/Joining_Multiple_Data_Sources.md) |
| `Positional_File_Processing` | Parse a fixed-width positional file via repository schema | [docs/jobs/Positional_File_Processing.md](docs/jobs/Positional_File_Processing.md) |
| `File_Lifecycle_Control` | Iterate landing files, FTP to staging, SSH password-zip archive | [docs/jobs/File_Lifecycle_Control.md](docs/jobs/File_Lifecycle_Control.md) |

## Repository layout

- `talend-project/TalendFeaturesPreview/` — the Talend project (jobs under `process/Feature_Demos/`, context, metadata)
- `data/input/` — synthetic sample inputs matching the job schemas
- `docs/jobs/` — per-job documentation with job screenshots

## Importing into Talend Studio

The import archive root must be named `PROJ1` to match the project label inside `talend.project`, so use the prepared import zip rather than importing this folder directly:

1. In Studio, create/open a local project, then **File > Import Items**.
2. Choose **Select archive file** and pick `TalendFeaturesPreview-import.zip`.
3. Select the three jobs, the `Directory_Stages` context, and the metadata items, then Finish.
4. Replace placeholder hosts, users, passwords, and directory context values with your own before running.

## Design decisions

- Repository metadata schemas (`Customers_File`, `Customer_Updates_File`, `Positional_File_Schema`) so file layouts are defined once and reused.
- Lookup rejects are captured explicitly instead of silently dropping unmatched rows.
- Schema compliance runs after the join so only conforming records continue, with rejects carrying error details.
- Directory stages (landing → staging → archive, plus error) are context variables, not hardcoded paths.
- Components are labelled and commented to explain intent.

## Limitations

- This is a features showcase, not a production pipeline: outputs are logged with `tLogRow` rather than loaded to a database.
- FTP/SSH endpoints and credentials are placeholders; the archive step assumes a remote host with `zip` available.
- Job screenshots are the Preview Pictures from generated Studio documentation.

## License

Copyright (c) 2026 Abdelrhman Ashraf Mohamad. All rights reserved. This is a portfolio showcase for review and evaluation only — no permission to use, copy, modify, or distribute without prior written permission. See [LICENSE](LICENSE).

---

**Abdelrhman Mohamad** — Data Engineer | Qlik Talend Core Certified

[GitHub Profile](https://github.com/AbdEl-RhmanMohamad) · [LinkedIn](https://www.linkedin.com/in/abdelrhmanmohamad) · [Tableau Public](https://public.tableau.com/app/profile/abdelrhman.mohamad)
