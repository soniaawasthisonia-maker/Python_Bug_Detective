# Python Bug Detective

A beginner-friendly tool that scans Python code and reports common
syntax mistakes, with the line number, reason and fix.

## What it detects
- Missing colon after if / for
- Missing closing bracket
- Missing quotation mark

## Built with
Python 3, Jupyter Notebook (functions, loops, dictionaries, string handling)

## How it works
1. check_code() reads the code line by line and applies rule checks
2. Each bug is stored as a dictionary (line, error, reason, solution)
3. display_results() prints a readable report

## Example
Input: if age >= 18   -> Bug: Missing colon (line 4)

## Limitations
Line-based rules only; multi-line brackets, single-quote strings and
other statements (while, def, class) are not handled yet.

## Next steps
Add more rules, validate with Python's compile(), build a simple web UI.
