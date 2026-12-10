# Kader Local System

A desktop application for managing a coding academy: students, courses, lessons, groups and weekly attendance. Built with Flask and SQLite and packaged as a Windows desktop app.

## Features

- **Students** - add, edit and remove students with their course enrollments
- **Courses** - create courses with weekly lessons
- **Groups** - organize students into groups per course
- **Attendance** - mark attendance per lesson and date, grouped by week
- **Filtering** - filter records by course, student, lesson or group
- **Offline** - runs locally with no internet connection

## Screenshots

### Dashboard
![Dashboard](Screenshots%201/dashboard.png)

### Students
![Students](Screenshots%201/students.png)
![Students list](Screenshots%201/students2.png)

### Courses
![Courses](Screenshots%201/courses.png)

### Groups
![Groups](Screenshots%201/groups.png)

### Attendance
![Attendance](Screenshots%201/attendance.png)

### Messages sent to parents
![Registration message](Screenshots%201/registration%20message.png)
![Attendance message](Screenshots%201/attendance%20message.png)

## Tech stack

Python, Flask, SQLite, Jinja2 templates, HTML/CSS, PyInstaller (desktop build)

## Running locally

```bash
git clone https://github.com/muhmdibrahim/Kader-Local-System.git
cd Kader-Local-System
pip install flask
python app.py
```

To build the desktop executable, use `desktop_launcher.py` with the `KaderAcademy.spec` PyInstaller spec file. The notes in `Steps Create Desktop for my Local System/` cover the build steps.

## Author

Muhammed Ibrahim - [LinkedIn](https://www.linkedin.com/in/hemaa-ai) - [Portfolio](https://muhammedibrahimportofolio.netlify.app/)
