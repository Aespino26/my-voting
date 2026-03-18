📄 SYSTEM SPECIFICATION DOCUMENT
🗳️ School E-Voting System
1. Project Title

School E-Voting System with User and Admin Dashboard

2. System Description

The School E-Voting System is a web-based platform designed to allow students to vote electronically during school elections. It ensures secure, fast, and accurate voting while giving administrators full control over election management.

3. Scope of the System

The system covers:

Student registration and login

Online voting process

Candidate management

Election monitoring and result generation

4. User Roles
4.1 Student (User)

Create account (Signup)

Login to system

View candidates

Cast vote

View voting status

4.2 Administrator (Admin)

Login to admin panel

Manage students and candidates

Control election (start/end)

View and generate results

5. Functional Requirements
5.1 Authentication Module
Signup

Input: Student ID, Name, Email, Password

Validate unique email/student ID

Store encrypted password

Login

Input: Email/Student ID and Password

Validate credentials

Redirect based on role (User/Admin)

5.2 User Dashboard

Display election status (Active/Closed)

Show list of candidates per position

Allow vote submission

Prevent multiple voting

Show voting confirmation

5.3 Admin Dashboard

View total users and votes

Manage students (Add/Edit/Delete)

Manage candidates (Add/Edit/Delete)

Start/End election

View real-time voting results

5.4 Voting Module

Each student can vote only once per position

Votes are recorded securely

System automatically counts votes

6. Non-Functional Requirements

Security: Password hashing, authentication, session control

Performance: Fast data processing

Usability: Simple and intuitive interface

Reliability: Accurate vote counting

Scalability: Supports multiple users simultaneously

7. Database Structure
Users Table

user_id (Primary Key)

student_id

name

email

password

role (admin/user)

status

Candidates Table

candidate_id (Primary Key)

name

position

partylist

Votes Table

vote_id (Primary Key)

user_id (Foreign Key)

candidate_id (Foreign Key)

timestamp

Election Table

election_id (Primary Key)

status (Active/Inactive)

start_date

end_date

8. System Workflow

User registers an account

User logs into the system

Admin activates election

User views candidates

User casts vote

Vote is saved in database

Admin monitors results

Admin ends election

9. Constraints

Only registered users can vote

Users can vote only once

Internet connection is required

Admin access is restricted

10. Tools and Technologies

Frontend: HTML, CSS, Bootstrap, JavaScript

Backend: PHP

Database: MySQL

Libraries: jQuery, DataTables, SweetAlert2