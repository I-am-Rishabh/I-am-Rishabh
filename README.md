<h1 align="center">Hi, I'm Rishabh Prasad 👋</h1>
<h3 align="center">Backend-focused Software Engineer · Java · Spring Boot · React</h3>

<p align="center">
  <a href="https://portfolio-bop9.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-FF5722?style=for-the-badge&logo=firefox-browser&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/rishabh-prasad-76b164237/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:rishabhprasad679367@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

## About Me

I'm a **Software Development Engineer Intern** who builds backend systems that are meant to run in production, not just pass a demo. My work centres on the **Java 21 / Spring Boot** ecosystem: secure REST APIs, transactional business logic, clean domain modelling and well-tested services, paired with **React** frontends.

- 🏦 Recently built **VaultBank**, a digital banking system with a double-entry ledger and concurrency-safe, idempotent payments
- 📦 Recently built **ChainFlow**, a supply chain platform with role-based workflows, **357 automated tests** and **94% service-layer coverage**
- 🔌 Experienced with real-time systems using **WebRTC** and **Socket.IO**
- 🌱 Currently deepening my knowledge of **system design**, **database performance** and **cloud deployment**

---

## Tech Stack

**Languages**<br>
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**Backend**<br>
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Hibernate](https://img.shields.io/badge/JPA_/_Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white)

**Frontend**<br>
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![React Query](https://img.shields.io/badge/React_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)

**Databases & Caching**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)

**Testing, DevOps & Tools**<br>
![JUnit](https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-2496ED?style=flat-square&logo=docker&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

---

## Featured Projects

### 🏦 VaultBank — Digital Banking System
**Java 21 · Spring Boot 4 · Spring Security (JWT) · PostgreSQL 17 · Flyway · React 19 · TypeScript · Docker · GitHub Actions**

A full-stack banking platform engineered with production practices rather than as a CRUD demo.

- **Double-entry ledger** that keeps every account balanced, with **concurrency-safe transfers** and **idempotent payment APIs**
- **Fixed deposits** with quarterly compounding, senior-citizen rates and premature-withdrawal penalties
- **Loans** with credit scoring, EMI schedules and a nightly **auto-debit job** that handles missed EMIs and late fees
- High-value transfers held for **admin review**; account numbers validated with a **Luhn check digit**
- **Admin console** for approvals, account freezes and rate changes, backed by an **append-only audit log**
- Integration-tested with **Testcontainers**; containerised and deployed on Render with CI/CD

🔗 [**Live Demo**](https://vaultbank-demo-4pud.onrender.com) · [**Source Code**](https://github.com/I-am-Rishabh/VaultBank)

---

### 📦 ChainFlow — Supply Chain Management Platform
**Java 21 · Spring Boot 4 · React · Vite · Tailwind · PostgreSQL (Neon) · Redis (Upstash) · Flyway · Docker · GitHub Actions**

An end-to-end platform covering products, warehouses, inventory, purchase orders, shipments and smart reordering.

- **Modular monolith** organised by feature, with features decoupled through **domain events**
- **Role-based access** for Admin, Warehouse Manager and Supplier, enforced server-side on every request
- **Purchase-order lifecycle** with a validated state machine, approvals, timeline tracking, in-app and email notifications
- **Inventory** receipts, issues, adjustments and inter-warehouse transfers, plus automatic **reorder suggestions**
- Dashboards, reports, **Excel import/export** with dry-run validation, and audit logging with data archiving
- **357 tests (94% service-layer coverage)**, a **Playwright** end-to-end test across all roles, CI pipeline and nightly database backups

🔗 [**Source Code**](https://github.com/I-am-Rishabh/SupplyChainProject)

---

### 🚌 BusPort — Bus Reservation Microservices
**Spring Boot 3 · Microservices · JWT · MySQL · Maven · React · Tailwind · Vite**

A bus ticket reservation system split into independently deployable services.

- **User Service** with JWT authentication, **Bus Service** for route and schedule management, **Booking Service** for reservations
- Database-per-service design on MySQL with a complete booking and passenger-management workflow
- Dedicated **React admin dashboard** for managing buses, routes and bookings

🔗 [**Backend**](https://github.com/I-am-Rishabh/BusPort) · [**Admin Frontend**](https://github.com/I-am-Rishabh/BusPort-Admin)

---

### 🎥 OneRoomConnect — Real-Time Video Calling
**React · Node.js · WebRTC · Socket.IO · Bootstrap**

- Peer-to-peer **WebRTC** video streaming directly between browsers
- **Socket.IO** signalling server for connection setup
- Gmail-based room access with unique room codes; responsive UI

🔗 [**Live Demo**](https://oneroomconnect.onrender.com/) · [**Source Code**](https://github.com/I-am-Rishabh/oneRoomConnect)

---

### 📍 MultiUserTracker — Live Multi-User Location Tracking
**JavaScript · Node.js · Socket.IO · Leaflet.js**

- Real-time location sharing for multiple users on an interactive **Leaflet** map
- Colour-coded markers per user, smart zoom and a mobile-optimised layout
- Suited to delivery, fleet-management and event-coordination use cases

🔗 [**Live Demo**](https://multiusertracker.onrender.com/) · [**Source Code**](https://github.com/I-am-Rishabh/MultiUserTracker)

---

### ☁️ CloudShare — Secure Document Storage & Sharing *(In Progress)*
**React · Node.js · MongoDB · Clerk Auth · Cloud Storage**

- Upload, organise and share documents through generated links
- Granular **view / edit / download** permissions per user or email address
- Encrypted storage and real-time access management

🔗 [**Source Code**](https://github.com/I-am-Rishabh/Doc-StoringNSharing-website)

---

## GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=I-am-Rishabh&show_icons=true&hide_border=true&count_private=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=I-am-Rishabh&layout=compact&hide_border=true" alt="Top languages" />
</p>

---

## Let's Connect

I'm open to **backend and full-stack SDE roles and internships**. Feel free to reach out at **[rishabhprasad679367@gmail.com](mailto:rishabhprasad679367@gmail.com)** or connect on [LinkedIn](https://www.linkedin.com/in/rishabh-prasad-76b164237/).

<p align="right">
  <img src="https://komarev.com/ghpvc/?username=I-am-Rishabh&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views" />
</p>
