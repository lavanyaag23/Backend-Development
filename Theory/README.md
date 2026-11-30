# Backend Development — Theory & Implementations

This directory contains theory-class implementations, demonstrations, assignments, and practical examples completed as part of the **Backend Development** course.

The coursework covers backend fundamentals, server-side programming, web frameworks, database integration, RESTful API development, session management, Django, and Docker-based application deployment.

The repository is organized into individual task folders and assignments, covering concepts from introductory backend development to advanced API and database implementations.

---

## 📚 Topics Covered

### 1. Backend Fundamentals & Web Frameworks

The initial tasks introduce server-side development using JavaScript and Python-based frameworks.

| Task | Topic | Description |
|---|---|---|
| [Task 1](./Task1/) | Node.js and EJS | Express server creation, routing, and dynamic rendering using EJS templates. |
| [Task 2](./Task2/) | Flask | Introduction to Python Flask and backend application development. |
| [Task 3](./Task3/) | HTML | Basic web development and HTML implementation. |
| [Task 4](./Task4/) | FastAPI | Building backend APIs using FastAPI, including routing and request handling. |
| [Task 5](./Task5/) | Session Management | Understanding cookies, sessions, and state management in web applications. |

**Key concepts:**
- Client–server architecture
- Node.js and Express.js
- Flask and FastAPI fundamentals
- Server creation and routing
- HTTP request–response handling
- EJS template rendering
- Cookies and sessions
- REST-style endpoints

### 2. Browser Storage & Server-Side Rendering

These tasks explore browser-side data storage and dynamic server-rendered web applications.

| Task | Topic | Description |
|---|---|---|
| [Task 6](./Task6/TO-DO-App/) | To-Do Application | To-Do application using Local Storage and Session Storage. |
| [Task 7](./Task7/) | LocalStorage Demo | Demonstration of browser Local Storage functionality. |
| [Task 8](./Task8/ssr-python/) | Server-Side Rendering | Python-based server-side rendering using Flask and Jinja2 templates. |

**Key concepts:**
- Local Storage
- Session Storage
- Persistent and temporary browser data
- Server-side rendering (SSR)
- Jinja2 templates
- Dynamic HTML generation
- Frontend–backend interaction

### 3. Database Management & Backend Applications

These tasks introduce database integration, data management, and backend application development.

| Task | Topic | Description |
|---|---|---|
| [Task 9](./Task9/) | Student Management | Student management implementation using PostgreSQL. |
| [Task 10](./Task10/) | Class Implementation | Additional theory-class implementation and practical examples. |
| [Task 11](./Task11/) | Class Implementation | Additional theory-class implementation and practical examples. |

**Key concepts covered across database-related implementations:**
- Relational database concepts
- PostgreSQL integration
- Database operations
- Data storage and retrieval
- Backend application structure

### 4. Docker & Containerization

**[Task 12 – Docker Student API](./Task12/docker-student-api/fastapi-app/)**

This task demonstrates how a FastAPI backend application can be packaged and executed using Docker.

The Student API includes the following endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Root endpoint |
| GET | `/health` | Health check |
| GET | `/students` | Retrieve student information |

**Docker concepts demonstrated:**
- Writing a Dockerfile
- Using a Python base image
- Setting the working directory
- Installing dependencies
- Copying application files
- Exposing container ports
- Running FastAPI with Uvicorn
- Configuring `.dockerignore`
- Building Docker images
- Running applications inside containers

Project structure:

```text
Task12/
└── docker-student-api/
    └── fastapi-app/
        ├── Dockerfile
        ├── .dockerignore
        ├── requirements.txt
        └── main.py
```

---

## 📝 Assignments

### Assignment 2 — MongoDB and PostgreSQL

**[Open Assignment 2](./Assignment2/)**

This assignment explores database concepts and implementations using MongoDB and PostgreSQL.

Topics include:
- Relational databases
- NoSQL databases
- MongoDB
- PostgreSQL
- JSONB
- Database operations and data management

---

## 📂 Repository Structure

```text
Theory/
│
├── Assignment2/
│
├── Task1/
│
├── Task2/
│
├── Task3/
│
├── Task4/
│
├── Task5/
│
├── Task6/
│   └── TO-DO-App/
│
├── Task7/
│
├── Task8/
│   └── ssr-python/
│
├── Task9/
│
├── Task10/
│
├── Task11/
│
├── Task12/
│   └── docker-student-api/
│       └── fastapi-app/
│           ├── Dockerfile
│           ├── .dockerignore
│           ├── requirements.txt
│           └── main.py
│
├── package.json
├── package-lock.json
└── README.md
```

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| JavaScript | Backend programming |
| Python | Backend development and API implementation |
| Node.js | JavaScript runtime |
| Express.js | Web server and API development |
| EJS | Server-side template rendering |
| Flask | Python web framework |
| FastAPI | REST API development |
| Pydantic | Data validation and API schemas |
| Jinja2 | HTML template rendering |
| PostgreSQL | Relational database management |
| MongoDB | NoSQL document database |
| Local Storage | Browser-side persistent storage |
| Session Storage | Temporary browser-side storage |
| Docker | Application containerization |
| Uvicorn | ASGI server for FastAPI |
| Git & GitHub | Version control and repository management |
| Visual Studio Code | Development environment |

---

## 💡 Key Concepts Practiced

Throughout these theory implementations, the following concepts are explored:

- Client–server architecture
- Server-side programming
- HTTP methods and request–response handling
- Routing and endpoint development
- RESTful API fundamentals
- CRUD operations
- Path and query parameters
- Data validation
- Error handling and HTTP status codes
- Dynamic template rendering
- Cookies and session management
- Local Storage and Session Storage
- Relational and NoSQL databases
- PostgreSQL and MongoDB
- Backend application development
- Docker and containerization

---

## 🎯 Learning Progression

The tasks follow a progression from backend fundamentals to application deployment.

```text
Backend Fundamentals
        ↓
Node.js / Express / Flask / FastAPI
        ↓
Routing & Request–Response Handling
        ↓
Cookies, Sessions & Browser Storage
        ↓
Server-Side Rendering
        ↓
Database Management
        ↓
Backend API Development
        ↓
Docker & Containerization
```

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/lavanyaag23/Backend-Development.git
```

Navigate to the Theory directory:

```bash
cd Backend-Development/Theory
```

Open the required task folder and install its dependencies using the corresponding `package.json` or `requirements.txt`, wherever available.

Follow the instructions and configuration files inside the individual task directories to run each implementation.

---

## 📌 Purpose

This directory serves as a record of my theory-class learning, assignments, and hands-on implementations throughout the Backend Development course.

Each task focuses on understanding and applying backend concepts through practical coding examples, helping build a foundation in server-side programming, API development, database management, and modern application deployment.

---

**Author:** Lavanya Agrawal  
**Course:** Backend Development  
**Institution:** UPES, Dehradun

**GitHub:** [lavanyaag23](https://github.com/lavanyaag23)
