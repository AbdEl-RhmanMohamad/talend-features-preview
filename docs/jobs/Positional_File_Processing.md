# Positional_File_Processing

Parses a fixed-width (positional) text file using a repository positional schema, maps the nine columns through `tMap`, and logs the result.

![Job screenshot](images/Positional_File_Processing.png)


## Flow

`Positional_File_Input` (tFileInputPositional, repository schema `Positional_File_Schema`, column widths 11, 9, 5, 18, 19, 12, 3, 20, remainder) → `tMap` → `tLogRow`.

## Components

| Component | Label | Purpose |
|---|---|---|
| tFileInputPositional | Positional_File_Input | Fixed-width parsing via repository metadata |
| tMap | — | Column mapping |
| tLogRow | — | Log parsed rows |

## Inputs

Synthetic sample matching the schema widths: `data/input/positional_sample.txt` (the original input file is not included).
