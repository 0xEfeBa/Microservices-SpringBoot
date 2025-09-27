# Microservices Spring Boot Eğitimi

Bu repository, kapsamlı bir **Microservices ve Spring Boot** eğitimi sürecinde öğrenilen teknolojileri ve uygulamaları içermektedir. Eğitim boyunca modern microservices mimarisinin tüm bileşenleri adım adım uygulanmıştır.

## 🏗️ Proje Yapısı

Proje, farklı seviyelerde microservices geliştirme konularını kapsayan 20 farklı section'dan oluşmaktadır:

- **section2-4**: Temel Spring Boot microservices
- **section6-9**: Spring Cloud entegrasyonları
- **section_10-14**: Gelişmiş microservices özellikleri
- **section_15**: Kubernetes deployment
- **section_16-17**: Helm charts ve monitoring
- **section_20**: Son versiyon ve optimizasyonlar

## 🚀 Kullanılan Teknolojiler

### Backend Framework & Runtime
- **Spring Boot 3.4.1** - Ana framework
- **Java 21** - Programming language
- **Maven** - Build tool
- **Spring Framework 6.x** - Dependency injection ve IoC

### Microservices & Cloud Native
- **Spring Cloud 2024.0.0** - Microservices ecosystem
- **Spring Cloud Config** - Centralized configuration management
- **Spring Cloud Gateway** - API Gateway
- **Eureka Server** - Service discovery
- **OpenFeign** - Service-to-service communication
- **Circuit Breaker Pattern** - Resilience pattern

### Database & Persistence
- **MySQL** - Primary database
- **Spring Data JPA** - Data access layer
- **Hibernate** - ORM framework
- **Flyway/Liquibase** - Database migration

### Security & Authentication
- **Spring Security** - Authentication & authorization
- **Keycloak** - Identity and access management
- **OAuth2** - Authorization framework
- **JWT (JSON Web Tokens)** - Token-based authentication

### Messaging & Communication
- **Apache Kafka** - Event streaming platform
- **Spring Kafka** - Kafka integration
- **RabbitMQ** - Message broker
- **Spring AMQP** - AMQP messaging

### Containerization & Orchestration
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration
- **Kubernetes** - Container orchestration platform
- **Helm** - Kubernetes package manager

### Monitoring & Observability
- **Prometheus** - Metrics collection
- **Grafana** - Metrics visualization
- **Loki** - Log aggregation
- **Tempo** - Distributed tracing
- **Jaeger** - Distributed tracing
- **Micrometer** - Application metrics
- **OpenTelemetry** - Observability framework

### DevOps & CI/CD
- **GitHub Actions** - CI/CD pipeline
- **Maven Wrapper** - Consistent builds
- **Dockerfile** - Container image creation

## 📦 Microservices

Proje aşağıdaki microservices'leri içerir:

### Core Services
- **Accounts Service** - Müşteri hesap yönetimi
- **Loans Service** - Kredi yönetimi
- **Cards Service** - Kart yönetimi

### Infrastructure Services
- **Config Server** - Merkezi konfigürasyon
- **Eureka Server** - Service discovery
- **Gateway Server** - API Gateway
- **Message Service** - Event handling

## 🏛️ Mimari Özellikler

### Design Patterns
- **Microservices Architecture** - Domain-driven design
- **API Gateway Pattern** - Single entry point
- **Service Discovery** - Dynamic service location
- **Circuit Breaker** - Fault tolerance
- **Saga Pattern** - Distributed transactions
- **CQRS** - Command Query Responsibility Segregation

### Cross-Cutting Concerns
- **Centralized Configuration** - Environment-specific configs
- **Distributed Logging** - Centralized log management
- **Health Checks** - Service monitoring
- **Metrics Collection** - Performance monitoring
- **Distributed Tracing** - Request flow tracking

## 🐳 Deployment

### Local Development
```bash
# Docker Compose ile tüm servisleri başlat
docker-compose up -d

# Veya individual services
./mvnw spring-boot:run
```

### Kubernetes Deployment
```bash
# Kubernetes manifestlerini uygula
kubectl apply -f section_15/kubernetes/

# Helm ile deployment
helm install eazybank section_16/helm/environments/dev-env/
```

### Monitoring Stack
```bash
# Prometheus + Grafana + Loki stack
helm install monitoring section_16/helm/kube-prometheus/
helm install logging section_16/helm/grafana-loki/
```

## 📊 Monitoring & Observability

- **Prometheus** - Metrics collection ve alerting
- **Grafana** - Dashboard ve visualization
- **Loki** - Log aggregation ve querying
- **Tempo** - Distributed tracing
- **Jaeger** - Request tracing

## 🔐 Security

- **Keycloak** - Identity provider
- **Spring Security** - Authentication & authorization
- **OAuth2/JWT** - Token-based security
- **RBAC** - Role-based access control

## 📚 Eğitim İçeriği

Bu repository aşağıdaki konuları kapsar:

1. **Spring Boot Fundamentals** - Temel Spring Boot geliştirme
2. **Microservices Architecture** - Distributed systems design
3. **Spring Cloud Ecosystem** - Cloud-native development
4. **Service Discovery** - Dynamic service location
5. **API Gateway** - Centralized routing
6. **Configuration Management** - Externalized configuration
7. **Service Communication** - Inter-service communication
8. **Circuit Breaker** - Fault tolerance patterns
9. **Message Queues** - Asynchronous communication
10. **Containerization** - Docker ve containerization
11. **Kubernetes** - Container orchestration
12. **Helm** - Package management
13. **Monitoring** - Observability ve monitoring
14. **Security** - Authentication ve authorization
15. **CI/CD** - Continuous integration/deployment

## 🛠️ Gereksinimler

- Java 21+
- Maven 3.6+
- Docker & Docker Compose
- Kubernetes cluster (opsiyonel)
- MySQL 8.0+

## 📖 Kullanım

Her section kendi README dosyasına sahiptir ve adım adım talimatlar içerir. Projeyi çalıştırmak için:

1. Repository'yi clone edin
2. Gerekli bağımlılıkları yükleyin
3. Database'i konfigüre edin
4. Servisleri sırayla başlatın

## 🤝 Katkıda Bulunma

Bu eğitim projesi, microservices geliştirme sürecini öğrenmek için hazırlanmıştır. Katkılarınız için pull request'lerinizi bekliyoruz.

## 📄 Lisans

Bu proje eğitim amaçlıdır ve açık kaynak lisansı altındadır.

---

**Not**: Bu repository, kapsamlı bir microservices eğitimi sürecinde öğrenilen tüm teknolojileri ve best practice'leri içermektedir. Her section, belirli bir konuyu derinlemesine ele alır ve uygulamalı örnekler sunar.
