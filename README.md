# 🛍️ P2P – Problem2Product
### Don't Search for Products. Tell Us Your Problem.

P2P (Problem2Product) is a problem-first e-commerce platform designed to help customers discover the right products by describing the problems they want to solve.

Instead of searching through thousands of product listings, users describe their needs in simple language. A rule-based recommendation engine matches their problems with relevant products and creates personalized solution kits.

## 🎯 Project Objectives

- Simplify product discovery through problem-based searching.
- Recommend relevant products with understandable explanations.
- Help customers choose products according to their budget.
- Create customized solution kits for multiple problems.
- Provide a complete e-commerce shopping experience.
- Offer administrators a centralized management dashboard.

## ✨ Key Features

### Customer Features
- Problem-based product finder.
- Rule-based product recommendations.
- Essential, Balanced and Premium solution kits.
- Multi-problem solution planner.
- Product catalogue and category filtering.
- Product comparison and wishlist.
- Shopping cart and coupon management.
- Multi-step checkout with simulated payments.
- Order confirmation and tracking.
- Customer dashboard and saved kits.

### Admin Features
- Admin dashboard and analytics.
- Product and category management.
- Problem and keyword management.
- Recommendation configuration.
- Inventory management.
- Order and customer management.
- Coupon and review management.
- Contact message management.
- Settings and audit logs.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Java 21 | Backend development |
| Spring Boot 3.3.5 | REST API and application framework |
| Spring Data JPA | Database operations |
| Spring Security | Authentication and authorization |
| MySQL 8 | Database |
| HTML5 | Frontend structure |
| CSS3 | Styling and responsive design |
| JavaScript | Frontend functionality |
| Bootstrap 5.3 | UI framework |
| GSAP | Animations |
| Docker | Containerization |
| GitHub Actions | CI/CD workflows |
| AWS | Deployment architecture and documentation |

## 🧠 Recommendation Engine

The platform uses a deterministic, rule-based recommendation engine.

1. User enters a problem in natural language.
2. The system normalizes the entered text.
3. Keywords and aliases are matched against configured problems.
4. Matching products are ranked using configured scoring rules.
5. Recommendations include explanations and solution roles.
6. Products are organized into budget-based solution tiers.

**Note:** The current recommendation engine is rule-based, not an AI or LLM-powered model.

## 🏗️ Project Architecture

```text
P2P-Problem2Product/
│
├── frontend/              # Customer and admin interfaces
├── src/                   # Java Spring Boot backend
├── database/              # MySQL schema and seed data
├── docs/                  # Technical documentation
├── software-engineering/  # SRS, UML, DFD and ER diagrams
├── startup/               # Business and startup documents
├── cloud/                 # AWS architecture and deployment
├── presentation/          # Project report and PPT
├── tools/                 # Development and testing tools
├── .github/               # GitHub Actions workflows
├── Dockerfile
├── docker-compose.yml
├── pom.xml
├── package.json
└── README.md
```

## 🚀 How to Run the Project

### Option 1: Preview Mode (No Java or MySQL Required)

Install Python 3 and open the project folder in Command Prompt.

Run:

```bash
py -m http.server 5500 --directory frontend
```

Open your browser:

```text
http://localhost:5500/index.html?mode=preview
```

Preview demo accounts:

- Customer: `demo.customer@p2p.example`
- Admin: `admin.demo@p2p.example`
- Password: Any password in preview mode.

### Option 2: Full Spring Boot Application

Requirements:
- JDK 21
- Maven 3.9+
- MySQL 8

Import the database:

```bash
mysql -u root -p < database/p2p.sql
```

Configure your environment variables:

```text
DB_USERNAME=root
DB_PASSWORD=your_mysql_password
P2P_ADMIN_EMAIL=admin@example.com
P2P_ADMIN_PASSWORD=your_strong_password
```

Build and verify:

```bash
mvn -B verify
```

Start the application:

```bash
mvn spring-boot:run
```

Open:

```text
http://localhost:8080
```

For complete instructions, see `docs/WINDOWS_SETUP.md`.

## 📊 Testing and Project Status

The project documentation reports:

- Java recommendation engine compiled and 26 unit tests passed.
- Database schema imported successfully on MariaDB 10.11.
- Frontend preview passed 87 browser checks.
- Responsive layout checked from 320px to 1920px.
- Spring Boot backend and live API integration are written but still require execution and verification.
- Docker and CI workflows are written but not yet verified.
- AWS deployment has not been completed.

## 🔮 Future Enhancements

- AI/LLM-powered problem understanding.
- Real-time product recommendation improvements.
- Payment gateway integration.
- Email and order notifications.
- Live cloud deployment.
- Advanced customer analytics.
- Personalized shopping experience.

## 📚 Documentation

Explore the following folders for more information:

- `docs/` – Technical documentation and setup.
- `database/` – Database schema and sample data.
- `software-engineering/` – Software engineering diagrams and reports.
- `presentation/` – Project presentation, report and viva preparation.
- `cloud/` – AWS architecture and deployment guides.

## 📌 Project Information

**Project Name:** P2P – Problem2Product  
**Project Domain:** Full Stack Web Development / E-Commerce  
**Project Type:** B.Tech Semester 5 Integrated Project  
**Core Concept:** Problem-Based Product Discovery  
**Development Stack:** Java, Spring Boot, MySQL, HTML, CSS and JavaScript

---

**P2P – Don't Search for Products. Tell Us Your Problem.**
