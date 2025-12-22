# Personal Expense Tracker (CLI)

A command-line expense tracker that helps users record daily spending, view history, and track remaining balance using simple file-based storage (Python) plus an archiving utility (Bash).

## Demo (What it looks like)
> Add 1–2 screenshots or a short GIF of the terminal here.
- Example: `assets/demo-add-expense.png`
- Example: `assets/demo-view-expenses.png`

## Features
- Add new expenses with input validation (date format, positive amount, cannot overspend)
- Automatically updates balance after every expense
- Search expenses by item name (partial match) or exact amount
- Archive older daily files using a Bash script (with logs + search by date)

## Tech Stack
- Python 3 (CLI app)
- Bash (archiving & file automation)
- Text files for storage (`balance.txt`, `expenses_YYYY-MM-DD.txt`)

## Project Structure
- `expenses-tracker.py` — main CLI application
- `balance.txt` — stores current balance
- `expenses_YYYY-MM-DD.txt` — daily expense files
- `archive_expenses.sh` — archive/search script
- `archives/` — archived files (created by the script)
- `archive_log.txt` — archive operation logs

## Getting Started

### Requirements
- Python 3
- Terminal / Command Prompt
- Git Bash (Windows) if you want to run the Bash script

### Install
```bash
git clone https://github.com/honnete-1/Lab3-Personal-Expense-Tracker_honnete-1.git
cd Lab3-Personal-Expense-Tracker_honnete-1
