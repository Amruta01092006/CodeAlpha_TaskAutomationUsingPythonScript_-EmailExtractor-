# 📧 CodeAlpha - Email Address Extractor & Report Generator

## Description

The program automates the process of extracting email addresses from a text file using Python. It reads a text file, identifies all valid email addresses using Regular Expressions, removes duplicate entries, and saves the extracted emails into a separate file. Additionally, it generates a detailed report containing the total number of email addresses found, the number of unique email addresses, and groups them according to their domains.

This project demonstrates practical usage of Python automation using file handling, the `os` module, and Regular Expressions.

---

## Features

- Extracts all valid email addresses from a text file
- Removes duplicate email addresses
- Saves extracted emails into a separate text file
- Generates a detailed email report
- Categorizes emails based on their domain names
- Checks whether the input file exists before processing
- Simple and user-friendly console interface

---

## Technologies Used

- Python 3
- os Module
- re Module (Regular Expressions)
- File Handling

---

## Project Structure

```
CodeAlpha_TaskAutomationUsingPythonScript_(EmailExtractor)/
│
├── Output Screenshots/
│   ├── Input Screen.png
│   └── Output and Report.png
│
├── .gitattributes
├── CodeAlpha_TaskAutomation_(EmailExtractor).py
├── email_report.txt
├── extracted_emails.txt
├── README.md
└── Sample Email Data.txt
```

---

## How to Run

1. Clone or download this repository.
2. Open the project folder.
3. Make sure **Sample Email Data.txt** is present in the same directory.
4. Run the Python script.

```bash
python CodeAlpha_TaskAutomation_(EmailExtractor).py
```

5. Enter the input file name when prompted.

Example:

```
Enter the text file name:
Sample Email Data.txt
```

After successful execution, the program generates:

- `extracted_emails.txt`
- `email_report.txt`

---

## Sample Console Output

```
==================================================
        EMAIL EXTRACTOR & REPORT
==================================================

Enter the text file name:
Sample Email Data.txt

Extraction Completed Successfully!

----------------------------------------
Total Emails Found : 7
Unique Emails      : 5

Emails Saved In    : extracted_emails.txt
Report Saved In    : email_report.txt
```

---

## Key Concepts Used

- Functions
- Variables
- User Input
- Conditional Statements
- Loops
- Lists
- Dictionaries
- Sets
- File Handling
- Regular Expressions (`re`)
- OS Module (`os`)

---

## Learning Outcomes

Through this project, I learned how to:

- Automate repetitive tasks using Python
- Work with text files using file handling
- Use Regular Expressions to extract patterns from text
- Organize data using dictionaries and lists
- Generate structured reports automatically

---

## Future Improvements

- Export reports in CSV format
- Export reports in PDF format
- Add a graphical user interface (GUI)
- Allow users to select files using a file picker
- Process multiple text files at once

---

## Author

**Amruta Prashant Gotmare**

CodeAlpha Python Programming Internship