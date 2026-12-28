# María Fernanda Rodríguez

Backend developer in Bogotá, Colombia. I build and maintain the integrations that keep an ecommerce operation running: storefront, ERP, marketplaces and shipping.

Try the webhook receiver in your browser on [my page](https://mariarolo.github.io).

Systems engineer with 3+ years of experience, currently working on digital channels for a retail company, across backend development and QA. Most of my work sits between VTEX and Dynamics 365: orders, catalog, logistics and marketplace connections.

## Projects

**[Commerce Gateway](https://github.com/MariaRoLo/commerce-gateway)** · Java 17, Spring Boot, PostgreSQL<br>
An order platform built in stages. The order service is ready: hexagonal architecture, with rules such as never cancelling an order that has shipped. The API gateway, service discovery and OAuth2 come next.

**[Order Reconciler](https://github.com/MariaRoLo/order-reconciler)** · TypeScript, Node.js<br>
Compares a store's orders with the ERP and lists what is missing, duplicated or different. Recent orders are marked as pending, so the report isn't full of false alarms.

**[Order Webhook Receiver](https://github.com/MariaRoLo/order-webhook-receiver)** · Java 17, Spring Boot, PostgreSQL, Docker<br>
Receives VTEX-style order webhooks. It verifies an HMAC-SHA256 signature over the raw body before parsing, compares signatures in constant time, and acknowledges retried events without storing them twice.

**[Catalog Sync API](https://github.com/MariaRoLo/catalog-sync-api)** · Java 17, Spring Boot, PostgreSQL, Docker<br>
Pulls products from a VTEX store's public catalog, stores them locally and serves them through a REST API.

**[HealthBridge](https://github.com/MariaRoLo/healthbridge-mcp)** · TypeScript, Cloudflare Workers, Kotlin<br>
Lets an AI assistant read the data from my own watch over MCP. The phone can only write, the assistant can only read, and the server logs no health values. Built with AI assistance.

Catalog Sync API and Order Webhook Receiver run locally with `mvn spring-boot:run`, no database to install.

## What I work with

- **Backend**: Java 17, Spring Boot, Hibernate/JPA, Node.js, TypeScript
- **Data**: PostgreSQL, MySQL
- **Ecommerce**: VTEX (OMS, Master Data v2, VTEX IO), Dynamics 365, marketplace integrations
- **Infrastructure**: Docker, Jenkins, AWS EC2, Linux

Spanish (native) · English (intermediate-advanced, written)
