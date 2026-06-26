Secure Login System
Overview

The Secure Login System is a web-based authentication application that provides a secure way for users to register, log in, and manage their accounts. It implements modern security practices such as password hashing, input validation, session management, and SQL injection protection to safeguard user credentials and reduce the risk of unauthorized access.

An optional Two-Factor Authentication (2FA) feature can be added to further strengthen account security.

Features
User Authentication
User registration with unique username/email
Secure user login
Password hashing using bcrypt or Argon2
Logout functionality
Session-based authentication
Security Features
Password hashing (bcrypt/Argon2)
Input validation and sanitization
Protection against SQL Injection using parameterized queries or ORM
Password strength validation
Secure session management
CSRF protection (framework dependent)
Secure cookie configuration (optional)
Optional Features
Two-Factor Authentication (2FA) using OTP
Remember Me functionality
Password reset via email
Email verification
Account lockout after multiple failed login attempts
Login activity history
Project Structure
Secure-Login-System/
│
├── app.py                  # Main application
├── config.py               # Application configuration
├── database.py             # Database connection
├── models.py               # User model
├── auth.py                 # Authentication routes
├── validators.py           # Input validation
├── utils.py                # Helper functions
├── templates/
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   └── profile.html
├── static/
│   ├── css/
│   ├── js/
│   └── images/
├── requirements.txt
├── README.md
└── instance/
    └── database.db
Authentication Workflow
User Registration
        │
        ▼
Validate User Input
        │
        ▼
Hash Password (bcrypt/Argon2)
        │
        ▼
Store User in Database
        │
        ▼
User Login
        │
        ▼
Verify Password Hash
        │
        ▼
(Optional) Verify 2FA Code
        │
        ▼
Create Secure Session
        │
        ▼
Access Protected Dashboard
        │
        ▼
Logout and Destroy Session
Technologies Used
Python 3.x
Flask
SQLite / MySQL / PostgreSQL
SQLAlchemy (ORM)
bcrypt or Argon2
Flask-Login
WTForms
HTML5
CSS3
Bootstrap
JavaScript
Installation

Clone the repository:

git clone https://github.com/yourusername/secure-login-system.git

Navigate to the project folder:

cd secure-login-system

Install dependencies:

pip install -r requirements.txt

Run the application:

python app.py

Open your browser and visit:

http://127.0.0.1:5000
Database Schema
Users Table
Field	Type
id	Integer
username	String
email	String
password_hash	String
created_at	DateTime
last_login	DateTime

Note: Passwords are never stored in plain text. Only securely hashed passwords are saved.

Security Features Explained
Password Hashing
Passwords are hashed using bcrypt or Argon2 before being stored.
Plain-text passwords are never saved in the database.
SQL Injection Protection
Uses parameterized SQL queries or an ORM (SQLAlchemy).
Prevents malicious SQL code from manipulating the database.
Input Validation
Validates usernames, emails, and passwords.
Sanitizes user input to reduce security risks.
Session Management
Creates secure sessions after successful login.
Ends sessions upon logout.
Restricts access to authenticated users only.
Optional Two-Factor Authentication (2FA)
Generates a one-time password (OTP).
Requires OTP verification after password authentication.
Adds an additional layer of security.
Example Workflow
Registration

Input:

Username: john123
Email: john@example.com
Password: MySecure@123

Output:

Registration Successful
Login

Input:

Username: john123
Password: MySecure@123

Output:

Login Successful

Redirecting to Dashboard...
Invalid Login

Output:

Invalid username or password.
Security Best Practices
Use strong passwords with at least 12 characters.
Hash passwords using bcrypt or Argon2.
Never store passwords in plain text.
Validate and sanitize all user input.
Use parameterized queries or an ORM to prevent SQL injection.
Enable HTTPS in production.
Configure secure session cookies.
Implement account lockout after repeated failed login attempts.
Add Two-Factor Authentication (2FA) for enhanced security.
Learning Outcomes

By completing this project, you will learn:

User authentication fundamentals
Password hashing with bcrypt or Argon2
Secure password storage
Session management
SQL injection prevention
Input validation techniques
Web application security best practices
Authentication workflow design
Secure database interactions
Future Enhancements
Google Authenticator integration
Email verification
Password reset using secure email links
OAuth login (Google, GitHub, Microsoft)
JWT-based authentication
Multi-factor authentication (MFA)
Role-based access control (Admin/User)
Login notifications
Audit logs for authentication events
Contributing

Contributions are welcome!

Fork the repository.
Create a feature branch.
Commit your changes.
Push the branch.
Open a Pull Request.
License

This project is licensed under the MIT License.

Author

Your Name

GitHub: https://github.com/yourusername

Email: your.email@example.com

Expected Outcome

The Secure Login System provides a secure and reliable authentication mechanism by implementing password hashing, input validation, SQL injection protection, and session management. With optional Two-Factor Authentication (2FA), the system offers an additional layer of protection against unauthorized access while demonstrating essential web application security practices.
