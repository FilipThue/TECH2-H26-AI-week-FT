---
name: inspect-csv
description: Inspect a user-specified CSV file, report its field separator (comma, semicolon, tab, pipe, ...) and list all variables (column names) in a table. Use when the user asks to inspect, describe, or check the structure, delimiter, or columns of a CSV file.
argument-hint: <path-to-csv>
---

# Inspect CSV

The user supplies the path to a CSV file (`$ARGUMENTS`). If no path is given,
ask for one. If the file does not exist, say so and stop.

## Steps

1. Read only the first few lines of the file (e.g. `head -n 5 <path>`). Never
   load the entire file into context; data files can be large.
2. Identify the separator. Run Python's `csv.Sniffer` on a sample through the
   `TECH2` conda environment to confirm your reading of the header:

   ```bash
   conda run -n TECH2 python -c "import csv, sys; s = open(sys.argv[1], newline='', encoding='utf-8-sig').read(65536); d = csv.Sniffer().sniff(s, delimiters=',;\t|'); print(repr(d.delimiter)); print(next(csv.reader([s.splitlines()[0]], d)))" <path>
   ```

   - Restrict candidates to `,`, `;`, tab and `|`.
   - Sanity check: the header and the first data rows should split into the
     same number of fields. Note that a different decimal mark (e.g. `3,5`)
     can hint at a semicolon separator.
   - If the sniffer fails or disagrees with the visual inspection, count each
     candidate in the header line and pick the one that yields a consistent
     field count across the sampled rows.
3. Extract the column names from the header line using the detected
   separator. Strip surrounding quotes and whitespace, and a UTF-8 BOM if
   present.

## Report

Reply in this format:

- **File:** `<path>`
- **Separator:** name and character, e.g. `semicolon (;)` or `tab (\t)`
- **Number of variables:** N

Then a Markdown table listing every column, in file order, with no omissions:

| # | Variable |
|---|----------|
| 1 | `first_column` |
| ... | ... |

Mention any irregularities briefly below the table (e.g. duplicate or empty
column names, inconsistent field counts, missing header). Do not modify the
file.
