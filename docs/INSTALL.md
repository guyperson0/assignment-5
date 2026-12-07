# LogLens Installation and Setup Guide

These guide helps you download LogLens and set it up.

## Before you begin

You will need the following:
* **Python 3.10 or newer.**
* **Access to a terminal** on Windows, macOS, or Linux.
* **A CSV file** to analyse. A sample is included in `data/sample_logs.csv`. The file must have the headers `timestamp`, `level`, and `message`, with `level` values being `INFO`, `WARN`, and `ERROR` (case-sensitive).

## Step 1: Download project files

1. Open the LogLens repository.
2. Select the green **Code → Download ZIP**.
3. Extract the ZIP file.

# Step 2: Run LogLens on the sample file

From the repository root:
```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

To count all records, omit `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

To see valid command-line options, run:

```bash
python loglens.py --help
```

You can replace `data/sample_logs.csv` with the location of your own CSV file.

## Troubleshooting

| Problem | Likely cause | What to do |
| --- | --- | --- |
| `python` is not recognized, or the version is older than 3.10 | Python is missing, outdated, or uses a different launcher name | Try `python3` or `py`. If neither reports 3.10 or newer, install a current Python (see Step 1). |
| `can't open file ... loglens.py` | You are not in the repository root | Change to the folder that contains `loglens.py` (see Step 3). |
| `File not found: <path>` | The path after `--file` is wrong | Check the spelling and location. Try a full path, or run the sample command first to confirm LogLens works. |
| `Cannot read file: <path>` | You do not have permission to read the file | Check the file's permissions, or copy it to a folder you can read. |
| `CSV must contain timestamp, level, and message columns` | The header row is missing a required column or uses different names | Rename the headers to exactly `timestamp`, `level`, and `message` in the header row. Edit a copy, not your original. |
| `invalid choice` for `--level` | The level is lowercase or not one of the accepted values | Use `INFO`, `WARN`, or `ERROR` in uppercase. |
| The count is 0 for a level you expected | The `level` column has different spellings, such as lowercase values | LogLens counts only exact uppercase matches. Check the values in your `level` column. |

## Still stuck?

Open an issue in the GitHub repository. Include the command you ran, the full error message, your Python version, and your operating system.

**Do not attach your original log file or paste sensitive log data into a public issue.** Instead, describe the problem and share a small, sanitized example with just a few rows containing no private information.
