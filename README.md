# QnA_Project

A Django-based Question and Answer web application that allows users to register, log in, take tests, and view results. Includes an admin dashboard for managing questions and test submissions.

## Features
- User registration and authentication
- Take multiple-choice tests
- Admin dashboard for managing questions and users
- Track test submissions and results

## Project Structure
- `QnA_Project/` - Django project settings and configuration
- `qa/` - Main app containing models, views, templates, and static files
- `db.sqlite3` - SQLite database file
- `manage.py` - Django management script

## Setup Instructions
1. **Clone the repository**
2. **Install dependencies** (Python 3.x and Django required):
   ```bash
   pip install django
   ```
3. **Apply migrations:**
   ```bash
   python manage.py migrate
   ```
4. **Create a superuser (admin):**
   ```bash
   python manage.py createsuperuser
   ```
5. **Run the development server:**
   ```bash
   python manage.py runserver
   ```
6. **Access the app:**
   - User site: http://127.0.0.1:8000/
   - Admin site: http://127.0.0.1:8000/admin/

## Folder Details
- `qa/models.py` - Database models for questions, answers, and test submissions
- `qa/views.py` - View logic for user and admin actions
- `qa/templates/` - HTML templates for frontend
- `qa/static/` - Static files (CSS, JS, images)

## License
This project is for educational purposes.
