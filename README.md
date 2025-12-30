# xls2gnucash

Convert HSA (Health Savings Account) transaction exports to GnuCash-compatible CSV format.

## Overview

HealthEquity exports transaction history as `.xls` files that are actually HTML tables. This tool parses those files and outputs a clean CSV that can be imported into GnuCash or other accounting software.

## Usage

```bash
./xls2gnucash <input.xls> [output.csv]
```

If no output file is specified, creates `<input>-gnucash.csv` in the same directory.

## Example

```bash
./xls2gnucash transactions.xls
# Creates transactions-gnucash.csv
```

## Output Format

The output CSV contains three columns:

| Column | Description |
|--------|-------------|
| Date | YYYY-MM-DD format |
| Description | Transaction description |
| Amount | Positive for deposits, negative for withdrawals |

## Requirements

- Python 3.6+
- No external dependencies (uses only standard library)

## License

MIT License - see [LICENSE](LICENSE)
