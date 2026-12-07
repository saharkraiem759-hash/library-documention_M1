# Software Requirements Specification (SRS)

## Library Management System — `sumitkumar1503/librarymanagement`

| Item | Value |
|------|--------------------------------------------------------------|
| Course | Software Documentation |
| Milestone | M2 — Software Requirements Specification (SRS) |
| Student / Author | Sahar Kraiem (`saharkraiem759-hash`) |
| Work mode | Individual |
| Target system | `sumitkumar1503/librarymanagement` (Python 3 / Django 3.0.5) |
| Analysed revision | Commit `228b9d4` on branch `master` (25 November 2023) |
| Reference standard | IEEE 830-1998, aligned with ISO/IEC/IEEE 29148 |
| Document version | 1.0 — 8 December 2026 |
| Markdown source | `docs/srs.md` in the documentation repository |

### Revision History

| Version | Date | Author | Description |
|---------|------------|--------------|------------------------------------------------|
| 0.1 | 25 Nov 2026 | Sahar Kraiem | Source code inspection and requirement extraction |
| 0.5 | 2 Dec 2026 | Sahar Kraiem | Functional and non-functional requirements drafted |
| 0.9 | 6 Dec 2026 | Sahar Kraiem | Traceability matrix completed and checked against the code |
| 1.0 | 8 Dec 2026 | Sahar Kraiem | Review, corrections and final release for M2 |

### Table of Contents

1. Introduction
2. Overall Description
3. External Interface Requirements
4. Functional Requirements
5. Non-Functional Requirements
6. Data Requirements
7. Requirements Traceability Matrix
8. Verification of the Requirements
9. Contribution Table
10. Appendix A — URL Map

# 1. Introduction

## 1.1 Purpose

This document specifies the software requirements of the open-source Library Management System published in the GitHub repository `sumitkumar1503/librarymanagement`. It states **what the existing system does** and the quality constraints under which it does it. The requirements were *recovered from the source code* (reverse-engineered); they describe the system as it is implemented and are not a wish list for a future product.

The document closes the highest-priority gap identified in Milestone 1 (M1), where the gap analysis recorded that the project has no formal requirements specification. The intended readers are the course instructor, maintainers who need to understand the system before changing it, and the author of the later design (IEEE 1016), user manual and testing documents, which will refer to the requirement identifiers defined here.

## 1.2 Scope

The product is a small web application, called **Library Management** in its user interface, that lets a library administrator keep a catalogue of books, issue books to registered students, and follow up due dates and late fines, while students can see the books issued to them and mark them as returned.

**Inside the scope of this SRS:** every behaviour reachable through the URL routes declared in `librarymanagement/urls.py`, the data model in `library/models.py`, the forms in `library/forms.py`, the HTML templates in `templates/library/`, and the configuration in `librarymanagement/settings.py`.

**Outside the scope:** changing the source code, proposing new features, the internal design of the Django framework itself, and deployment to a production environment.

## 1.3 Definitions, Acronyms and Abbreviations

| Term | Meaning |
|--------------|--------------------------------------------------------------------|
| SRS | Software Requirements Specification |
| FR / NFR | Functional Requirement / Non-Functional Requirement |
| RTM | Requirements Traceability Matrix |
| Admin | A Django user whose `is_staff` or `is_superuser` flag is set; plays the librarian role |
| Student | A Django user who belongs to the `STUDENT` group and has a `StudentExtra` record |
| Visitor | A person using the site without being signed in |
| Enrollment | The student's enrolment number, stored as text in `StudentExtra.enrollment` |
| Issue | Lending a book to a student; stored as one `IssuedBook` record |
| Fine | Amount charged for late return; 10 currency units per late day (the README states rupees) |
| View | A Django function in `library/views.py` that handles one URL |
| MVT | Model–View–Template, the architectural pattern used by Django |
| CSRF | Cross-Site Request Forgery |
| ORM | Object-Relational Mapper (Django's database layer) |

## 1.4 References

1. IEEE Std 830-1998, *IEEE Recommended Practice for Software Requirements Specifications*.
2. ISO/IEC/IEEE 29148:2018, *Systems and software engineering — Life cycle processes — Requirements engineering*.
3. Target system source code: `https://github.com/sumitkumar1503/librarymanagement`, commit `228b9d4cacc25239261d3866a42ad39965275949`.
4. Milestone 1 report, *Documentation Plan and Gap Analysis Report*, Sahar Kraiem; repository `https://github.com/saharkraiem759-hash/library-documentation_M1`.
5. Django 3.0 documentation, `https://docs.djangoproject.com/en/3.0/`.

## 1.5 Method Used to Extract the Requirements

1. The repository was cloned at the revision named above and every Python file and HTML template was read (527 lines of Python in the `library` and `librarymanagement` packages, excluding migrations, and 26 HTML templates).
2. Each URL route in `urls.py` was followed to its view function, the forms and models that the view uses, and the template it renders.
3. One requirement was written for each observable behaviour, and the file, function and line numbers that implement it were recorded at the same time.
4. Quality attributes were taken only from what the code or configuration actually enforces (middleware, decorators, field constraints, settings).
5. Anything that the assignment brief mentions as an example but that the code does not contain was listed as *absent* (Section 2.7) instead of being written as a requirement.

## 1.6 Document Overview

Section 2 describes the product and its users. Section 3 lists the external interfaces. Sections 4 and 5 contain the numbered functional and non-functional requirements. Section 6 describes the stored data. Section 7 is the traceability matrix that links every requirement to code. Section 8 reports the review of the document, including places where the implementation falls short of the stated behaviour. Section 9 is the contribution table.

# 2. Overall Description

## 2.1 Product Perspective

The system is a self-contained, server-rendered web application built with the Django framework. It consists of one Django project (`librarymanagement`) containing one application (`library`). All pages are produced on the server from HTML templates; there is no separate front-end application and no public API. Data is stored in a single SQLite file (`db.sqlite3`) created by the Django migrations. The only external service used is an SMTP mail server for the *Contact Us* form.

```
 Browser (Visitor / Student / Admin)
        |  HTTP request (GET / POST)
        v
 librarymanagement/urls.py  -->  library/views.py  -->  library/forms.py
                                        |                     |
                                        v                     v
                              templates/library/*.html   library/models.py
                                                              |
                                                              v
                                                   SQLite database (db.sqlite3)
                                 views.contactus_view --> SMTP server (smtp.gmail.com:587)
```

## 2.2 Product Functions (Summary)

- Public pages: home page, role selection pages, *About Us* and *Contact Us*.
- Student self-registration, sign-in and sign-out.
- Admin sign-in and sign-out, with an admin dashboard.
- Book catalogue: add a book and list all books.
- Issuing: issue a book to a student and list all issued books with dates, fine and status.
- Student list for the admin.
- Student view of own issued books, with a *Return* action.
- Automatic due date (15 days) and automatic late-fine calculation.
- Back-office data maintenance through the built-in Django administration site.

## 2.3 User Classes and Characteristics

| User class | How the system recognises it | Main activities | Expected skills |
|-----------|----------------------------|-------------------------------|------------------|
| Visitor | Not signed in | Reads public pages, sends feedback, registers as a student, signs in | Basic web browsing |
| Student | Member of group `STUDENT` (`is_student`) | Views books issued to them, sees fines, marks a book as returned | Basic web browsing |
| Admin (librarian) | `is_staff` or `is_superuser` (`is_admin`) | Adds and lists books, issues books, monitors issued books and fines, lists students | Basic web browsing; knows library procedures |
| System maintainer | Shell access to the server | Creates admin accounts with `manage.py createsuperuser`, runs migrations, edits `settings.py` | Python / Django knowledge |

## 2.4 Operating Environment

- **Server side:** Python 3.7.6 (stated in the README), Django 3.0.5, `django-widget-tweaks` 1.4.8, `pytz` 2020.1, `sqlparse` 0.3.1 and `asgiref` 3.2.7, as pinned in `requirements.txt`. The application is started with `python manage.py runserver` and is served on `http://127.0.0.1:8000/`.
- **Database:** SQLite 3, one file in the project folder.
- **Client side:** any modern web browser with JavaScript enabled and Internet access, because Bootstrap 4.3.1, Font Awesome 4.7.0 and jQuery are loaded from public CDNs.

## 2.5 Design and Implementation Constraints

- The application is bound to the Django 3.0 MVT structure and to Django's built-in authentication (`django.contrib.auth`).
- The configuration in `settings.py` is a development configuration: `DEBUG = True` and `ALLOWED_HOSTS = []`, so the system only answers requests addressed to `localhost` / `127.0.0.1`.
- The user interface language is English only; no translation files exist.
- The administrator sign-up route is disabled in the code (`urls.py` line 33 is commented out); admin accounts can only be created by the system maintainer.

## 2.6 Assumptions and Dependencies

- A reachable SMTP account must be configured in `settings.py` for the *Contact Us* form to work; without it the form raises an error because `fail_silently` is `False`.
- At least one admin account has been created with `manage.py createsuperuser` before the system is used.
- The server clock is correct, because due dates and fines are calculated from the server's current date.

## 2.7 Functions Checked and Found Absent

The M2 brief gives sign-in, data entry, search and reports as examples of functions to extract *if they exist*. The following were looked for and are **not** implemented in the analysed revision, so no requirement was written for them:

| Function | Result of the check |
|------------------------|-----------------------------------------------------------------|
| Book or student search | No search field, query parameter or filter exists in any view or template |
| Report generation / export | No report, PDF, CSV or print feature exists; the list pages are the only overview |
| Editing or deleting a book in the application pages | Only *add* and *view* exist; changes are possible only through the Django admin site (FR-22) |
| Admin self-registration | Template `adminsignup.html` exists but its route and view are disabled |
| Password reset by e-mail | Routes are included through `accounts/` but no project templates or links use them |
| Availability / stock count of copies | The `Book` model has no quantity or availability field |

# 3. External Interface Requirements

## 3.1 User Interfaces

All interfaces are HTML pages rendered from `templates/library/`. Three navigation bars exist and are included by the pages according to the user's role: `navbar.html` (visitor), `navbaradmin.html` (admin) and `navbarstudent.html` (student). Every page ends with the shared `footer.html`.

| Page (template) | URL | Shown to | Purpose |
|-------------------------|------------------------|----------|-------------------------------------|
| `index.html` | `/` | Visitor | Home page with role choice |
| `adminclick.html`, `studentclick.html` | `/adminclick`, `/studentclick` | Visitor | Entry page for each role |
| `studentsignup.html` | `/studentsignup` | Visitor | Student registration form |
| `adminlogin.html`, `studentlogin.html` | `/adminlogin`, `/studentlogin` | Visitor | Sign-in forms |
| `adminafterlogin.html` | `/afterlogin` | Admin | Admin dashboard |
| `studentafterlogin.html` | `/afterlogin` | Student | Student dashboard |
| `addbook.html`, `bookadded.html` | `/addbook` | Admin | Add a book; confirmation |
| `viewbook.html` | `/viewbook` | Admin | List of all books |
| `issuebook.html`, `bookissued.html` | `/issuebook` | Admin | Issue a book; confirmation |
| `viewissuedbook.html` | `/viewissuedbook` | Admin | All issued books with fine and status |
| `viewstudent.html` | `/viewstudent` | Admin | List of registered students |
| `viewissuedbookbystudent.html` | `/viewissuedbookbystudent` | Student | Own issued books and *Return* button |
| `aboutus.html` | `/aboutus` | Everyone | Static information page |
| `contactus.html`, `contactussuccess.html` | `/contactus` | Everyone | Feedback form; confirmation |

## 3.2 Hardware Interfaces

None. The system has no direct hardware interface (no barcode scanner, printer or card reader integration).

## 3.3 Software Interfaces

| Interface | Used for | Evidence |
|---------------------|---------------------------------|-----------------------------------|
| Django 3.0.5 framework | Routing, ORM, forms, authentication, sessions, templates | `requirements.txt`, `settings.py` lines 34–52 |
| SQLite 3 | Persistent storage | `settings.py` lines 78–83 |
| SMTP server `smtp.gmail.com`, port 587, TLS | Sending feedback e-mail | `settings.py` lines 130–135 |
| Bootstrap 4.3.1, Font Awesome 4.7.0, jQuery (CDN) | Page layout, icons, drop-down menus | `<link>` / `<script>` tags in the templates |

## 3.4 Communications Interfaces

Browser and server communicate over HTTP using GET for page retrieval and POST for form submission. The development server uses plain HTTP on port 8000. Outgoing e-mail uses SMTP with STARTTLS on port 587.

# 4. Functional Requirements

Each requirement has a unique identifier `FR-nn`, a statement written with *shall*, and a priority: **H** (essential to the library workflow), **M** (important support function) or **L** (informational). The implementing code is given in the traceability matrix in Section 7.

## 4.1 Public Access and Navigation

| ID | Requirement | Priority |
|-------|---------------------------------------------------------------------------|----|
| FR-01 | The system shall display a public home page to visitors, and shall redirect a user who is already signed in from the home page to their dashboard (`/afterlogin`). | M |
| FR-02 | The system shall provide a separate entry page for each role (`/adminclick` and `/studentclick`) that leads to the matching sign-in page, and shall redirect signed-in users from these pages to their dashboard. | L |
| FR-03 | The system shall show a navigation menu that matches the user's role: visitor menu (Home, Admin, Student, About Us, Contact Us), admin menu (Book, Issue Book, Student, Logout) or student menu (Issue Book → View Issued Book, Logout). | M |
| FR-04 | The system shall display a static *About Us* page to any user. | L |

## 4.2 Accounts and Authentication

| ID | Requirement | Priority |
|-------|---------------------------------------------------------------------------|----|
| FR-05 | The system shall allow a visitor to register as a student by entering first name, last name, username, password, enrollment number and branch. | H |
| FR-06 | On successful registration the system shall create the user account, create the linked student record, add the user to the `STUDENT` group (creating the group if it does not exist) and redirect to the student sign-in page. | H |
| FR-07 | The system shall allow a student to sign in with username and password on the student sign-in page. | H |
| FR-08 | The system shall allow an admin to sign in with username and password on the admin sign-in page. | H |
| FR-09 | After a successful sign-in the system shall send the user to `/afterlogin` and display the admin dashboard to admins and the student dashboard to students. | H |
| FR-10 | The system shall allow a signed-in user to sign out and shall then display the public home page. | H |
| FR-11 | The system shall restrict the book, issuing and student-list functions (FR-12 to FR-18) to admins: a visitor who requests them shall be redirected to the admin sign-in page, and a signed-in user who is not an admin shall be redirected to a sign-in page instead of the function. | H |

## 4.3 Book Catalogue

| ID | Requirement | Priority |
|-------|---------------------------------------------------------------------------|----|
| FR-12 | The system shall allow an admin to add a book by entering its name, ISBN, author and category, and shall display a confirmation page when the book is saved. | H |
| FR-13 | The system shall limit the book category to one of five values — Education, Entertainment, Comics, Biography, History — with Education as the default. | M |
| FR-14 | The system shall display to an admin a list of all books showing name, ISBN, author and category, and shall display the message "Have 0 book" when the catalogue is empty. | H |

## 4.4 Issuing and Returning Books

| ID | Requirement | Priority |
|-------|---------------------------------------------------------------------------|----|
| FR-15 | The system shall allow an admin to issue a book by choosing the book (shown as *name [ISBN]*) and the student (shown as *first name [enrollment]*) from lists of the existing records, and shall display a confirmation page when the issue is saved. | H |
| FR-16 | When a book is issued the system shall record the issue date automatically, set the expiry (due) date to 15 days after the issue, and set the status to *Issued*. | H |
| FR-17 | The system shall display to an admin a list of all issued books showing student name, enrollment, book name, author, issue date, expiry date, fine and status, and shall display "0 book Issued" when there are none. | H |
| FR-18 | The system shall display to an admin a list of all registered students showing name, enrollment and branch, and shall display "No Student Registered in Library" when there are none. | M |
| FR-19 | The system shall calculate the fine for an issued book as 10 currency units for each day beyond 15 days since the issue date, and 0 otherwise; the fine shall not be shown for a book whose status is *Returned*. | H |
| FR-20 | The system shall display to a signed-in student only the books issued under that student's enrollment number, showing student name, enrollment, branch, book name, author, issue date, expiry date, fine and status, and shall display "No book Issued to you" when there are none. | H |
| FR-21 | The system shall show a *Return* action next to each of the student's books whose status is *Issued*; choosing it shall change the status of that issue record to *Returned* and show the student's issued-book list again. | H |

## 4.5 Administration and Communication

| ID | Requirement | Priority |
|-------|---------------------------------------------------------------------------|----|
| FR-22 | The system shall make the book, student and issued-book records manageable (create, change, delete) by superusers and authorised staff users through the built-in Django administration site at `/admin/`. | M |
| FR-23 | The system shall provide a *Contact Us* form with the fields Name (up to 30 characters), Email (valid e-mail address) and Message (up to 500 characters). | M |
| FR-24 | When a valid *Contact Us* form is submitted the system shall send an e-mail containing the sender's name, e-mail address and message to the library's configured mailbox and shall display a success page. | M |

## 4.6 Main Use Cases

**UC-1 — Register as a student** (FR-05, FR-06)

| Element | Description |
|---------------|--------------------------------------------------------------------|
| Actor | Visitor |
| Precondition | The visitor is not signed in |
| Main flow | 1. Visitor opens *Student* → *Signup*. 2. System shows the registration form. 3. Visitor enters first name, last name, username, password, enrollment and branch and presses *Sign Up*. 4. System saves the account with a hashed password, saves the student record and adds the user to group `STUDENT`. 5. System shows the student sign-in page. |
| Postcondition | A student account exists and can sign in |

**UC-2 — Add a book** (FR-11, FR-12, FR-13)

| Element | Description |
|---------------|--------------------------------------------------------------------|
| Actor | Admin |
| Precondition | The admin is signed in |
| Main flow | 1. Admin chooses *Book* → *Add Book*. 2. System shows the book form. 3. Admin enters name, ISBN, author, chooses a category and presses *ADD*. 4. System validates and saves the book. 5. System shows the confirmation page. |
| Alternative flow | 4a. A field is invalid (for example a non-numeric ISBN): the system shows the form again without saving. |
| Postcondition | The book appears in *View Book* and in the issue-book list |

**UC-3 — Issue a book to a student** (FR-15, FR-16)

| Element | Description |
|---------------|--------------------------------------------------------------------|
| Actor | Admin |
| Precondition | The admin is signed in; at least one book and one student exist |
| Main flow | 1. Admin chooses *Issue Book* → *Issue New Book*. 2. System shows two lists: books and students. 3. Admin selects one of each and presses *ISSUE*. 4. System stores an issue record with today's date, an expiry date 15 days later and status *Issued*. 5. System shows the confirmation page. |
| Postcondition | The issue appears in the admin's and the student's issued-book lists |

**UC-4 — View own books and return a book** (FR-19, FR-20, FR-21)

| Element | Description |
|---------------|--------------------------------------------------------------------|
| Actor | Student |
| Precondition | The student is signed in |
| Main flow | 1. Student chooses *Issue Book* → *View Issued Book*. 2. System lists the books issued to the student with dates, fine and status. 3. Student presses *Return* next to a book with status *Issued*. 4. System sets the status to *Returned*. 5. System shows the updated list, without a fine or *Return* button for that book. |
| Postcondition | The issue record has status *Returned* |

**UC-5 — Monitor issued books and fines** (FR-17, FR-19)

| Element | Description |
|---------------|--------------------------------------------------------------------|
| Actor | Admin |
| Precondition | The admin is signed in |
| Main flow | 1. Admin chooses *Issue Book* → *View Issued Book*. 2. System reads every issue record, looks up the matching book and student, and calculates the fine. 3. System shows the table with dates, fine and status. |
| Postcondition | None (read-only) |

# 5. Non-Functional Requirements

The requirements below are limited to quality attributes that the analysed code or configuration actually enforces. Where the code defines no measurable target (for example a response-time figure), this is stated instead of inventing one.

## 5.1 Security

| ID | Requirement | Priority |
|--------|--------------------------------------------------------------------------|----|
| NFR-01 | The system shall store user passwords only as salted hashes produced by Django's password hasher, never as plain text. | H |
| NFR-02 | The system shall protect every form submission against cross-site request forgery by requiring a CSRF token. | H |
| NFR-03 | The system shall keep the signed-in state in a server-side session identified by a browser cookie, using Django's session and authentication middleware. | H |
| NFR-04 | The system shall enforce role-based access on the server, in the view functions, and not only by hiding menu items. | H |
| NFR-05 | The system shall send the `X-Frame-Options` header so that its pages cannot be embedded in frames on other sites (clickjacking protection). | M |
| NFR-06 | The system shall send feedback e-mail over an encrypted (TLS) SMTP connection. | M |

## 5.2 Usability

| ID | Requirement | Priority |
|--------|--------------------------------------------------------------------------|----|
| NFR-07 | The user interface shall be responsive: pages shall declare a mobile viewport and use the Bootstrap 4 grid and a collapsible navigation bar so that they adapt to small screens. | M |
| NFR-08 | The interface shall be consistent: every page shall include a role-specific navigation bar and the common footer, and list pages shall show an explicit message when there is no data. | M |
| NFR-09 | Selection of books and students when issuing shall be done from lists of existing records, so that the user cannot type an unknown ISBN or enrollment number. | M |

## 5.3 Reliability and Data Integrity

| ID | Requirement | Priority |
|--------|--------------------------------------------------------------------------|----|
| NFR-10 | The system shall validate input on the server before saving: field lengths, numeric non-negative ISBN, allowed category and status values, and a valid e-mail address. | H |
| NFR-11 | Deleting a user account shall also delete the linked student record, so that no student record exists without an account. | M |

## 5.4 Maintainability and Portability

| ID | Requirement | Priority |
|--------|--------------------------------------------------------------------------|----|
| NFR-12 | The code shall follow the Django MVT separation: data definitions in `models.py`, input definitions in `forms.py`, request handling in `views.py`, routing in `urls.py` and presentation in templates. | M |
| NFR-13 | Changes to the database structure shall be versioned as Django migration files so that the schema can be rebuilt on any machine. | M |
| NFR-14 | The system shall run on any operating system that supports Python 3.7 with the pinned packages in `requirements.txt`, and shall need no separate database server. | M |

## 5.5 Performance

| ID | Requirement | Priority |
|--------|--------------------------------------------------------------------------|----|
| NFR-15 | Each page shall be produced in a single request–response cycle on the server, with no additional data requests from the browser. | L |

No response-time, throughput or capacity target is defined anywhere in the code, configuration or README. The list pages load all records without pagination, and the admin issued-book list runs two extra database queries per issue record; the system is therefore suited to a small library data set. A measurable performance target should be agreed before the testing milestone.

# 6. Data Requirements

The application defines three entities in `library/models.py` and reuses Django's `User` and `Group` entities.

| Entity | Field | Type and constraint | Notes |
|-------------|-------------|-----------------------------|------------------------------------|
| `User` (Django) | `first_name`, `last_name`, `username`, `password` | Django built-in | `username` unique; password hashed |
| `StudentExtra` | `user` | One-to-one to `User`, cascade delete | One student record per account |
| | `enrollment` | Text, max 40 | Used to link issue records to the student |
| | `branch` | Text, max 40 | Study branch / department |
| `Book` | `name` | Text, max 30 | |
| | `isbn` | Positive integer | Used to link issue records to the book |
| | `author` | Text, max 40 | |
| | `category` | Text, max 30, one of 5 choices | Default `education` |
| `IssuedBook` | `enrollment` | Text, max 30 | Copy of the student's enrollment number |
| | `isbn` | Text, max 30 | Copy of the book's ISBN |
| | `issuedate` | Date, `auto_now=True` | Set automatically on save |
| | `expirydate` | Date, default today + 15 days | From `get_expiry()` |
| | `status` | Text, `Issued` or `Returned` | Default `Issued` |

`IssuedBook` is linked to `Book` and `StudentExtra` by value (ISBN and enrollment text), not by database foreign keys.

# 7. Requirements Traceability Matrix

The matrix links every requirement to the code that implements it. Paths are relative to the root of the target repository at commit `228b9d4`; line numbers are given as `file:lines`. Abbreviations: `views.py`, `forms.py`, `models.py` and `admin.py` are in `library/`; `urls.py` and `settings.py` are in `librarymanagement/`; templates are in `templates/library/`.

## 7.1 Functional Requirements

| ID | Summary | Route | Implementing code (file:lines — function / class) | Template |
|------|----------------|-----------|------------------------------------------|----------------|
| FR-01 | Home page and redirect | `/` | `urls.py:27`; `views.py:13-16` `home_view` | `index.html` |
| FR-02 | Role entry pages | `/adminclick`, `/studentclick` | `urls.py:29-30`; `views.py:19-22` `studentclick_view`; `views.py:25-28` `adminclick_view` | `adminclick.html`, `studentclick.html` |
| FR-03 | Role-specific menus | all pages | `{% include %}` of the navigation bar in each template | `navbar.html`, `navbaradmin.html`, `navbarstudent.html` |
| FR-04 | About Us page | `/aboutus` | `urls.py:50`; `views.py:183-184` `aboutus_view` | `aboutus.html` |
| FR-05 | Student registration form | `/studentsignup` | `urls.py:34`; `views.py:38-57` `studentsignup_view`; `forms.py:15-18` `StudentUserForm`; `forms.py:20-23` `StudentExtraForm` | `studentsignup.html` |
| FR-06 | Account, student record and group creation | `/studentsignup` | `views.py:45-54` (`form1.save`, `set_password`, `f2.save`, `Group.objects.get_or_create`); `views.py:56` redirect; `models.py:7-10` `StudentExtra` | — |
| FR-07 | Student sign-in | `/studentlogin` | `urls.py:36` `LoginView` | `studentlogin.html` |
| FR-08 | Admin sign-in | `/adminlogin` | `urls.py:35` `LoginView` | `adminlogin.html` |
| FR-09 | Role-based dashboard | `/afterlogin` | `settings.py:127` `LOGIN_REDIRECT_URL`; `urls.py:41`; `views.py:62-66` `is_admin`; `views.py:68-69` `is_student`; `views.py:70-75` `afterlogin_view` | `adminafterlogin.html`, `studentafterlogin.html` |
| FR-10 | Sign-out | `/logout` | `urls.py:40` `LogoutView` | `index.html` |
| FR-11 | Admin-only access | admin routes | `views.py:78-79, 91-92, 100-101, 116-117, 144-145` (`@login_required`, `@user_passes_test(is_admin)`) | — |
| FR-12 | Add book | `/addbook` | `urls.py:43`; `views.py:80-89` `addbook_view`; `forms.py:25-28` `BookForm` | `addbook.html`, `bookadded.html` |
| FR-13 | Book categories | `/addbook` | `models.py:23-29` `Book.catchoice`; `models.py:33` `category` | `addbook.html` |
| FR-14 | List books | `/viewbook` | `urls.py:44`; `views.py:93-95` `viewbook_view` | `viewbook.html` |
| FR-15 | Issue book | `/issuebook` | `urls.py:45`; `views.py:102-113` `issuebook_view`; `forms.py:29-32` `IssuedBookForm`; `models.py:12-13, 34-35` `__str__` | `issuebook.html`, `bookissued.html` |
| FR-16 | Issue date, expiry date, status | `/issuebook` | `models.py:38-39` `get_expiry`; `models.py:46-52` `IssuedBook` fields | — |
| FR-17 | List all issued books | `/viewissuedbook` | `urls.py:46`; `views.py:118-142` `viewissuedbook_view` | `viewissuedbook.html` |
| FR-18 | List students | `/viewstudent` | `urls.py:47`; `views.py:146-148` `viewstudent_view`; `models.py:14-16` `get_name` | `viewstudent.html` |
| FR-19 | Fine calculation | `/viewissuedbook`, `/viewissuedbookbystudent` | `views.py:125-131` and `views.py:167-173` (fine = (days − 15) × 10) | `viewissuedbook.html`, `viewissuedbookbystudent.html` (`{% if … == "Returned" %}`) |
| FR-20 | Student's own issued books | `/viewissuedbookbystudent` | `urls.py:48`; `views.py:151-177` `viewissuedbookbystudent` | `viewissuedbookbystudent.html` |
| FR-21 | Return book | `/returnbook/<id>/` | `urls.py:37`; `views.py:178-182` `returnbook` | `viewissuedbookbystudent.html` (*Return* button) |
| FR-22 | Django admin site | `/admin/` | `urls.py:25`; `admin.py:4-16` `BookAdmin`, `StudentExtraAdmin`, `IssuedBookAdmin` | Django built-in |
| FR-23 | Contact form fields | `/contactus` | `urls.py:51`; `forms.py:5-8` `ContactusForm` | `contactus.html` |
| FR-24 | Send feedback e-mail | `/contactus` | `views.py:186-196` `contactus_view` (`send_mail`, line 194); `settings.py:130-135` | `contactussuccess.html` |

## 7.2 Non-Functional Requirements

| ID | Summary | Implementing code or configuration (file:lines) |
|--------|----------------------|---------------------------------------------------------|
| NFR-01 | Hashed passwords | `views.py:47` `user.set_password(user.password)`; Django default password hashers |
| NFR-02 | CSRF protection | `settings.py:48` `CsrfViewMiddleware`; `{% csrf_token %}` in `addbook.html`, `issuebook.html`, `studentsignup.html`, `adminlogin.html`, `studentlogin.html`, `contactus.html` |
| NFR-03 | Session-based sign-in | `settings.py:46` `SessionMiddleware`; `settings.py:49` `AuthenticationMiddleware`; `settings.py:36, 38` |
| NFR-04 | Server-side access control | `views.py:62-69` `is_admin`, `is_student`; decorators at `views.py:78-79, 91-92, 100-101, 116-117, 144-145, 151` |
| NFR-05 | Clickjacking protection | `settings.py:51` `XFrameOptionsMiddleware` |
| NFR-06 | TLS for e-mail | `settings.py:130-133` (`EMAIL_USE_TLS = True`, `EMAIL_PORT = 587`) |
| NFR-07 | Responsive pages | viewport `<meta>` tag and Bootstrap 4.3.1 links in the templates; `navbar-toggler` in `navbar.html`, `navbaradmin.html`, `navbarstudent.html` |
| NFR-08 | Consistent layout and empty-state messages | `{% include "library/footer.html" %}` in the pages; `{% if %}…{% else %}` blocks in `viewbook.html`, `viewissuedbook.html`, `viewstudent.html`, `viewissuedbookbystudent.html` |
| NFR-09 | Selection from existing records | `forms.py:31-32` `ModelChoiceField` for `isbn2` and `enrollment2` |
| NFR-10 | Server-side validation | `models.py:9-10, 30-33, 43-52` field constraints; `forms.py:5-8`; `is_valid()` at `views.py:45, 86, 107, 190` |
| NFR-11 | Cascade delete | `models.py:8` `OneToOneField(User, on_delete=models.CASCADE)` |
| NFR-12 | MVT separation | `library/models.py`, `library/forms.py`, `library/views.py`, `librarymanagement/urls.py`, `templates/library/` |
| NFR-13 | Versioned schema | `library/migrations/0001_initial.py` to `0009_issuedbook_status.py` |
| NFR-14 | Portability | `requirements.txt`; `settings.py:78-83` SQLite; `manage.py` |
| NFR-15 | Server-side rendering | every view returns `render(...)` or a redirect; no API endpoints in `urls.py` |

**Coverage:** 24 functional and 15 non-functional requirements — 39 requirements, all traced to code (100 %). In the reverse direction, every active route in `urls.py` is covered by at least one requirement (see Appendix A).

# 8. Verification of the Requirements

## 8.1 Review Checklist

| Check | Result |
|--------------------------------------------------------------|--------|
| Every requirement has a unique identifier (FR-01…FR-24, NFR-01…NFR-15) | Passed |
| Every requirement is linked to at least one file and function or setting | Passed |
| Every line reference was re-opened in the source after the matrix was written | Passed |
| Every active URL route is covered by a requirement | Passed |
| Functions named in the brief but missing from the code are listed as absent, not as requirements | Passed (Section 2.7) |
| Each requirement states one behaviour and can be checked by a test | Passed |
| The requirements were validated by running the application | **Not done** — verification in this milestone is by code inspection only |

## 8.2 Differences Between Stated Behaviour and the Implementation

During the review, the following points were found where the code does not fully achieve the behaviour described by a requirement, or where the README and the code disagree. They are recorded so that the requirements stay honest and so that the later testing milestone can target them. No code was changed.

| No. | Related requirement | Observation in the code | Evidence |
|----|---------|-------------------------------------------------------------|----------------|
| 1 | FR-21, NFR-04 | `returnbook` has no `@login_required` and does not check that the issue record belongs to the requesting student; any visitor who knows a record number can mark it returned. The change is also made by a GET request. | `views.py:178-182` |
| 2 | FR-16, FR-19 | `issuedate` uses `auto_now=True`, so the date is overwritten with the current date every time the record is saved, including when it is returned. | `models.py:46` |
| 3 | FR-19 | The fine is calculated from the issue date plus a fixed 15 days, not from the stored `expirydate`; changing the expiry date in the admin site does not change the fine. | `views.py:125-131` |
| 4 | FR-05, FR-06 | When the registration form is invalid the view still redirects to the sign-in page without showing an error, so the visitor is not told that no account was created. | `views.py:45-56` |
| 5 | NFR-01 | Four password validators are configured, but the registration form does not call them, so weak passwords are accepted. | `settings.py:89-102`; `forms.py:15-18` |
| 6 | FR-09 | A signed-in user who is neither admin nor student gets no page from `afterlogin_view` (the function returns nothing). | `views.py:70-75` |
| 7 | FR-17 | Book and student are matched by ISBN and enrollment text; these values are not unique, and the loop pairs books and students by position, so duplicate ISBNs can produce wrong rows or an error. | `views.py:134-140`; `models.py:9, 31` |
| 8 | FR-20 | Any signed-in user can open the student's issued-book page; an admin, who has no student record, causes an error there. | `views.py:151-154` |
| 9 | FR-24 | The recipient address is written directly in the view, and the sender account and password are stored in `settings.py`; the README names a setting `EMAIL_RECEIVING_USER` that the code does not read. | `views.py:194`; `settings.py:134-135` |
| 10 | NFR-14 | `DEBUG = True`, an empty `ALLOWED_HOSTS` and a secret key stored in the repository make the configuration suitable for development only. | `settings.py:24-29` |
| 11 | — | The README lists "Anyone can be Admin" as a drawback; in the analysed revision the admin sign-up route is disabled, so this statement is out of date. | `urls.py:33` |
| 12 | NFR-12 | No automated tests exist; `library/tests.py` contains only the default placeholder. | `library/tests.py` |

# 9. Contribution Table

This milestone was completed individually. All work was done by **Sahar Kraiem** (`saharkraiem759-hash`).

| Task | Description of the contribution | Deliverable | Share | Status |
|-----------------|-------------------------------------------|------------------|------|-----------|
| Source code inspection | Read all Python files, templates and settings of the target repository at commit `228b9d4` | Notes used in Sections 2, 3 and 6 | 100 % | Completed |
| Functional requirements | Extracted and numbered FR-01 to FR-24 from routes, views, forms and templates | Section 4 | 100 % | Completed |
| Non-functional requirements | Extracted and numbered NFR-01 to NFR-15 from middleware, decorators, model constraints and settings | Section 5 | 100 % | Completed |
| SRS authoring | Wrote the document following the IEEE 830 structure selected in M1 | SRS (PDF and Markdown) | 100 % | Completed |
| Traceability matrix | Linked 39 requirements to files, functions and line numbers | Section 7 | 100 % | Completed |
| Review and verification | Re-checked every reference against the code; recorded absent functions and observed differences | Sections 2.7 and 8 | 100 % | Completed |
| Repository update | Prepared the Markdown version of the SRS for the documentation repository | `docs/srs.md` | 100 % | Completed |

# Appendix A — URL Map

| URL pattern (`urls.py` line) | Handler | Access | Requirements |
|--------------------------|-----------------------------|-----------------|-----------------|
| `admin/` (25) | Django admin site | Staff | FR-22 |
| `accounts/` (26) | `django.contrib.auth.urls` | Public | FR-07, FR-08 (built-in sign-in route) |
| `''` (27) | `home_view` | Public | FR-01 |
| `adminclick` (29) | `adminclick_view` | Public | FR-02 |
| `studentclick` (30) | `studentclick_view` | Public | FR-02 |
| `studentsignup` (34) | `studentsignup_view` | Public | FR-05, FR-06 |
| `adminlogin` (35) | `LoginView` | Public | FR-08 |
| `studentlogin` (36) | `LoginView` | Public | FR-07 |
| `returnbook/<int:id>/` (37) | `returnbook` | Not restricted in code | FR-21 |
| `logout` (40) | `LogoutView` | Public | FR-10 |
| `afterlogin` (41) | `afterlogin_view` | Signed-in | FR-09 |
| `addbook` (43) | `addbook_view` | Admin | FR-12, FR-13 |
| `viewbook` (44) | `viewbook_view` | Admin | FR-14 |
| `issuebook` (45) | `issuebook_view` | Admin | FR-15, FR-16 |
| `viewissuedbook` (46) | `viewissuedbook_view` | Admin | FR-17, FR-19 |
| `viewstudent` (47) | `viewstudent_view` | Admin | FR-18 |
| `viewissuedbookbystudent` (48) | `viewissuedbookbystudent` | Signed-in | FR-19, FR-20 |
| `aboutus` (50) | `aboutus_view` | Public | FR-04 |
| `contactus` (51) | `contactus_view` | Public | FR-23, FR-24 |
