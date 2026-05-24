# 🛒 MarketPlace – Project Marketplace Platform (Java + Servlet + JSP + MySQL)

MarketPlace is a full-stack Java web application that enables users to browse, manage, and acquire software projects through a scalable and user-friendly digital platform. The system is designed to simulate a real-world project marketplace with structured project listings, user management, and a clean modular architecture.

## 🚀 Features
- 👤 User Registration & Login
- 📁 Project Listing & Categorization
- 🔍 Search and Filter Projects
- 📄 Project Details View
- 🛠 Admin Project Management (Add, Edit, Delete Projects)
- 🗄 MySQL Database Integration using JDBC
- 🔐 Secure Session Management
- 📱 Responsive UI using Bootstrap
- 🧩 Modular MVC-based Architecture

## 🧰 Tech Stack

### Frontend
- JSP
- HTML5
- CSS3
- Bootstrap

### Backend
- Java
- Servlets
- JDBC

### Database
- MySQL

### Server
- Apache Tomcat

## 📂 Project Structure
```
MarketPlace/
│
├── src/
│   ├── com.marketplace.controller
│   │   ├── LoginServlet.java
│   │   ├── RegisterServlet.java
│   │   ├── ProjectServlet.java
│   │   └── AdminServlet.java
│   │
│   ├── com.marketplace.dao
│   │   ├── UserDAO.java
│   │   ├── ProjectDAO.java
│   │   └── DBConnection.java
│   │
│   └── com.marketplace.model
│       ├── User.java
│       └── Project.java
│
├── WebContent/
│   ├── css/
│   ├── js/
│   ├── images/
│   │
│   ├── login.jsp
│   ├── register.jsp
│   ├── dashboard.jsp
│   ├── projects.jsp
│   ├── project-details.jsp
│   └── admin.jsp
│
└── README.md
```

## ⚙️ Setup & Installation

### Prerequisites
- Java JDK 8 or above
- Apache Tomcat 9+
- MySQL Server
- IDE (Eclipse / IntelliJ / NetBeans)

## 🧪 Sample Test Flow
- Register a new user
- Login
- Browse projects
- View project details
- Admin can add/edit/delete projects

## 🎯 Project Goals
- Demonstrate full-stack Java web development
- Apply MVC architecture
- Practice JDBC and MySQL integration
- Build real-world scalable web systems
- Improve backend and frontend coordination

## 🛠 Future Enhancements
- Role-based access control
- REST API integration
- Pagination and advanced search
- Project reviews & ratings
- Microservices architecture
- Cloud deployment

## 👨‍💻 Author
Prathamesh Pawar  
Java Full Stack Developer
