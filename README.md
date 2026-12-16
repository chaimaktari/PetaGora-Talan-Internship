<div align="center">

# PetaGora — Smart IoT Platform for Pet Health, Tracking & Care

**Engineering internship · Talan Tunisia · Summer 2024**

A progressive web app that centralizes everything a pet owner needs — identity and health records, real-time GPS tracking with safe zones, vet appointments and reminders, health scoring and blockchain-certified breed authenticity.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.3-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Node.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Blockchain](https://img.shields.io/badge/Blockchain-121D33?style=flat-square&logo=ethereum&logoColor=white)
![Scrum](https://img.shields.io/badge/Agile-Scrum-0052CC?style=flat-square&logo=jira&logoColor=white)

</div>

> 🔒 **Confidentiality notice:** PetaGora was developed during my internship at Talan Tunisia. The source code is the property of Talan and is **not publicly available**. This repository documents the problem, the solution, the architecture and my contributions.

---

## 📌 Context & problem

Pet owners in Tunisia struggle to access reliable veterinary services and lack tools to monitor their animals' safety and health:

- **No real-time location tracking** — a lost or escaped pet is hard to find.
- **Scattered health information** — vaccinations, treatments and vet notes are kept on paper or not at all.
- **Missed appointments and treatments** — no central place for reminders.
- **Breed authenticity** — no trustworthy way to certify a pet's breed.

Existing solutions (local pet-care services, connected pet-care products) were analysed: they suffer from limited coverage, high cost or complex hardware, which justified an accessible, all-in-one platform.

## ✅ Solution

PetaGora is a **progressive web app (PWA)** organised around three pillars plus trust and community features:

| Area | What the platform does |
| --- | --- |
| **Digital pet profiles** | Identity, breed, photos, vaccination record and health passport for every animal. |
| **Real-time GPS tracking** | Live position on interactive **Leaflet** maps; owners draw **safe zones** and get an alert as soon as the pet leaves them. |
| **Health monitoring** | Dashboards for heart rate, temperature, calories and nutrition, combined into a **health score**. |
| **Vet appointments & reminders** | Book and manage appointments; vaccination and treatment reminders; vets add medical notes and treatment plans. |
| **Real-time notifications** | **Firebase** push notifications for health alerts, zone exits and reminders, plus e-mail notifications. |
| **Messaging** | **WebSocket** chat between owners and veterinarians. |
| **Breed certification** | Veterinarians issue a **blockchain-based digital certificate** guaranteeing breed authenticity and traceability. |
| **Accounts & security** | Sign-up / sign-in, e-mail password reset, role-based access; vets can only log in once approved by an administrator. |

## 👥 Users & roles

- **Pet owner** — manages profiles and pets, tracks them live, defines safe zones, books vet appointments, requests breed certification.
- **Veterinarian** — manages appointments, writes medical notes, fills the health passport, verifies breeds and issues certificates.
- **Administrator** — manages users and vets, approves or rejects veterinarian registrations.

## 🏗️ Architecture

Layered architecture with a clear separation between UI, business logic and data:

```text
┌────────────────────────────────────────────────────────────────┐
│ Frontend        React · Router · Components · API services     │
├────────────────────────────────────────────────────────────────┤
│ Backend         Spring Boot 3.3 · REST controllers · services  │
├────────────────────────────────────────────────────────────────┤
│ Security        Spring Security · role-based authorization     │
├────────────────────────────────────────────────────────────────┤
│ Data access     Spring Data JPA / Hibernate · MySQL            │
└────────────────────────────────────────────────────────────────┘
        │                    │                      │
        ▼                    ▼                      ▼
 Express.js GPS       Firebase Cloud           Blockchain
 simulator →          Messaging                breed certificates
 Leaflet maps         (push alerts)
```

**Request flow:** React components call API services → REST controllers → business services → JPA repositories → MySQL.

## ⭐ Technical highlights

- **Real-time GPS tracking** — location data simulated with an **Express.js** service and rendered live on **Leaflet** maps, with geofenced safe zones and exit alerts.
- **REST API with Spring Boot** — layered controllers / services / repositories, validated and documented with **Postman**.
- **Security** — **Spring Security** authentication and role-based authorization, encrypted passwords, admin approval workflow for veterinarians, e-mail password reset.
- **Real-time communication** — **WebSocket** chat and **Firebase** push notifications.
- **Blockchain traceability** — tamper-proof digital identity and breed certificate for each pet.
- **Health dashboards** — temperature, heart rate and nutrition indicators visualised for owners.

## 🧰 Tech stack

| Layer | Technologies |
| --- | --- |
| **Backend** | Java, Spring Boot 3.3, Spring Security, Spring Data JPA / Hibernate, REST |
| **Frontend** | React, React Router, JavaScript, Leaflet |
| **Real-time & services** | Node.js / Express.js (GPS simulation), WebSocket, Firebase |
| **Database** | MySQL |
| **Trust** | Blockchain (breed certification) |
| **Tooling** | Git / GitHub, Postman, Jira, StarUML, PhpStorm |
| **Method** | Agile Scrum — product backlog, user stories, sprints |

## 👩‍💻 My role

Full-stack developer in a two-developer Scrum team, working with a product owner and Scrum masters at Talan Tunisia:

- Requirements analysis, user stories and UML modelling (use cases, class and sequence diagrams).
- Design of the layered architecture.
- Development of Spring Boot REST APIs, security and persistence.
- Development of React interfaces: authentication, pet profiles, GPS tracking and safe zones, health dashboards.
- Integration of Firebase notifications, WebSocket messaging and blockchain certification.

---

<div align="center">

**Chaima Ktari** · Software Engineer · [LinkedIn](https://www.linkedin.com/in/chaima-ktari-544a321ba/) · [Portfolio](https://chaimaktari.github.io/Portfolio/) · [ktarichaima6@gmail.com](mailto:ktarichaima6@gmail.com)

</div>
