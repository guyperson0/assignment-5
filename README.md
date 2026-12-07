# LogLens - find all your log problems fast

LogLens is a local command-line program that counts records in a CSV log file. It can additionally filter by log level (`INFO`, `WARN`, `ERROR`). It does **not** repair, rewrite, or otherwise modify the input CSV, nor does it diagnose system failures. It is intended to be used by undergraduate computing students and technical interns are familiar with basic CSV files and terminals.

## Requirements

Loglens requires **Python 3.10 or newer.** It only uses the Python standard library. No `pip install` or third-party dependencies are needed.

## Installation

Simply download the project from GitHub: select **Code → Download ZIP**, then extract the ZIP file.

## Using the program

Run the following command from the repository root:

```bash
python loglens.py --file <path-to-csv> [--level <INFO|WARN|ERROR>]
```

| Option | Required? | Description |
| --- | --- | --- |
| `--file` | Yes | Path to input CSV log file. |
| `--level` | No | Filters for this log level: `INFO`, `WARN`, or `ERROR`. If omitted, all records are counted. |
| `--help` | No | Shows command-line options. |

## Input format

The input must be a CSV file whose header row contains these column names, spelled exactly as shown:

| Column | Contents |
| --- | --- |
| `timestamp` | When the event happened |
| `level` | `INFO`, `WARN`, or `ERROR` (uppercase) |
| `message` | A description of the event |

A working example is included at [`data/sample_logs.csv`](data/sample_logs.csv).

## Questions

If something does not work, check the troubleshooting section of the [installation guide](docs/INSTALL.md) first. If the problem persists, open an issue in this repository. Describe what you ran, the expected output, and the exact error message.

Do not post private or sensitive log data in a public issue. Instead, describe the problem and include a small example with a few made-up or cleaned rows.