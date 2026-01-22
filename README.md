## Lab: Building a Persistent CRUD App with Express and PostgreSQL

### Lab Overview

In this lab, you will build a simple back-end application using **Node.js**, **Express**, and **PostgreSQL** that supports **persistent CRUD (Create, Read, Update, Delete)** operations. The goal is to connect an Express API to a PostgreSQL database and perform real database operations using SQL.

By the end of this lab, you will have a working REST API that can create, read, update, and delete records stored in a PostgreSQL database.

---

## Learning Objectives

By completing this lab, students will be able to:

* Set up an Express server connected to PostgreSQL
* Use environment variables for configuration
* Perform CRUD operations using SQL queries
* Structure routes and database logic cleanly
* Test API endpoints using Postman or curl

---

## Prerequisites

Students should already be familiar with:

* JavaScript fundamentals
* Node.js and npm
* Basic Express routing
* Basic SQL (SELECT, INSERT, UPDATE, DELETE)

---

## Scenario

You are building a simple **Task Manager API**. Each task has:

* `id` (integer, primary key)
* `title` (string)
* `completed` (boolean)

Tasks must be stored **persistently** in a PostgreSQL database.

---

## Step 1: Project Setup

1. Create a new project directory and initialize npm:

   ```bash
   mkdir express-pg-crud
   cd express-pg-crud
   npm init -y
   ```

2. Install dependencies:

   ```bash
   npm install express pg dotenv
   npm install --save-dev nodemon
   ```

3. Create the following file structure:

   ```
   express-pg-crud/
   ├── server.js
   ├── db.js
   ├── routes/
   │   └── tasks.js
   ├── .env
   └── package.json
   ```

---

## Step 2: Database Setup

1. Create a PostgreSQL database called `tasks_db`.

2. Create a `tasks` table:

   ```sql
   CREATE TABLE tasks (
     id SERIAL PRIMARY KEY,
     title TEXT NOT NULL,
     completed BOOLEAN DEFAULT false
   );
   ```

3. In `.env`, add your database credentials:

   ```env
   PORT=3000
   DATABASE_URL=postgresql://username:password@localhost:5432/tasks_db
   ```

---

## Step 3: Connect Express to PostgreSQL

1. In `db.js`, configure the PostgreSQL client using `pg`:

   * Use `Pool` from `pg`
   * Export the pool for reuse

2. In `server.js`:

   * Set up an Express app
   * Enable JSON parsing
   * Import and use the task routes
   * Start the server on the configured port

---

## Step 4: Implement CRUD Routes

Inside `routes/tasks.js`, implement the following endpoints:

### Create a Task

* **POST** `/tasks`
* Request body:

  ```json
  { "title": "Learn PostgreSQL" }
  ```

### Read All Tasks

* **GET** `/tasks`

### Read a Single Task

* **GET** `/tasks/:id`

### Update a Task

* **PUT** `/tasks/:id`
* Request body:

  ```json
  { "title": "Learn PostgreSQL", "completed": true }
  ```

### Delete a Task

* **DELETE** `/tasks/:id`

> 💡 Use parameterized queries (`$1`, `$2`, etc.) to prevent SQL injection.

---

## Step 5: Testing the API

Use **Postman** or **curl** to test all endpoints:

* Create multiple tasks
* Fetch all tasks
* Update a task’s completion status
* Delete a task and confirm it is removed

Verify that data persists after restarting the server.

---

## Deliverables

Students should submit:

* GitHub repository or ZIP containing the project
* Confirmation that all CRUD operations work

## Key Takeaways

* Express can be connected to a real database for persistence
* PostgreSQL enables reliable data storage using SQL
* CRUD operations form the foundation of most back-end systems
