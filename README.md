# To-DoApplication
TO-DO Application is a simple yet efficient task management system that allows user to create ,read,update and delete daily tasks.
Project Overview

The To-Do Application is a simple web-based task management system that allows users to add, update, delete, and view their daily tasks.
It’s built using Java Servlets, JSP, and JDBC, connected to a MySQL database.

This project demonstrates CRUD operations (Create, Read, Update, Delete) and follows the MVC architecture, where:

Servlets act as controllers,

JSP pages handle the view layer, and

JDBC manages the data in the database.


🔹 Objectives

To create a dynamic Java web application using Servlets and JSP.

To understand database connectivity using JDBC.

To perform CRUD operations efficiently.

To manage user tasks in an organized and interactive way.



🔹 Modules / Components

1. User Module

User registration and login using email and password.

Each user has their own To-Do list.



2. Task Module

Add a new task with title, description, and deadline.

Update existing tasks.

Delete completed tasks.

View list of all tasks for the logged-in user.



3. Database (MySQL)

Stores user and task information in tables like:

users(user_id, name, email, password)

tasks(task_id, user_id, title, description, due_date, status)



🔹 How It Works

1. The user opens the login page (login.jsp) and logs in.


2. The Servlet authenticates the user via JDBC connection to the MySQL database.


3. On successful login, the user is redirected to the dashboard.jsp, showing all tasks.


4. The user can:

Add a new task → data inserted into tasks table.

Edit or delete existing tasks.



5. The Servlets handle all requests and responses, updating the database as needed.



🔹 Tech Stack

Layer	Technologies Used

Frontend (View)	HTML, CSS, JSP
Backend (Controller)	Java Servlets
Database (Model)	MySQL (via JDBC)
Server	Apache Tomcat
IDE	Eclipse / IntelliJ IDEA



🔹 Key Concepts Used

MVC Architecture

JDBC (Java Database Connectivity)

Session Management

CRUD Operations

Form Handling and Validation

Dynamic Web Pages (JSP + Servlet)
