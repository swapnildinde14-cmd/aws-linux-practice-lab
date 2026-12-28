# Task 1: Linux Directory & File Practice

Basic Linux directory and file management, practised on an AWS EC2 Ubuntu instance.

## Objective

Create a `company` directory structure with separate folders and text files for employees, accounts and reports.

## Directory Structure

```text
company/
├── employees/
│   └── employee.txt
├── accounts/
│   └── accounts.txt
└── reports/
    └── report.txt
```

## Commands Used

| Command | Purpose |
|---------|---------|
| `mkdir` | Create directories |
| `cd`    | Change directory |
| `touch` | Create empty files |
| `echo`  | Write text into files (with `>`) |
| `cat`   | Display file contents |
| `mv`    | Rename or move files |
| `ls`    | List directory contents |

## Steps to Reproduce

```bash
# Create the directories
mkdir -p task1/company/employees task1/company/accounts task1/company/reports
cd task1/company

# Create the files
touch employees/employee.txt accounts/accounts.txt reports/report.txt

# Add sample content
echo "Employee details" > employees/employee.txt
echo "Account details" > accounts/accounts.txt
echo "Report details" > reports/report.txt

# Verify
ls -R
cat employees/employee.txt accounts/accounts.txt reports/report.txt
```

## Environment

- **Platform:** AWS EC2
- **OS:** Ubuntu
- **Shell:** Bash

## Author

**Swapnil Dinde**
