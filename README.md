# RevHire – Job Portal Web Application

## 📌 Project Overview

**RevHire** is a full-stack monolithic web application that connects **job seekers and employers** on a single platform.
The system allows job seekers to create professional profiles, build and upload resumes, search for jobs using filters, and apply for opportunities. Employers can post job openings, manage applications, and shortlist or reject candidates.

The application is built using **Spring Boot**, **Thymeleaf**, and **MySQL**, following a layered architecture with Controllers, Services, and Repositories.

---

# 🚀 Features

## 👤 Job Seeker Features

* User registration and login
* Create and manage profile
* Build structured textual resume:

  * Objective
  * Education
  * Experience
  * Skills
  * Projects
  * Certifications
* Upload formatted resume (PDF / DOCX – max 2MB)
* Advanced job search filters:

  * Job role
  * Location
  * Experience
  * Salary range
  * Company name
  * Job type
* One-click job application
* Track application status
* Withdraw applications
* Save jobs to favourites
* Receive notifications for updates
* View detailed job descriptions

---

## 🏢 Employer Features

* Employer registration with company details
* Employer login
* Create job postings
* Manage job listings
* Edit / close / reopen jobs
* View applicants
* Shortlist or reject candidates
* Filter applicants by:

  * Skills
  * Experience
  * Education
* Add internal notes to applications
* Employer dashboard with statistics

---

# 🛠️ Technology Stack

| Layer           | Technology                      |
| --------------- | ------------------------------- |
| Backend         | Java                            |
| Framework       | Spring Boot                     |
| Frontend        | HTML, CSS, Bootstrap, Thymeleaf |
| Database        | MySQL                           |
| ORM             | Spring Data JPA                 |
| Build Tool      | Maven                           |
| Logging         | Log4J / SLF4J                   |
| Testing         | JUnit4                          |
| Version Control | Git                             |

---

# 🏗️ Application Architecture

The project follows a **layered architecture pattern**.

Client (Browser)
↓
Controller Layer (Spring MVC)
↓
Service Layer (Business Logic)
↓
Repository Layer (Spring Data JPA)
↓
MySQL Database

---

# 📂 Project Structure

```
revhire
│
├── pom.xml
├── README.md
├── ERD Diagram
├── Architecture Diagram
│
└── src
    └── main
        ├── java
        │   └── com.revhire
        │       ├── controller
        │       ├── service
        │       ├── repository
        │       ├── entity
        │       └── dto
        │
        └── resources
            ├── templates
            ├── static
            └── application.properties
```

---

# 🗄️ Database Design

Main database tables:

* users
* employers
* jobs
* applications
* resumes
* education
* experience
* certifications
* saved_jobs
* notifications

The database design is represented using an **Entity Relationship Diagram (ERD)** included in the repository.

---

# ⚙️ Installation and Setup

## 1️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/revhire.git
cd revhire
```

---

## 2️⃣ Create Database

```sql
CREATE DATABASE revhire_db;
```

---

## 3️⃣ Configure Database

Update `application.properties`:

```
spring.datasource.url=jdbc:mysql://localhost:3306/revhire_db
spring.datasource.username=root
spring.datasource.password=yourpassword
```

---

## 4️⃣ Build the Project

```
mvn clean install
```

---

## 5️⃣ Run the Application

```
mvn spring-boot:run
```

Application runs at:

```
http://localhost:8080
```

---

# 🧪 Testing

Unit testing is implemented using **JUnit4**.

Testing artifacts include:

* Test cases
* Test scenarios
* Expected results
* Test execution results

---

# 📊 Demonstration Flow

Typical application workflow:

1. Job seeker registers and logs in
2. Creates profile and resume
3. Searches for jobs
4. Applies for a job
5. Employer logs in
6. Employer posts job
7. Employer reviews applications
8. Employer shortlists or rejects candidates

---

# 🔮 Future Enhancements

* Email notifications
* AI-based job recommendations
* Resume parsing
* REST APIs for mobile apps
* Docker deployment
* Cloud hosting
* Microservices architecture
