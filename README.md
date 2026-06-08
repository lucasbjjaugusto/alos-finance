# 💰 Finance

Aplicação de gerenciamento financeiro construída com **Spring Boot 4.0.6** e **Java 21**.

---

## 📋 Tabela de Conteúdos

- [Requisitos](#-requisitos)
- [Stack Tecnológico](#-stack-tecnológico)
- [Arquitetura](#-arquitetura)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Como Executar](#-como-executar)
- [Testes](#-testes)

---

## 📋 Requisitos

- **Java 21** ou superior
- **Maven 3.8.1** ou superior
- **PostgreSQL 14** ou superior
- **Git**

---

## 🛠️ Stack Tecnológico

| Componente | Versão |
|---|---|
| Spring Boot | 4.0.6 |
| Java | 21 |
| Maven | 3+ |
| PostgreSQL | 14+ |
| Spring Data JPA | 4.0.6 |
| Spring Web MVC | 4.0.6 |
| JUnit 5 | - |

---

## 🏗️ Arquitetura

A aplicação segue a arquitetura em **camadas**:

```
Controller (REST Endpoints)
    ↓
Service (Lógica de Negócio)
    ↓
Repository (Acesso a Dados)
    ↓
Entity (Banco de Dados)
```

### Camadas

- **Controller**: Endpoints REST que recebem requisições HTTP
- **Service**: Lógica de negócio da aplicação
- **Repository**: Interface com operações CRUD (Spring Data JPA)
- **Entity**: Modelos JPA mapeados para o banco de dados
- **DTO**: Data Transfer Objects para transferência entre camadas

---

## 📁 Estrutura do Projeto

```
finance/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── alos/finance/
│   │   │       ├── FinanceApplication.java      # Classe principal
│   │   │       ├── controller/                  # Endpoints REST
│   │   │       ├── service/                     # Lógica de negócio
│   │   │       ├── repository/                  # Acesso a dados
│   │   │       ├── entity/                      # Modelos de domínio
│   │   │       ├── dto/                         # Data Transfer Objects
│   │   │       └── exception/                   # Tratamento de exceções
│   │   └── resources/
│   │       ├── application.yaml                 # Configurações
│   │       ├── static/                          # Arquivos estáticos
│   │       └── templates/                       # Templates HTML
│   └── test/
│       └── java/alos/finance/
├── pom.xml                                      # Dependências Maven
├── mvnw / mvnw.cmd                              # Maven Wrapper
└── README.md                                    # Este arquivo
```

---

## 🚀 Como Executar

### 1. Clonar o Repositório

```bash
git clone <seu-repositorio-url>
cd finance
```

### 2. Configurar o Banco de Dados

```bash
psql -U postgres

CREATE DATABASE finance;
```

### 3. Atualizar `application.yaml`

```yaml
spring:
  application:
    name: finance
  datasource:
    url: jdbc:postgresql://localhost:5432/finance
    username: postgres
    password: sua_senha
    driver-class-name: org.postgresql.Driver
  jpa:
    hibernate:
      ddl-auto: update
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect

server:
  port: 8080
```

### 4. Executar

```bash
# Via Maven
mvn spring-boot:run

# Via JAR
mvn clean package
java -jar target/finance-0.0.1-SNAPSHOT.jar
```

A aplicação estará disponível em `http://localhost:8080`

---

## 🧪 Testes

```bash
# Executar todos os testes
mvn test

# Testes de uma classe específica
mvn test -Dtest=FinanceApplicationTests

# Com cobertura
mvn clean test jacoco:report
```

---

**Versão:** 0.0.1-SNAPSHOT | **Status:** Em Desenvolvimento 🚀
