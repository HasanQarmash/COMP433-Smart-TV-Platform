# 🚀 Smart TV Shop Online Platform

![Status](https://img.shields.io/badge/status-Completed-green)
![Course](https://img.shields.io/badge/Course-COMP433_Software_Engineering-blue)
![University](https://img.shields.io/badge/University-Birzeit-lightgrey)

A comprehensive showcase of software engineering principles applied to the design and development of a modern e-commerce system. This repository contains the complete documentation for the final project by **Group 4**.

---

## 🎯 Project Vision

The Smart TV Shop Online Platform was conceived as a robust solution to digitally transform a traditional retail business. Our vision was to create a seamless, end-to-end digital marketplace for Smart TV consumers, handling every step of the customer journey from initial product discovery to post-purchase support and installation. This project serves as a practical demonstration of applying structured engineering methodologies to solve real-world business challenges.

---

## 🏛️ The Engineering Showcase: Principles in Practice

More than just a project, this repository documents our journey through the software development lifecycle. Our approach was rooted in established engineering principles to ensure the final design is **scalable**, **maintainable**, and **secure**.

-   **Agile Methodology:** We adopted an Agile development process, breaking the project into four iterative sprints. This allowed for continuous feedback, incremental improvement, and the flexibility to refine our design based on evolving insights.

-   **Detailed Requirement Engineering:** We began with a thorough elicitation and analysis phase, translating high-level business needs into precise, testable User Requirements (URs) and System Requirements (SRs).

-   **Model-Driven Design (UML):** Our design is articulated through a comprehensive set of UML diagrams. This model-driven approach ensured clarity, consistency, and a solid blueprint before implementation. Key diagrams included:
    -   Use Case & Activity Diagrams to model user interactions.
    -   Detailed and Analysis Class Diagrams to structure the data.
    -   Sequence Diagrams to map out object interactions for key scenarios.
    -   Component, Layered, and Deployment Diagrams to define the system's architecture.

-   **Core Design Goals:**
    -   **High Cohesion:** Each module has a single, well-defined responsibility (e.g., `AuthenticationService`, `ReportService`), making the system easier to understand, test, and maintain.
    -   **Low Coupling:** Components interact through narrow, explicit interfaces, allowing modules to be modified or replaced without causing ripple effects throughout the system.
    -   **Security by Design:** Security was a primary concern. The architecture mandates HTTPS for all communication, encrypts sensitive data (SHA-256), and adheres to PCI-DSS standards for payment processing.

---

## 🏗️ System Architecture: A 3-Tier Layered Design

To achieve our design goals, we implemented a robust **3-Tier Layered Architecture**. This model provides a critical separation of concerns, which enhances modularity and scalability.

![Layered Architecture Diagram](https://i.imgur.com/uCgL9e8.png)

### Tier 1: UI Layer (Client)
-   **Responsibility:** Manages user interaction and data presentation.
-   **Details:** Consists of responsive web and mobile interfaces tailored to different actors, ensuring a consistent and intuitive user experience across all devices (WCAG 2.1 AA compliant).
-   **Actors Served:** `Customer`, `Administrator`, `Technician`, `Support Agent`, `Delivery Staff`.

### Tier 2: Application Layer (Business Logic)
-   **Responsibility:** The core of the system, executing business rules and processing data.
-   **Details:** It contains the "brains" of the operation, coordinating workflows and acting as the intermediary between the user interface and the backend infrastructure.
-   **Core Services:**
    -   `Order Processor`
    -   `Report Service`
    -   `Authentication Service`
    -   `Installation Manager`
    -   `Support Service`

### Tier 3: Infrastructure Layer (Data & Services)
-   **Responsibility:** Manages data persistence, external communications, and low-level services.
-   **Details:** This layer abstracts the underlying technologies, allowing the application layer to function without being tied to a specific database or service provider.
-   **Key Components:**
    -   `Persistence Façade`: Provides a unified interface to the **TV-Shop Database**.
    -   `Security Manager`: Handles encryption, token validation, and access control.
    -   `Payment Gateway`: Securely integrates with external payment systems.
    -   `Notification Service`: Manages all outbound email (SMTP) and SMS communications.
    -   `Chatbot Module`: Powers the 24/7 automated support feature.

---

## ✨ Features & Capabilities Overview

The platform is equipped with a rich feature set designed to deliver value to all stakeholders.

### 👤 For the Customer
-   **Effortless Browsing & Discovery:** A fully-featured catalog with advanced filtering and sorting to help users find the perfect TV.
-   **Intelligent Recommendations:** A dedicated "Recommended for You" section provides personalized suggestions based on user activity.
-   **Seamless Checkout & Payment:** Supports multiple payment methods, including Credit Card, PayPal, and Cash on Delivery (COD).
-   **Complete Order & Installation Tracking:** A unified dashboard to monitor delivery status and manage home installation appointments in real-time.
-   **24/7 Integrated Support:** A dual-support system offering live chat with human agents during business hours and an intelligent chatbot for after-hours assistance.

### 🛠️ For Administrators & Staff
-   **Powerful Reporting Dashboard:** Generate, filter, and export detailed reports on sales, order status, and delivery performance in various formats (PDF, CSV, XLS).
-   **Centralized Promotion Management:** Define and target promotional campaigns to specific products, categories, or customer groups with scheduled start and end times.
-   **Real-Time Inventory Control:** A warehouse-facing interface to monitor stock levels with automated low-stock alerts to ensure timely restocking.
-   **Comprehensive Customer Management:** Access to complete customer profiles, including contact information and purchase history, to provide superior service.

---

## 🛠️ Technology Stack & Project Tools

This project was planned, documented, and designed using a suite of modern tools to ensure collaboration and high-quality results.

| Category               | Tool / Technology                         | Purpose                                      |
| ---------------------- | ----------------------------------------- | -------------------------------------------- |
| **Project Management** | ClickUp, Discord, Messenger               | Task management, team communication, planning|
| **Version Control**    | Git / GitHub                              | Source code and documentation management     |
| **Diagramming**        | PlantUML                                  | Creating all UML diagrams as code (UaaC)     |
| **Documentation**      | Overleaf (LaTeX)                          | Collaborative, professional report writing   |

---

## 👥 Meet the Team (Group 4)

This project is the result of the collaborative effort of a dedicated team, with each member taking on a key role in the engineering process.

| Name                  | Student ID | Role                  |
| --------------------- | ---------- | --------------------- |
| **Osama Zeidan**      | 1210601    | Project Manager       |
| **Abdelrahman Jaber** | 1211769    | Technical Architect   |
| **Hasan Qarmash**     | 1210611    | QA / Tester           |
| **Adam Al-Adham**     | 1210396    | Secretary             |

---

## 📂 Full Project Documentation

For a complete, in-depth exploration of our analysis and design, please consult the full project report. It contains all UML diagrams, use-case descriptions, requirement specifications, and meeting minutes.

**➡️ [Read the Full Project Report (G4-Comp433-Final-Project-Report.pdf)](./G4-Comp433-Final-Project-Report.pdf)**
