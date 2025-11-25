# CourseHub — Smart University Course Registration System (SCRS)

CourseHub is a smart, role-based university course registration system built using Python Flask and structured following the MVC (Model–View–Controller) architecture. The system streamlines academic processes such as course registration, schedule viewing, assignment management, announcements, grading, and full administrative control. It is designed for scalability, clean code separation, and maintainability while following professional software engineering principles.

---

## 🚀 Key Features

### 🎓 Students
- Register and drop courses
- View weekly schedule
- Track grades
- Submit assignments
- View course announcements

### 👨‍🏫 Instructors
- Create and post assignments
- Grade student submissions
- Post announcements
- Manage course content and TA permissions

### 🧑‍💻 Teaching Assistants
- Grade assignments
- Post announcements (with instructor approval)
- Assist with course management

### 🛠️ Administrators
- Add/remove users (students, instructors, TAs)
- Create and remove courses
- Assign instructors and TAs
- Manage course capacity and scheduling
- Control user roles and system privileges

---

## 🧩 System Architecture (MVC)

CourseHub is implemented as a Monolithic Flask Application built on the MVC structure.

### **Model Layer**
Includes classes:
- User, Student, Instructor, TA, Admin
- Course
- Registration

Handles:
- Seat availability
- Schedule conflict checking
- Role-based permissions

### **View Layer**
Built using:
- HTML
- CSS / Bootstrap
- Jinja2 templates

Includes:
- Login page
- Student dashboard
- Instructor dashboard
- Admin panel
- Assignment and announcement pages

### **Controller Layer**
Responsible for:
- Routing and request handling
- Authentication and role direction
- Connecting models with views for each action

---

## 🗄️ Database Schema

CourseHub uses a relational SQL database with the following tables:

- users  
- roles  
- courses  
- registrations  
- assignments  
- submissions  
- announcements  
- ta_assignments  

The schema follows the ERD and structure defined in the design document.

---

## 🖼️ Design Documentation

Included design materials:
- Data Model & ERD  
- Class Diagram  
- Sequence Diagrams  
- Wireframes  
- Data Dictionary  
- MVC mapping  

Available in:  
`docs/DesignDocument.pdf`

---

## 📁 Project Structure

