# HILLSIDE-SECONDARY-SCHOOL-KYANDULI-
Use this website care ully 
{
  "name": "hillside-school-mvp",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mysql2": "^3.6.0",
    "bcrypt": "^5.1.0",
    "express-session": "^1.17.3",
    "body-parser": "^1.20.2"
  }
}
const mysql = require('mysql2');

// Database connection
const db = mysql.createConnection({
  host: 'localhost',  // Update with your MySQL host
  user: 'root',       // Update with your username
  password: 'password', // Update with your password
  database: 'hillside_school'
});

db.connect((err) => {
  if (err) throw err;
  console.log('Connected to MySQL');
});

// Schema (run this once to set up tables)
const schema = `
CREATE TABLE IF NOT EXISTS users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  role ENUM('admin', 'teacher', 'student', 'parent') NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  class_id INT,
  admission_number VARCHAR(20) UNIQUE NOT NULL,
  gender ENUM('Male', 'Female') NOT NULL,
  user_id INT,  -- Links to users table for login
  active BOOLEAN DEFAULT TRUE,
  FOREIGN KEY (class_id) REFERENCES classes(id)
);

CREATE TABLE IF NOT EXISTS teachers (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  user_id INT,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE IF NOT EXISTS classes (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,  -- e.g., "Form 1A"
  stream VARCHAR(50)
);

CREATE TABLE IF NOT EXISTS subjects (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL
);

CREATE TABLE IF NOT EXISTS class_subjects (
  id INT AUTO_INCREMENT PRIMARY KEY,
  class_id INT,
  subject_id INT,
  teacher_id INT,
  FOREIGN KEY (class_id) REFERENCES classes(id),
  FOREIGN KEY (subject_id) REFERENCES subjects(id),
  FOREIGN KEY (teacher_id) REFERENCES teachers(id)
);

CREATE TABLE IF NOT EXISTS marks (
  id INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT,
  subject_id INT,
  marks INT NOT NULL,
  grade CHAR(1) GENERATED ALWAYS AS (
    CASE
      WHEN marks >= 80 THEN 'A'
      WHEN marks >= 70 THEN 'B'
      WHEN marks >= 60 THEN 'C'
      WHEN marks >= 50 THEN 'D'
      ELSE 'F'
    END
  ) STORED,
  term VARCHAR(20) NOT NULL,  -- e.g., "Term 1"
  FOREIGN KEY (student_id) REFERENCES students(id),
  FOREIGN KEY (subject_id) REFERENCES subjects(id)
);

CREATE TABLE IF NOT EXISTS attendance (
  id INT AUTO_INCREMENT PRIMARY KEY,
  student_id INT,
  date DATE NOT NULL,
  status ENUM('Present', 'Absent') NOT NULL,
  FOREIGN KEY (student_id) REFERENCES students(id)
);

-- Insert default admin user
INSERT IGNORE INTO users (username, password, role) VALUES ('admin', '$2b$10$examplehashedpassword', 'admin');  -- Hash 'admin123' with bcrypt
`;

db.query(schema, (err) => {
  if (err) throw err;
  console.log('Database schema initialized');
});

module.exports = db;
const express = require('express');
const session = require('express-session');
const bodyParser = require('body-parser');
const path = require('path');
const db = require('./db');
const authRoutes = require('./routes/auth');
const adminRoutes = require('./routes/admin');
const teacherRoutes = require('./routes/teacher');
const studentRoutes = require('./routes/student');

const app = express();
const PORT = 3000;

// Middleware
app.use(bodyParser.urlencoded({ extended: true }));
app.use(bodyParser.json());
app.use(session({
  secret: 'hillside-secret-key',  // Change in production
  resave: false,
  saveUninitialized: false,
  cookie: { maxAge: 3600000 }  // 1 hour
}));
app.use(express.static(path.join(__dirname, 'public')));

// Routes
app.use('/auth', authRoutes);
app.use('/admin', adminRoutes);
app.use('/teacher', teacherRoutes);
app.use('/student', studentRoutes);

// Serve HTML pages
app.get('/', (req, res) => res.sendFile(path.join(__dirname, 'views/login.html')));
app.get('/admin-dashboard', (req, res) => res.sendFile(path.join(__dirname, 'views/admin-dashboard.html')));
app.get('/teacher-dashboard', (req, res) => res.sendFile(path.join(__dirname, 'views/teacher-dashboard.html')));
app.get('/student-dashboard', (req, res) => res.sendFile(path.join(__dirname, 'views/student-dashboard.html')));
app.get('/parent-dashboard', (req, res) => res.sendFile(path.join(__dirname, 'views/parent-dashboard.html')));
// Add other routes as needed...

app.listen(PORT, () => console.log(`Server running on http://localhost:${PORT}`));
const express = require('express');
const bcrypt = require('bcrypt');
const db = require('../db');
const router = express.Router();

// Login
router.post('/login', (req, res) => {
  const { username, password } = req.body;
  db.query('SELECT * FROM users WHERE username = ?', [username], (err, results) => {
    if (err || results.length === 0) return res.status(401).send('Invalid credentials');
    bcrypt.compare(password, results[0].password, (err, match) => {
      if (match) {
        req.session.user = { id: results[0].id, role: results[0].role };
        res.redirect(`/${results[0].role}-dashboard`);
      } else {
        res.status(401).send('Invalid credentials');
      }
    });
  });
});

// Logout
router.get('/logout', (req, res) => {
  req.session.destroy();
  res.redirect('/');
});

module.exports = router;
const express = require('express');
const db = require('../db');
const router = express.Router();

// Middleware to check admin role
router.use((req, res, next) => {
  if (!req.session.user || req.session.user.role !== 'admin') return res.status(403).send('Access denied');
  next();
});

// Get dashboard data
router.get('/dashboard', (req, res) => {
  db.query('SELECT COUNT(*) AS total_students FROM students WHERE active = 1', (err, students) => {
    db.query('SELECT COUNT(*) AS total_teachers FROM teachers', (err, teachers) => {
      db.query('SELECT COUNT(*) AS total_classes FROM classes', (err, classes) => {
        res.json({ students: students[0].total_students, teachers: teachers[0].total_teachers, classes: classes[0].total_classes });
      });
    });
  });
});

// Manage students (CRUD)
router.get('/students', (req, res) => {
  db.query('SELECT s.*, c.name AS class_name FROM students s LEFT JOIN classes c ON s.class_id = c.id WHERE s.active = 1', (err, results) => {
    res.json(results);
  });
});

router.post('/students', (req, res) => {
  const { name, class_id, admission_number, gender } = req.body;
  db.query('INSERT INTO students (name, class_id, admission_number, gender) VALUES (?, ?, ?, ?)', [name, class_id, admission_number, gender], (err) => {
    if (err) return res.status(500).send('Error');
    res.send('Student added');
  });
});

// Similar for teachers, classes, subjects (add edit/deactivate logic as needed)

module.exports = router;
const express = require('express');
const db = require('../db');
const router = express.Router();

// Middleware to check teacher role
router.use((req, res, next) => {
  if (!req.session.user || req.session.user.role !== 'teacher') return res.status(403).send('Access denied');
  next();
});

// Enter marks
router.post('/marks', (req, res) => {
  const { student_id, subject_id, marks, term } = req.body;
  db.query('INSERT INTO marks (student_id, subject_id, marks, term) VALUES (?, ?, ?, ?)', [student_id, subject_id, marks, term], (err) => {
    if (err) return res.status(500).send('Error');
    res.send('Marks entered');
  });
});

// Enter attendance
router.post('/attendance', (req, res) => {
  const { student_id, date, status } = req.body;
  db.query('INSERT INTO attendance (student_id, date, status) VALUES (?, ?, ?)', [student_id, date, status], (err) => {
    if (err) return res.status(500).send('Error');
    res.send('Attendance recorded');
  });
});

module.exports = router;const express = require('express');
const db = require('../db');
const router = express.Router();

// Middleware to check student/parent role
router.use((req, res, next) => {
  if (!req.session.user || !['student', 'parent'].includes(req.session.user.role)) return res.status(403).send('Access denied');
  next();
});

// View reports
router.get('/reports/:student_id', (req, res) => {
  const studentId = req.params.student_id;
  db.query('SELECT m.*, s.name AS subject_name FROM marks m JOIN subjects s ON m.subject_id = s.id WHERE m.student_id = ?', [studentId], (err, results) => {
    res.json(results);
  });
});

// View attendance
router.get('/attendance/:student_id', (req, res) => {
  const studentId = req.params.student_id;
  db.query('SELECT * FROM attendance WHERE student_id = ? ORDER BY date DESC', [studentId], (err, results) => {
    res.json(results);
  });
});

module.exports = router;
/* Mobile-first responsive design */
body { font-family: Arial, sans-serif; margin: 0; padding: 0; background: #f4f4f4; }
.container { max-width: 1200px; margin: 0 auto; padding: 20px; }
header { background: #007bff; color: white; padding: 10px; text-align: center; }
nav { display: flex; flex-wrap: wrap; justify-content: space-around; background: #333; color: white; padding: 10px; }
nav a { color: white; text-decoration: none; padding: 5px; }
form { display: flex; flex-direction: column; max-width: 400px; margin: 20px auto; }
input, select, button { margin: 10px 0; padding: 10px; }
table { width: 100%; border-collapse: collapse; margin: 20px 0; }
th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
@media (max-width: 768px) { nav { flex-direction: column; } table { font-size: 14px; } }<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Hillside Secondary School - Login</title>
  <link rel="stylesheet" href="/css/style.css">
</head>
<body>
  <header><h1>Hillside Secondary School - Kyanduli</h1></header>
  <div class="container">
    <form action="/auth/login" method="POST">
      <input type="text" name="username" placeholder="Username" required>
      <input type="password" name="password" placeholder="Password" required>
      <button type="submit">Login</button>
    </form>
  </div>
  <script src="/js/app.js"></script>
</body>
</html>
# Hillside Secondary School MVP

## Overview
This is a simple web-based school management system for Hillside Secondary School - Kyanduli. It includes authentication, student/teacher management, academic records, and attendance tracking.

## Features
- Role-based access for Admin, Teachers, Students, and Parents.
- Admin: Manage students, teachers, classes, subjects.
- Teachers: Enter marks and attendance.
- Students/Parents: View reports and attendance.

## Setup
1. Install Node.js and MySQL.
2. Run `npm install`.
3. Set up database as per db.js.
4. Run `node server.js`.

## Usage
- Login with default credentials.
- Navigate dashboards based on role.

## Future Enhancements
- Add online payments, SMS, e-learning.
- Improve UI with React.
- Add biometric attendance.

## Security Notes
- Use HTTPS in production.
- Regularly update dependencies.
- Monitor for vulnerable
