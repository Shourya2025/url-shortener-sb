

# 🔗 Linklytics – Modern URL Shortener & Analytics Platform

Linklytics is a **full-stack URL shortener application** designed using **modern backend and frontend technologies**.
It allows users to generate **clean, unique, and short URLs**, manage links efficiently, and view analytics through interactive dashboards.

The project demonstrates **secure backend architecture, modern frontend development, seamless redirection**, and **real-world deployment practices**.

---

## 🚀 Features

* 🔗 Generate **unique short URLs** for long links
* 🔁 **Seamless redirection** using clean and structured routes
* 🧭 **Path-based & subdomain-based routing** support
* 📊 URL analytics with **interactive charts**
* 🔐 Secure authentication using **JWT**
* ⚡ Fast and responsive UI with modern UX
* 🌍 Custom domain linking support
* ☁️ **Free deployment** of backend, frontend, and database

---

## 🏗️ Tech Stack

### 🔧 Backend (Modern Java Stack)

* **Java (Modern Java standards)**
* **Spring Boot**
* **Spring Security**
* **Spring Data JPA**
* **PostgreSQL**
* **JWT (JSON Web Tokens)**
* **Lombok**
* **Maven** – Dependency & build management

---

### 🎨 Frontend (Modern Web Development)

#### Core Stack

* **React**
* **Vite**
* **React Router DOM**

#### UI / UX Enhancements

* **@mui/material**
* **@emotion/react**
* **@emotion/styled**

#### Data Handling

* **React Query**
* **Axios**
* **React Hook Form**

#### Charts & Visualization

* **Chart.js**
* **react-chartjs-2**

#### Utilities

* **Day.js**
* **React Copy to Clipboard**
* **React Hot Toast**

#### Animations & Loaders

* **React Loader Spinner**
* **Framer Motion**

#### Icons & Design

* **React Icons**

---

## 🧩 Architecture Overview

```text
Client (React)
   |
   | REST APIs (Axios)
   v
Backend (Spring Boot)
   |
   | JPA / Hibernate
   v
PostgreSQL Database
```

* Stateless authentication using **JWT**
* Clean RESTful API design
* Modular frontend architecture
* Secure and scalable backend

---

## 🔐 Security

* JWT-based authentication
* Role-based access control
* Secure API endpoints with Spring Security
* Stateless session management

---

## 📊 Analytics & Tracking

* Click tracking for each short URL
* Time-based analytics
* Visualized using **Chart.js**
* Real-time data fetching via **React Query**

---

## 🌐 Routing Strategy

* **Path-based routing**

  ```
  linklytics.com/abc123
  ```

* **Subdomain-based routing**

  ```
  abc123.linklytics.com
  ```

Ensures flexibility, scalability, and clean redirection.

---

## ☁️ Deployment

* Backend, Frontend, and Database deployed using **free cloud services**
* Environment-based configuration
* Custom domain linking enabled
* CI-friendly build setup using Maven and Vite

---

## 🛠️ Local Setup

### Backend

```bash
git clone https://github.com/your-username/linklytics-backend.git
cd linklytics-backend
mvn clean install
mvn spring-boot:run
```

### Frontend

```bash
git clone https://github.com/your-username/linklytics-frontend.git
cd linklytics-frontend
npm install
npm run dev
```

---

## 📌 Future Enhancements

* QR code generation
* Link expiration & scheduling
* Geo-location based analytics
* Admin dashboard
* Rate limiting & abuse prevention


