KSHS School Management System

A Django-based school management system built for KSHS, a TDA-established institution in Mekelle, Ethiopia. This system streamlines administrative tasks with a modern, scalable interface, featuring student management, attendance tracking, grade management, and face recognition.

Live Demo: https://share.google/wSjqbfMjVVpJy0C3f

Key Features

Student Management
- Register and manage student profiles
- Track attendance with optional face recognition
- View academic history and performance

Teacher Management
- Manage teacher profiles and assignments
- Schedule classes and track workloads

Grade Management
- Record and calculate grades automatically
- Generate report cards and transcripts

Attendance Tracking
- Digital attendance with timestamps
- Face recognition integration for verification

Dashboard Analytics
- Real-time statistics dashboard
- Total Students: 5 (and growing)
- Total Teachers: 4
- Today's Attendance: 0.0%
- Active Classes: 0
- Recent activity feed showing enrollments, attendance submissions, grade updates, and report generation

Administrative Tools
- User authentication and role-based access
- Automated reporting and data export
- Modern, responsive admin dashboard

Tech Stack

Backend: Python, Django
Frontend: HTML, CSS, JavaScript
Database: SQLite (development) / PostgreSQL (production)
Libraries: OpenCV for face recognition, Django REST Framework
Deployment: Replit / PythonAnywhere

Project Structure

KSHS-School-Management/
├── manage.py
├── requirements.txt
├── school/                 # Main application
│   ├── models.py           # Student, Teacher, Grade, Attendance models
│   ├── views.py            # View logic
│   ├── admin.py            # Admin interface customization
│   └── urls.py             # URL routing
├── templates/              # HTML templates
└── static/                 # CSS, JavaScript, images

Installation and Setup

1. Clone the repository:
   git clone https://github.com/Alpha-Omega-eth/KSHSSchoolAdmin.git

2. Navigate to the project directory:
   cd KSHSSchoolAdmin

3. Install dependencies:
   pip install -r requirements.txt

4. Run migrations:
   python manage.py migrate

5. Create a superuser:
   python manage.py createsuperuser

6. Run the development server:
   python manage.py runserver

7. Access the admin panel at:
   http://127.0.0.1:8000/admin

Recent Activity (from live dashboard)

- New student enrolled: Meron Assefa - Grade 9A (2 hours ago)
- Attendance submitted: Grade 10B - Ms. Tigist (4 hours ago)
- Grades updated: Mathematics - Grade 11 (5 hours ago)
- Report generated: Monthly Attendance Report (1 day ago)

Future Improvements

- Mobile-responsive interface
- Parent/guardian portal
- Fee management and payment tracking
- Advanced analytics dashboard
- Integration with messaging platforms

Contributing

This is a personal project for KSHS. Suggestions and feedback are welcome. Feel free to open an issue or submit a pull request.

License

This project is for educational and institutional use.

Connect with Me

LinkedIn: Alpha Omega
GitHub: Alpha-Omega-eth
Live Demo: https://share.google/wSjqbfMjVVpJy0C3f

Built to simplify school administration and improve educational outcomes.