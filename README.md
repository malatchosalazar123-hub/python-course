# 🎓 Student Management System (V10.0)
A structured, menu-driven console application developed in pure Python.
This system manages student records in temporary memory, implementing core CRUD operations with modular programming principles. No external modules, databases or extra installations are required.

## 👤 Author Information
- **Author**: YIBU
- **Major**: Computer Science
- **Group**: Group 1

## 📌 Table of Contents
- Features
- System Architecture
- Requirements
- Getting Started
- Program Workflow
- Example Run Session
- Debugging Checklist
- Programming Concepts Used
- Known Limitations & Future Improvements

## ✨ Features
- ➕ Add Student: Capture name, gender and phone number and store the record
- 🗑️ Delete Student: Remove a student entry using their serial number
- ✏️ Update Student: Modify the name, gender and phone of an existing student
- 📄 Show All Students: Iterate and print each student record one by one in a formatted table
- 🚪 Confirm Exit: Ask user confirmation before terminating the program
- 🧱 Modular structure: Separate functions for every task, simple to test and adjust
- 📭 Empty-data handling: Shows a message when the student list contains no records

## 🧩 System Architecture
The program uses one global list `stu_info`.
Every single student is saved as a dictionary inside this list:
`{"name": "...", "sex": "...", "phone": "..."}`
Each operation is wrapped in its own function:
- `print_menu()` → display the main menu
- `add_stu_info()` → collect and append new student data
- `del_stu_info()` → remove a selected student record
- `modify_stu_info()` → overwrite existing student details
- `show_stu_info()` → loop and print all student information
- `main()` → main infinite loop to run the whole system

🛠️ Requirements
| Software | Minimum Version |
| ---- | ---- |
| Python | 3.or higher |

No third-party packages are needed.

## 🚀 Getting Started
1. Copy the Python source code and save it with a `.py` extension
2. Open your terminal, VS Code or Python IDE
3. Navigate to the file folder
4. Run the command:
```bash
python student_management.py
```

🖥️ Program Workflow

1. When the program starts, the main menu prints automatically
2. The user types a number to choose a function
3. The program runs the matching function
4. After finishing one operation, the menu loads again
5. If the user selects `0`, the exit confirmation starts
6. Type `yes` to close the program, `no` to return to the menu

## 📝 Example Run Session

```
==============================
Student Management System V10.0
1. Add Student Information
2. Delete Student Information
3. Edit Student Information
4. Query all student information
0. Exit the system
==============================
Please enter the number corresponding to the function: 1
Please enter the new students name: Malachie
Please enter the new students gender: male
Please enter the new students mobile number: 19880344107

Please enter the number corresponding to the function: 4
Student Information is as follows:
==============================
No. Name  Gender   Phone Number
1    Malachie  male   19880344107

Please enter the number corresponding to the function: 0
Are you sure you want to quit? (yes/no): no
