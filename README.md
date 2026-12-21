<div align="center">

# 👋 Hi, I'm Trí — Ung Văn Trí

### Software Engineering

*Building reliable, scalable and maintainable applications.*

<p>
  <img src="https://skillicons.dev/icons?i=java,spring,kafka,redis,aws" alt="Java, Spring Boot, Kafka, Redis, AWS"/>
</p>

<p>
  <a href="mailto:ungvantri91@gmail.com"><img src="https://img.shields.io/badge/Email-ungvantri91@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Location-Ho%20Chi%20Minh%20City%2C%20Vietnam-0A66C2?style=flat-square&logo=googlemaps&logoColor=white" alt="Location"/>
</p>

</div>

---

## 🧑‍💻 About Me

I'm a **Software Engineering student at HCMC University of Technology and Engineering (HCMUTE)** with a strong foundation in **Java and backend development**. I enjoy designing systems that stay correct and are easy to maintain.

- 🔭 **Focus:** backend architecture, database management, system design, software testing
- 🎯 **Goal:** join a professional engineering team, sharpen my problem-solving skills and grow as a Software Engineer

---

## 🛠️ Tech Stack

**Languages**

<img src="https://skillicons.dev/icons?i=java,js,ts" alt="Java, JavaScript, TypeScript"/>

![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)

**Backend**

<img src="https://skillicons.dev/icons?i=spring,hibernate" alt="Spring, Hibernate"/>

![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat&logo=springsecurity&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=flat&logo=spring&logoColor=white)
![Jakarta EE](https://img.shields.io/badge/Jakarta%20Servlet%2FJSP-F89820?style=flat&logo=jakartaee&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket%2FSTOMP-010101?style=flat&logo=socketdotio&logoColor=white)

**Frontend**

<img src="https://skillicons.dev/icons?i=html,css,react" alt="HTML5, CSS3, React"/>

**Databases & Messaging**

<img src="https://skillicons.dev/icons?i=mysql,redis,elasticsearch,kafka" alt="MySQL, Redis, Elasticsearch, Apache Kafka"/>

![Debezium](https://img.shields.io/badge/Debezium%20CDC-FF6600?style=flat&logo=debezium&logoColor=white)

**DevOps & Tools**

<img src="https://skillicons.dev/icons?i=docker,kubernetes,terraform,githubactions,aws,git" alt="Docker, Kubernetes, Terraform, GitHub Actions, AWS, Git"/>

![Swagger](https://img.shields.io/badge/Swagger%2FOpenAPI-85EA2D?style=flat&logo=swagger&logoColor=black)

**Testing**

![JUnit 5](https://img.shields.io/badge/JUnit%205-25A162?style=flat&logo=junit5&logoColor=white)
![Mockito](https://img.shields.io/badge/Mockito-78A641?style=flat)
![Testcontainers](https://img.shields.io/badge/Testcontainers-9B1C7A?style=flat&logo=testcontainers&logoColor=white)

---

## 🚀 Featured Projects

### 🎬 [CineBook](https://github.com/ungvantri/booking-film) — Online Cinema Ticket Booking Platform
*Solo project · Oct 2026 – Dec 2026*

`Java 21` `Spring Boot 4` `MySQL` `Redis` `Elasticsearch 9` `Kafka` `Debezium` `Docker` `AWS EC2`

| Area&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Highlights |
|------|-----------|
| 🔒&nbsp;**Concurrency** | Prevents double-booking with Redis atomic locking (`SETNX`, 15-min TTL) and all-or-nothing rollback; seats auto-released on payment timeout via a Redis key-expiration listener |
| ⚡&nbsp;**Real-time** | Live seat map with WebSocket/STOMP, broadcasting seat-status changes to everyone viewing the same showtime |
| 🔍&nbsp;**Search** | Vietnamese full-text search in Elasticsearch with a custom accent-insensitive analyzer, fuzzy matching and weighted fields |
| 🔁&nbsp;**Consistency** | MySQL ↔ Elasticsearch sync via Transactional Outbox + Debezium CDC on a 3-broker Kafka cluster, with non-blocking retries and retryable / non-retryable error separation |
| 💳&nbsp;**Payments** | VNPay integration with HMAC-SHA512 signature verification, idempotent callbacks and refunds |
| 🛡️&nbsp;**Security** | Stateless JWT, role-based access (`ADMIN`, `STAFF`, `CUSTOMER`), per-IP rate limiting with Bucket4j, async email with Resilience4j retry |
| 🚢&nbsp;**DevOps** | Docker Compose stack, GitHub Actions CI/CD to AWS EC2 with health checks and automatic rollback to the last known-good image |
| ✅&nbsp;**Testing** | 60+ unit and integration tests with JUnit 5, Mockito and Testcontainers (MySQL) |

<br/>

### 🍔 [Crave](https://github.com/nguyenvinhz/Servlet_Project_Crave) — Online Food Ordering Platform
*Team of 4 · Cart & Promotion Module Owner · Oct 2026 – Nov 2026*

`Java 17` `Jakarta Servlet/JSP` `JPA/Hibernate` `MySQL 8.4` `Tomcat 10` `GitHub Actions` `AWS EC2`

| Area&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Highlights |
|------|-----------|
| 🧱&nbsp;**Ownership** | Built the cart and voucher module end to end: JPA entities, DAOs, services, servlets, validators and the JSP/JavaScript UI for cart, voucher and checkout handoff |
| 🏷️&nbsp;**Promotions** | Percentage discounts with caps, fixed discounts, minimum order values, validity windows and status checks; Java fallback when the MySQL stored procedure is unavailable |
| 🔐&nbsp;**Concurrency** | Pessimistic locking to protect cart integrity; merges duplicate items with identical option sets and validates option ownership and availability on every update |
| 📐&nbsp;**Architecture** | Defined shared API response and error-code conventions; contributed to simplifying the backend into a Servlet/JSP form-based architecture |
| ✅&nbsp;**Testing** | Unit and MySQL integration tests for cart, promotion and checkout flows; **460+ automated tests** plus browser smoke tests run in CI before AWS EC2 deployment |
| 🤝&nbsp;**Teamwork** | Git feature branches and pull requests, resolving merge conflicts and reviewing teammates' code |

---

## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=ungvantri&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ungvantri&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>

<img src="https://streak-stats.demolab.com?user=ungvantri&theme=tokyonight&hide_border=true" alt="GitHub streak"/>

</div>

---

## 📫 Let's Connect

<div align="center">

[![Email](https://img.shields.io/badge/Email-ungvantri91@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ungvantri91@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-ungvantri-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ungvantri)

<br/>

*⭐ Thanks for stopping by!*

</div>
