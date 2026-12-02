# Java App Migration: Part 5 - Spring XML Configuration APP

> Author: Mahdi Aouchiche (<https://github.com/mahdi-aouchiche/Java-App-Migration-5_Spring-XML-Configuration-APP>)

## Overview

This Java App Migration Part 5:

Showcases the migration of the Employee Management System from a standalone Hibernate web application to a **Spring Framework** application powered by the **Spring Inversion of Control (IoC) Container** and **Dependency Injection (DI)** configured exclusively through XML (`applicationContext.xml`).

The Java Web Application manages employees and departments across a company using a loosely coupled **MVCS (Model-View-Controller-Service)** architecture backed by **Spring Core/ORM, Hibernate, Declarative Transactions, and MySQL**.

> Note: Login info to run the app: `username = Admin`, `password = 123`

---

### Architectural Overview: Migrating from Manual Instantiation to Spring IoC (XML)

In Part 4, Servlets manually instantiated Service objects, Services manually created DAO instances, and Hibernate `SessionFactory` and transactions were managed explicitly in code. Part 5 delegates object lifecycle management, dependency wiring, and transaction boundaries to the Spring IoC Container:

| Feature | Old Architecture (Part 4: Hibernate Only) | New Architecture (Part 5: Spring XML IoC) |
|:---|:---|:---|
| **Object Creation & Wiring** | Tight coupling via manual `new ServiceImpl()` and `new DaoImpl()` calls. | **Spring IoC Container** manages bean lifecycles and injects dependencies via `<bean>` and `<constructor-arg>`/`<property>` tags. |
| **Configuration Location** | Standalone `hibernate.cfg.xml` and hardcoded utility singletons. | Centralized XML configuration in `applicationContext.xml` (`DataSource`, `SessionFactory`, DAOs, and Services). |
| **Transaction Management** | Manual `session.beginTransaction()`, `commit()`, and `rollback()` in every DAO method. | Declarative transactions via Spring's `HibernateTransactionManager` and `<tx:annotation-driven />` (`@Transactional`). |
| **Web Layer Integration** | Servlets directly initializing service layers per request. | Spring `ContextLoaderListener` bootstraps the root `WebApplicationContext` at server startup. |
| **Testability & Coupling** | High coupling makes swapping implementations or mocking dependencies difficult. | Loose coupling allows dependencies to be injected and swapped cleanly at runtime via XML. |

---

### Major Advantages

* **Inversion of Control & Dependency Injection**: Introduction of the Inversion of Control (IoC) design principle and Dependency Injection (DI) reduces boilerplate code by letting the Spring IoC Container manage and configure object instantiation so developers can focus on business logic.
* **Loose Coupling**: Reduces tight coupling across application layers by providing Service and DAO dependencies at runtime rather than hardcoding instantiations.
* **Improved Testability**: Makes unit and integration testing straightforward by allowing mock or test dependencies to be injected easily.
* **Centralized Configuration**: Centralizes all beans, data sources, Hibernate properties, and transaction rules in `applicationContext.xml`, giving clear visibility to understand the structure and make updates in one place.

---

### App Implementation

* **Build & Dependency Management**: Apache Maven build project (`pom.xml`) updated with `spring-context`, `spring-orm`, `spring-tx`, and `spring-web` dependencies alongside Hibernate ORM and MySQL Connector/J.
* **XML Bean Definitions (`applicationContext.xml`)**:
  * Configures `DriverManagerDataSource` for MySQL database connectivity.
  * Configures `LocalSessionFactoryBean` to manage Hibernate entities, dialect settings, SQL logging, and second-level caching without needing a separate `hibernate.cfg.xml`.
  * Wires `EmployeeDao` / `DepartmentDao` and `EmployeeService` / `DepartmentService` beans via XML Dependency Injection.
* **Declarative Transaction Management**: Configures `HibernateTransactionManager` in XML so service methods execute safely within Spring-managed transactions.
* **Web Application Context Bootstrapping (`web.xml`)**: Registers Spring's `ContextLoaderListener` to load `applicationContext.xml` on startup, allowing Servlets to retrieve pre-wired Spring beans via `WebApplicationContextUtils`.
* **Layered MVCS Architecture**:
  * **Controller layer**: Servlets handling HTTP requests, retrieving Spring-managed services, and dispatching to views.
  * **Service layer**: Spring-managed business logic beans with declarative transaction boundaries.
  * **Model layer**: Hibernate ORM entities, Spring-injected DAOs, and MySQL database.
  * **View layer**: JSP, HTML, and CSS.

---

### Setup & Running Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/mahdi-aouchiche/Java-App-Migration-5_Spring-XML-Configuration-APP.git
   ```

2. **Configure MySQL Database:**
   Ensure MySQL is running locally on port `3306` and update your database connection properties (`url`, `username`, and `password`) inside `applicationContext.xml` if needed.

3. **Deploy and Run on Apache Tomcat:**
   Import the project into Eclipse or IntelliJ as a Maven Web Project, deploy it onto an **Apache Tomcat** server, and open:
   ```text
   http://localhost:8080/Java-App-Migration-5_Spring-XML-Configuration-APP/
   ```
   Sign in using `username = Admin` and `password = 123`.

---

### Migration Series Roadmap
* **Part 1:** [JDBC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-1_JDBC-APP) (Console / JDBC)
* **Part 2:** [Servlet APP](https://github.com/mahdi-aouchiche/Java-App-Migration-2_Servlet-APP) (Java Servlets)
* **Part 3:** [JSP APP](https://github.com/mahdi-aouchiche/Java-App-Migration-3_JSP-APP) (JavaServer Pages)
* **Part 4:** [Hibernate APP](https://github.com/mahdi-aouchiche/Java-App-Migration-4_HIBERNATE-APP) (Hibernate ORM)
* **Part 5:** [Spring XML Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-5_Spring-XML-Configuration-APP) (Spring IoC XML)
* **Part 6:** [Spring Annotation Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-6_Spring-Annotation-Configuration-APP) (Spring Annotations)
* **Part 7:** [Spring MVC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-7_Spring-MVC-APP) (Spring MVC)
* **Part 8:** [Spring Boot Security with OAuth 2.0 APP](https://github.com/mahdi-aouchiche/Java-App-Migration-8_Spring-Boot-Security-with-OAuth-2.0) (Spring Boot 3 / OAuth 2.0)

---

### Java App Migration Series (Complete Roadmap)

Follow the step-by-step evolution of this Employee Management System from a standalone console application to a modern, OAuth 2.0-secured Spring Boot application:

| Part | Repository | Core Architecture & Tech Stack |
|:---|:---|:---|
| **Part 1** | [JDBC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-1_JDBC-APP) | Console application using Core Java, raw JDBC, SQL, and MySQL. |
| **Part 2** | [Servlet APP](https://github.com/mahdi-aouchiche/Java-App-Migration-2_Servlet-APP) | Web application introducing a browser UI with Java Servlets and JDBC. |
| **Part 3** | [JSP APP](https://github.com/mahdi-aouchiche/Java-App-Migration-3_JSP-APP) | Separating presentation views from Servlet controllers using JavaServer Pages (JSP). |
| **Part 4** | [Hibernate APP](https://github.com/mahdi-aouchiche/Java-App-Migration-4_HIBERNATE-APP) | Replacing raw SQL with Hibernate ORM, HQL, many-to-many mapping, and 2nd-level caching. |
| **Part 5** | **[Spring XML Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-5_Spring-XML-Configuration-APP)** | **Introducing Spring IoC and Dependency Injection via XML configuration (`applicationContext.xml`).** |
| **Part 6** | [Spring Annotation Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-6_Spring-Annotation-Configuration-APP) | Migrating Spring IoC from XML to Java annotations (`@Configuration`, `@Bean`, `@Service`, `@Repository`). |
| **Part 7** | [Spring MVC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-7_Spring-MVC-APP) | Refactoring Servlets into `@Controller` classes with `DispatcherServlet`, JSTL, and Expression Language (EL). |
| **Part 8** | [Spring Boot Security with OAuth 2.0 APP](https://github.com/mahdi-aouchiche/Java-App-Migration-8_Spring-Boot-Security-with-OAuth-2.0) | Migrating to Spring Boot 3 with embedded Tomcat, JPA `EntityManager`, and Spring Security OAuth 2.0 (GitHub, Facebook, Google). |
