# Microservices E-commerce Architecture

Implementación de referencia de un sistema de comercio electrónico distribuido utilizando Spring Boot y Spring Cloud.

## Servicios 🧩

| Servicio | Descripción | Puerto |
|----------|-------------|--------|
| **Discovery Server** | Eureka Server para service discovery | 8761 |
| **API Gateway** | Punto de entrada único (Spring Cloud Gateway) | 8080 |
| **Product Service** | Gestión de catálogo (MongoDB) | 8081 |
| **Order Service** | Gestión de pedidos (PostgreSQL + Kafka) | 8082 |
| **Inventory Service** | Control de stock (MySQL) | 8083 |

## Patrones Implementados 📐
- **Circuit Breaker**: Resilience4j para tolerancia a fallos.
- **Distributed Tracing**: Zipkin + Sleuth.
- **Event-Driven**: Comunicación asíncrona vía Kafka para notificaciones.
- **Config Server**: Centralización de configuración.

## Cómo ejecutar 🚀
1. Levantar infraestructura:
   ```bash
   docker-compose up -d
   ```
2. Compilar y correr servicios:
   ```bash
   ./mvnw clean package
   ```
