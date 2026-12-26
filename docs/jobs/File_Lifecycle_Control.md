# File_Lifecycle_Control

File lifecycle control across directory stages: iterate files in a landing directory, transfer them by FTP to staging, then archive processed files on the remote host into a password-protected zip over SSH. Directories and the zip password come from the `Directory_Stages` context group.

![Job screenshot](images/File_Lifecycle_Control.png)


## Flow

`File_Iterate` (tFileList over `context.var_Landing_Dir`) → Iterate → `Files_Transfer` (tFTPPut to `context.var_Staging_Dir`); OnSubjobOk → `Archive_Files_with_Password` (tSSH running a zip command with `context.zip_password`).

## Components

| Component | Label | Purpose |
|---|---|---|
| tFileList | File_Iterate | Iterate landing directory files |
| tFTPPut | Files_Transfer | FTP transfer landing → staging |
| tSSH | Archive_Files_with_Password | Remote password-protected zip archive |

## Context

`Directory_Stages`: `var_Landing_Dir`, `var_Staging_Dir`, `var_Archive_Dir`, `var_Error_Dir`, `zip_password` — all placeholder values in this repo.
