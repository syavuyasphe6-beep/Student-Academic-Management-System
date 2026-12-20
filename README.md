# Student Academic Performance Management System

## Project Overview

The Student Academic Performance Management System is a console-based application developed in C. It allows a lecturer to capture student information, enter assessment marks and calculate a student's final academic mark using predefined assessment weightings.

The project demonstrates the use of fundamental C programming concepts to solve a practical academic record-management problem.

## Features

- Capture lecturer information.
- Capture student names and surnames.
- Accept and validate a 9-digit student number.
- Capture marks for four assessments.
- Validate assessment marks within the range of 0–100.
- Calculate the final mark using weighted assessment contributions.
- Display a structured student summary.

## Assessment Weightings

| Assessment | Weight |
|---|---:|
| Test 1 | 10% |
| Test 2 | 10% |
| Assignment | 10% |
| Examination | 70% |
| **Total** | **100%** |

## Technologies Used

- C Programming Language
- GCC Compiler
- Visual Studio Code
- Git and GitHub (version control)

## Programming Concepts Demonstrated

- Functions and modular programming
- Arrays and loops
- Pointers
- Structures (if used in the published source version)
- Conditional statements
- Input validation
- String handling
- Arithmetic operations and weighted calculations

## How to Compile and Run

Make sure GCC is installed and available in your terminal.

Compile the program:

```bash
gcc -std=c11 -Wall -Wextra -pedantic main.c -o student_system.exe
```

Run the program in Windows PowerShell:

```powershell
.\student_system.exe
```

## Current Limitations

- The application currently processes one student record at a time.
- Student information is not permanently stored in a file or database.
- Assessment weightings are predefined in the source code.

## Future Improvements

- Support multiple student records.
- Implement file handling for permanent data storage.
- Add student record searching and updating.
- Calculate class averages and other statistics.
- Support multiple subjects.

## Project Status

Initial console-based implementation completed. Further development and improvements are planned.
