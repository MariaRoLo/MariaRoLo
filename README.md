# María Fernanda Rodríguez

Backend developer in Bogotá, Colombia. I build and maintain the integrations that keep an ecommerce operation running: storefront, ERP, marketplaces and shipping.

Systems engineer with 3+ years of experience, currently working on digital channels for a retail company, across backend development and QA. Most of my work sits between VTEX and Dynamics 365: orders, catalog, logistics and marketplace connections.

## Projects

**[Order Webhook Receiver](https://github.com/MariaRoLo/order-webhook-receiver)** · Java 17, Spring Boot, PostgreSQL, Docker
Receives VTEX-style order webhooks. It verifies an HMAC-SHA256 signature over the raw body before parsing, compares signatures in constant time, and acknowledges retried events without storing them twice.

**[Catalog Sync API](https://github.com/MariaRoLo/catalog-sync-api)** · Java 17, Spring Boot, PostgreSQL, Docker
Pulls products from a VTEX store's public catalog, stores them locally and serves them through a REST API.

Both run locally with `mvn spring-boot:run`, no database to install.

## What I work with

| | |
|---|---|
| **Backend** | Java 17, Spring Boot, Hibernate/JPA, Node.js |
| **Data** | PostgreSQL, MySQL |
| **Ecommerce** | VTEX (OMS, Master Data v2, VTEX IO), Dynamics 365, marketplace integrations |
| **Infrastructure** | Docker, Jenkins, AWS EC2, Linux |

Spanish (native) · English (intermediate-advanced, written)
