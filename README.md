# Classroom Management System (CRMS)

A full-stack web application for managing university classrooms, room reservations, teaching schedules, and users, developed as part of a collaborative academic project at the University of the Aegean in September 2023.

## Project Overview

The Classroom Management System (CRMS) is designed to simplify the management of shared academic resources through a centralized web interface.

The application supports multiple user roles, classroom availability management, room reservations, teaching schedules, and lesson rescheduling requests.

## Technologies Used

### Frontend

- HTML5
- CSS3
- JavaScript
- Bootstrap

### Backend

- PHP
- MySQL
- SQL
- Apache Web Server

## Key Features

- User authentication and session management
- Role-based access to application features
- Classroom management
- Room reservation management
- Teaching schedule management
- User management
- Classroom availability and capacity information
- Lesson rescheduling requests and approval management
- Bulk import of classrooms and reservations through CSV files
- Multilingual interface
- Dynamic frontend interactions

## User Roles

| Role | Responsibilities |
| --- | --- |
| Visitor | View classroom information and reservations |
| Teacher | Access teaching schedules and submit rescheduling requests |
| Booking Manager | Manage classrooms, reservations, teaching schedules, and rescheduling requests |
| User Manager | Manage system users |

## Database

The application uses a MySQL relational database to store and manage academic resources, users, reservations, and teaching information.

The database schema and sample data are included in `dbcrms.sql`.

Sample CSV files are also provided for demonstrating bulk data import.

## Project Structure

```text
classroom-management-system/
│
├── css/                         # Stylesheets
├── js/                          # JavaScript files
├── uploads/                     # Sample CSV files
├── index.php                    # Main entry point
├── index_booking_day.php        # Reservation overview
├── index_rooms.php              # Classroom overview
├── login.php                    # User authentication
├── logout.php                   # Session termination
├── database_connection.php      # Database connection
├── dbcrms.sql                   # Database schema and sample data
├── get_user_details.php         # User information retrieval
├── booking_manager*.php         # Booking management pages
├── teacher*.php                 # Teacher interface pages
├── user_manager.php             # User management
└── README.md                    # Project documentation
```

## Getting Started

### Requirements

- PHP
- MySQL
- Apache Web Server
- A local development environment such as XAMPP

### Installation

1. Clone or download the repository.
2. Place the project folder inside your local web server directory.
3. Start Apache and MySQL.
4. Create a MySQL database and import `dbcrms.sql`.
5. Configure the database connection in `database_connection.php` according to your local environment.
6. Access the application through your local web server.

## Team Project & Personal Contribution

This project was developed collaboratively by a two-member team as part of the Internet Programming course at the Department of Information and Communication Systems Engineering, University of the Aegean.

My role was **Frontend and Backend Developer**.

My contributions included:

- Designing and implementing the MySQL database schema.
- Developing API endpoints for data requests.
- Implementing server-side functionality for classroom, reservation, and teaching management.
- Designing user interfaces using HTML, CSS, and JavaScript.
- Integrating Bootstrap for frontend styling and layout.
- Implementing multilingual interface functionality.
- Developing client-side scripts for dynamic user interactions.

## Learning Outcomes

- Full-stack web application development
- Relational database design
- PHP and MySQL integration
- CRUD operations
- Role-based application architecture
- Frontend development and UI design
- Client-server communication
- Collaborative software development

## Academic Context

- **University:** University of the Aegean
- **Department:** Information and Communication Systems Engineering (ICSD)
- **Course:** Internet Programming
- **Year:** 2023
- **Project Type:** Academic Team Project

## Disclaimer

This application was developed for educational purposes and represents an academic prototype rather than a production-ready system.

The included database records and sample files are intended for demonstration and testing purposes.