Welcome to the Thesis-Process-Management-Project wiki!
**Project Name:** Thesis Process Management

**Full Name:** Ali Adelnia Najafabadi

**Student ID:** 403103206

**National ID:** 0521743427

**Repository Address:** [GitHub Repository](https://github.com/AliAdelnia/Thesis-Process-Management-Project)

## Project Summary

**Project Goal:** Managing the thesis process from start to finish.

**Short Description of the Program’s Functionality:**

This project consists of 5 modules and one main program. The existing modules include the login module, professors module, students module, thesis registration and archive module, and a files module that stores data as JSON files, essentially acting as the project’s database.

As an additional feature, the **Colorama library** has been used. This library enables console outputs and texts to be displayed in different colors.

## Requirements

1. Python 3.8.8
2. Colorama library
3. OS library
4. Datetime library
5. Files\_module
6. Login\_module
7. Professors\_module
8. Students\_module
9. Thesis\_registration\_module

(Items 5 onward are custom modules created as part of this project.)
## Project Structure

The project includes 5 modules, one main program, and an additional file for generating PDFs and test images.

1. **Files\_module.py** – Creates and manages JSON files in a folder named *data* and also handles the *upload* folder for storing PDFs and images.
2. **Login\_module.py** – Handles user login. It also creates a TXT file that records the number of successful and failed login attempts for each user.
3. **Professors\_module.py** – Handles professors’ functionalities, designed using OOP principles and multiple methods.
4. **Students\_module.py** – Handles students’ functionalities, also based on OOP.
5. **Thesis\_registration\_module.py** – Manages thesis submission, archiving, and searching.
6. **payan\_nameh.py** – The main program that integrates all other modules.
7. **creat img pdf.py** – A helper script that generates a PDF and two images for testing purposes, stored in the test folder. (Created using Google search and AI assistance.)

## Classes and Methods

### **Files Module**

**Class: `files`**

* Creates a *data* folder and stores JSON files in it. Also creates an *upload* folder for PDFs and images.

**Methods:**

* `Create_file`: Initializes default JSON files (courses, persons, requests, final thesis registrations, archive).
* `Primary_data`: Inserts initial data into JSON files (sample professors, students, and courses).
* `read_as_file`: Reads data from JSON files.
* `write_at_file`: Writes data to JSON files.
* `updat_files`: Updates data in JSON files.
* `save_files_uplod`: Saves uploaded PDFs and images in secure paths (upload folder).
* `valid_pdf`: Validates PDF file format.
* `valid_img`: Validates JPG image format.
* `add_payan_nameh`: Adds a new thesis record with user input.
* `add_defa_j`: Adds a defense session created by professors.
* `add_requ`: Creates a new request and saves it in the requests file.
* `get_person_name`: Retrieves a person’s name based on their ID.

### **Login Module**

**Class: `logins`**

* Manages secure user login (users can only attempt 3 failed logins).
* Creates a TXT file to log successful and failed login attempts with timestamps.

**Methods:**

* `log`: Handles user login by validating username and password.
* `log_event`: Logs each login attempt with date and time.
* `Change_password`: Allows users to change their password.

### **Professors Module**

**Class: `professor`**

* Initialized with professor ID to access professor-specific functionalities.

**Methods:**

* `capacity`: Checks professors’ capacity for course supervision or examiner roles.
* `view_list_requests`: Allows professors to view requests related to them.
* `requesta_status`: Approve or reject a student request by ID.
* `status_asnad`: Approve or reject documents uploaded by students.
* `defense`: Create a defense session (assign examiners and date).
* `score_registration`: Register thesis scores (average of internal and external examiners).
* `evaluation_j_defa`: Evaluate the defense session (participants, final grade, archive status).
* `stu_manage`: View status of supervised students.

### **Students Module**

**Class: `daneshjo`**

* Initialized with student ID to access student functionalities.

**Methods:**

* `requests`: Submit course/thesis supervision request (capacity checks included).
* `view_satus`: View approval/rejection status of requests.
* `request_again`: Resubmit a request if previously rejected.
* `request_defense`: Request a defense session (allowed after 3 months from supervision approval).

### **Thesis Registration & Archive Module**

**Class: `final_registration`**

**Methods:**

* `input_pdf`: Upload thesis PDF.
* `input_img_jfa`: Upload first page (Persian) image of thesis.
* `input_img_jeng`: Upload first page (English) image of thesis.
* `input_data`: Submit thesis metadata (title, abstract, keywords, etc.).
* `evaluation`: Convert numeric grades into letter grades (A, B, C, D).
* `name_stu` / `name_pro`: Retrieve full names of students/professors by ID.
* `Search_archive`: Search thesis archive using filters.

## How to Run the Program

The main program is in **payan\_nameh.py**.
Before running, ensure all required modules are in the project folder.

**Steps:**

1. Run `payan_nameh.py`. The user chooses to log in or exit.
2. Enter username and password (must exist in database).
3. System auto-detects role (student/professor) and shows respective menu.
4. Student views course list and submits a supervision request.
5. Student checks request status in their menu.
6. Professor logs in and views pending requests.
7. Professor approves/rejects requests.
8. Student uploads thesis documents and files.
9. Professor approves/rejects documents.
10. After 3 months, student requests defense.
11. Professor approves defense request.
12. Professor schedules defense session.
13. After defense, professor registers grades.
14. Professor evaluates session and archives thesis.
15. Students/professors can search archived theses.


## Sample Program Output

**Login Section:**

<img width="840" height="463" alt="Screenshot (1420)" src="https://github.com/user-attachments/assets/9e1dec41-76c3-4c39-8b73-21dd68a900d9" />

Login menu selection.

<img width="776" height="390" alt="Screenshot (1421)" src="https://github.com/user-attachments/assets/5c4bd7b3-8058-4803-9a01-e541a49b763d" />

Entering username and password.


<img width="1039" height="425" alt="Screenshot (1422)" src="https://github.com/user-attachments/assets/0cdbd9e4-ef97-4a8e-8d19-404ef621df0d" />

Accessing user menu after login.

<img width="1190" height="426" alt="Screenshot (1423)" src="https://github.com/user-attachments/assets/4f8c5b54-c761-4cb7-8668-17e8a31176f0" />

Student viewing offered courses and submitting request.

<img width="979" height="419" alt="Screenshot (1424)" src="https://github.com/user-attachments/assets/1aaeb90d-d1c3-4f34-ac47-79bf3daff695" />

Submitting request. If capacity is full → error message, else → request saved.


## Issues and Suggestions

* In the **Students module**, if a defense request is rejected, there is no method to reapply. This can be improved by adding a re-request method.
* In the **Professors module**, grading could be enhanced by allowing examiners to submit their own scores instead of professors entering them manually.
* An **online defense option** can be added. Professors could notify students for online defense (via video call or text), after which the professor evaluates and archives the thesis.