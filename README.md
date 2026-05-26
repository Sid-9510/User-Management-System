# User Management System

A web-based CRUD (Create, Read, Update, Delete) application developed using Java, JSP, Servlets, JDBC, and MySQL following the MVC architecture.

---

## 🚀 Features

- Add new users
- View user list
- Update user details
- Delete users
- MySQL database integration
- MVC architecture implementation

---

## 🛠️ Technologies Used

- Java
- JSP
- Servlets
- JDBC
- MySQL
- Apache Tomcat
- Eclipse IDE

---

## 📂 Project Structure

```text
src/main/java
├── dao
├── model
└── web

src/main/webapp
├── WEB-INF
├── user-form.jsp
└── user-list.jsp
```

---

## 🗄️ Database Schema

```sql
CREATE DATABASE demo;

CREATE TABLE users (
    id INT NOT NULL AUTO_INCREMENT,
    name VARCHAR(45),
    email VARCHAR(45),
    country VARCHAR(45),
    PRIMARY KEY (id)
);
```

---

## ▶️ How to Run

1. Clone the repository

```bash
git clone https://github.com/Sid-9510/User-Management-System.git
```

2. Import project into Eclipse

3. Configure MySQL database credentials in:

```java
UserDAO.java
```

4. Configure Apache Tomcat Server

5. Run the project

---

## 📸 Screenshots

### User List Page
<img width="1353" height="593" alt="user-list" src="https://github.com/user-attachments/assets/94f9cc0f-ea91-4862-b23f-6882b1dc1596" />


### Add User Page
<img width="1356" height="609" alt="add-user" src="https://github.com/user-attachments/assets/ef49805f-31de-459a-b61b-2d1a364e9d64" />


### Edit User Page
<img width="1353" height="607" alt="edit-user" src="https://github.com/user-attachments/assets/873d7037-eb7f-4672-aaa5-0901b69281cc" />


---

## 📚 Learning Outcomes

- Java Web Development
- JDBC Connectivity
- CRUD Operations
- MVC Architecture
- Git & GitHub

---

## 👨‍💻 Author

**Siddharth Chudasama**

MCA Student | Java Backend Developer

GitHub: :contentReference[oaicite:0]{index=0}
