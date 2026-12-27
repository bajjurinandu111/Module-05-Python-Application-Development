# Student Management API
## Project Overview
A Python-based Student Management API developed using FastAPI and SQLite. It supports creating, viewing, updating, and deleting student records.
## Technologies Used
- Python
- FastAPI
- SQLite
- Uvicorn
## Features
- Add Student
- View Students
- Update Student
- Delete Student
- HTTP Basic Authentication
- Password verification
- SQLite database storage
## Project Structure
- main.py – API application and CRUD operations
- schemas.py – Student data validation
- requirements.txt – Project dependencies
- students.db – SQLite database
- Learning_Notes.txt – Project notes
## Installation
1. Install Python.
2. Install dependencies:
```bash
py -m pip install -r requirements.txt
```
3. Start the application:
```bash
py -m uvicorn main:app --reload
```
4. Open API documentation:
http://127.0.0.1:8000/docs
## Database Schema
The Student database stores student records with student ID, name, and age.
## Conclusion
This project demonstrates REST API development, database integration, authentication, and CRUD operations using Python and FastAPI.