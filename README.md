#Grades Management System (Python)

A complete, menu-driven Command-Line Interface (CLI) application built in Python to manage student grade records. This project demonstrates how core Python programming fundamentals (dictionaries, functions, loops, conditionals and string formatting) work together to build an interactive CRUD (Create, Read, Update, Delete) system.

##1. Project Overview & Architecture

The application follows a modular design where data storage, individual operations and program control are separated into distinct components:
<img width="1152" height="864" alt="download" src="https://github.com/user-attachments/assets/87d98713-cdc5-4e9f-ad3b-9dd32bb02b6d" />



##2. Core Python Concepts Used

• Dictionaries (dict): Used as an in-memory key-value database ({student_name: grade}), allowing fast lookups, updates and deletions by student name.
• User-Defined Functions (def): Each feature is isolated into its own reusable function, making the code organized, readable and easy to maintain.
• Infinite while Loop & break: Keeps the menu active after every action until the user explicitly chooses to exit.
• for Loop & .items(): Iterates through all key-value pairs in the dictionary simultaneously using tuple unpacking (for name, grade in grades.items():).
• Conditional Statements (if / elif / else): Handles menu routing, empty dictionary checks (if not grades:), and membership validation (if name in grades:) to prevent KeyError crashes.
• Formatted String Literals (f-strings): Dynamically injects variables and dictionary lookups directly into user-facing output messages.

##3. Detailed Function Breakdown


##0. Global Data Storage (grades)

python
grades = {}

• Purpose: Initializes an empty dictionary in global scope so all functions can access and modify the same student records throughout the session.
• Structure: Key (str) stores the student's unique name; Value (str) stores the student's grade.

##1. add_grade()

Purpose: Adds a new student and their grade into the grades dictionary.
python
def add_grade():
    name = input("Enter student name: ")
    grade = input("Enter grade: ")
    grades[name] = grade
    print(f"{name}'s grade added successfully!")
    
1. Collect Input: Prompts the user for name and grade using Python's built-in input() function.
2. Dictionary Assignment (grades[name] = grade): Uses square bracket assignment to store name as the key and grade as its corresponding value.
3. Confirmation: Prints a dynamic f-string confirming the record was saved.

##2. show_all_grades()

Purpose: Displays every student and grade currently stored in the system or notifies the user if no records exist.
python
def show_all_grades():
    if not grades:
        print("No grades available.")
    else:
        print("--- All Grades ---")
        for name, grade in grades.items():
            print(f"{name}: {grade}")

1. Empty Check (if not grades:): In Python, an empty dictionary {} evaluates to False. Using not grades detects when zero records exist and prints "No grades available."
2. Header Output: Prints "--- All Grades ---" when data is present.
3. Dictionary Iteration (grades.items()): Retrieves every (key, value) pair as a tuple and unpacks them into name and grade on each pass of the for loop.

##3. show_specific_grade()

Purpose: Searches for an individual student by name and displays their grade if found.
python
def show_specific_grade():
    name = input("Enter the student's name: ")
    if name in grades:
        print(f"{name}'s grade: {grades[name]}")
    else:
        print("Student not found.")

1. Search Query: Prompts the user for the target student's name.
2. Membership Validation (if name in grades:): Safely checks whether name exists among the dictionary's keys before attempting to access it, preventing a runtime KeyError.
3. Key Lookup (grades[name]): Retrieves and displays the grade linked to that key or prints "Student not found." if the key does not exist.

##4. update_grade()

Purpose: Modifies the grade of an existing student in the dictionary.
python
def update_grade():
    name = input("Enter the student's name to update: ")
    if name in grades:
        new_grade = input("Enter the new grade: ")
        grades[name] = new_grade
        print(f"{name}'s grade updated successfully!")
    else:
        print("Student not found.")

1. Existence Check First (if name in grades:): Verifies the student is already in the system before asking for a new grade (ensuring non-existent names are not accidentally added as new entries).
2. Value Overwrite (grades[name] = new_grade): Because dictionary keys are unique and dictionaries are mutable, assigning a new value to an existing key cleanly replaces the old grade.
3. Error Handling: Prints "Student not found." if the student does not exist.

##5. delete_grade()

Purpose: Permanently removes a student's record from the dictionary.
python
def delete_grade():
    name = input("Enter the student's name to delete: ")
    if name in grades:
        del grades[name]
        print(f"{name}'s record deleted successfully!")
    else:
        print("Student not found.")

1. Existence Check (if name in grades:): Confirms the record exists before attempting removal so Python does not raise a KeyError.
2. Deletion (del grades[name]): Uses Python's del statement to remove both the key (name) and its associated value from grades.
3. Feedback: Outputs a confirmation message on success or "Student not found." if absent.

##6. menu()

Purpose: Serves as the main interactive controller that keeps the program running until the user exits.
python
def menu():
    while True:
        print("\n===== Grade Management System =====")
        print("1. Add Student Grade")
        print("2. Show All Grades")
        print("3. Show Specific Student's Grade")
        print("4. Update Grade")
        print("5. Delete Grade")
        print("6. Exit")
        
        choice = input("Choose an option (1-6): ")
        
        if choice == '1':
            add_grade()
        elif choice == '2':
            show_all_grades()
        elif choice == '3':
            show_specific_grade()
        elif choice == '4':
            update_grade()
        elif choice == '5':
            delete_grade()
        elif choice == '6':
            print("Exiting program. Goodbye!")
            break
        else:
            print("Invalid option. Please choose a number between 1 and 6.")

1. Continuous Loop (while True:): Repeatedly displays the 6 menu options after every completed task.
2. String Comparison (choice == '1'): Compares the user's string input against options '1' through '6' using an if / elif / else decision tree and calls the matching worker function.
3. Termination (break): When '6' is selected, prints "Exiting program. Goodbye!" and executes break to exit the while loop cleanly.
4. Input Fallback (else:): Catches invalid menu selections without crashing and prompts the user again.

#4. How to Run


Option 1: Google Colab / Jupyter Notebook

1. Open the .ipynb file in Google Colab or Jupyter Notebook.
2. Run all cells in sequential order (Runtime -> Run all).
3. Interact with the menu directly in the output prompt below menu().

Option 2: Local Python Environment

1. Ensure Python 3.x is installed on your machine.
2. Run the script from your terminal:bash
python grades_management_system.py
Use code with caution.

#5. Sample Program Execution

text
===== Grade Management System =====
1. Add Student Grade
2. Show All Grades
3. Show Specific Student's Grade
4. Update Grade
5. Delete Grade
6. Exit
Choose an option (1-6): 1
Enter student name: Ali
Enter grade: 85
Ali's grade added successfully!

===== Grade Management System =====
1. Add Student Grade
2. Show All Grades
3. Show Specific Student's Grade
4. Update Grade
5. Delete Grade
6. Exit
Choose an option (1-6): 2
--- All Grades ---
Ali: 85

===== Grade Management System =====
1. Add Student Grade
2. Show All Grades
3. Show Specific Student's Grade
4. Update Grade
5. Delete Grade
6. Exit
Choose an option (1-6): 6
Exiting program. Goodbye!
Use code with caution.
