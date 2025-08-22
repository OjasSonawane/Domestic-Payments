# 🏦 Domestic Payments API

A secure and scalable **Domestic Payments System** built using **Java Spring Boot, Hibernate, AWS, and React**.  
This project was developed as part of an internship and demonstrates industry-level practices including JWT-based authentication, OWASP Top 10 compliance, observability with New Relic, and static code analysis with SonarQube.

---

## ✨ Features

- 🔒 **JWT Authentication** with RSA encryption (RS256) for secure access  
- 🛡️ **OWASP Top 10 Compliance** to ensure strong security practices  
- 💾 **AWS RDS (MySQL)** as a reliable cloud-hosted database  
- ⚡ **Spring Boot + Hibernate** backend with layered architecture  
- 🎨 **React Frontend** for seamless user experience  
- 🧪 **JUnit Test Cases** for backend validation  
- 📊 **SonarQube Integration** for static code quality checks  
- 📈 **New Relic APM** for performance monitoring and error tracking  

---

## 🏗️ Architecture Overview

1. **Frontend (React.js)**  
   - Domestic payment form (immediate, scheduled, recurring)  
   - Review & confirmation pages  
   - Integrated with backend via JWT-secured APIs  

2. **Backend (Spring Boot + Hibernate)**  
   - REST APIs for domestic payments  
   - Validation at DTO → Controller → Service → Repository layers  
   - Centralized error handling with RFC 7807 compliant responses  

3. **Database (AWS RDS – MySQL)**  
   - Domestic payments schema with constraints for data integrity  
   - Managed using Spring Data JPA  

4. **Security Layer**  
   - Stateless JWT authentication using RSA public/private keys  
   - Role-based access control via Spring Security  

5. **Observability & Testing**  
   - Unit + integration tests with JUnit & MockMvc  
   - SonarQube for code quality analysis  
   - New Relic for monitoring performance, latency, and error rates  

---

## ⚙️ Tech Stack

- **Backend:** Java, Spring Boot, Hibernate, JPA  
- **Frontend:** React.js  
- **Database:** MySQL (AWS RDS)  
- **Cloud Services:** AWS Lambda, AWS API Gateway, AWS RDS  
- **Security:** JWT (RS256), Spring Security  
- **Monitoring:** New Relic APM, SLF4J + Logback  
- **Testing:** JUnit, MockMvc  
- **Code Quality:** SonarQube  

---

## 🚀 Getting Started

### Prerequisites
- Java 17+  
- Maven 3+  
- Node.js + npm  
- MySQL Workbench (or AWS RDS instance)  


