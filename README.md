# Intégration de Spring et Hibernate dans une Architecture Microservices

Projet Maven **microservice-product** illustrant l'intégration de **Spring Framework 5** et **Hibernate 5** avec une architecture en couches (Entity, DAO générique `IDao<T>`, Service transactionnel, Configuration Java).

## Structure du projet

```text
microservice-product/
├── pom.xml
└── src/main/
    ├── java/com/microservice/product/
    │   ├── config/
    │   │   ├── AppConfig.java
    │   │   ├── HibernateConfig.java
    │   │   └── TransactionConfig.java
    │   ├── dao/
    │   │   ├── IDao.java
    │   │   └── ProductDaoImpl.java
    │   ├── entity/
    │   │   └── Product.java
    │   ├── service/
    │   │   ├── ProductService.java
    │   │   └── ProductServiceImpl.java
    │   ├── MainApp.java
    │   └── TestHibernate.java
    └── resources/
        └── application.properties
```

## Prérequis

- JDK 8 ou supérieur
- Apache Maven
- MySQL (base de données `product_db`)

## Configuration

Modifier `microservice-product/src/main/resources/application.properties` selon vos identifiants MySQL :

```properties
jdbc.driver=com.mysql.cj.jdbc.Driver
jdbc.url=jdbc:mysql://localhost:3306/product_db?useSSL=false&serverTimezone=UTC
jdbc.username=root
jdbc.password=secret
```

## Exécution

```bash
cd microservice-product
mvn compile
mvn exec:java -Dexec.mainClass="com.microservice.product.TestHibernate"
mvn exec:java -Dexec.mainClass="com.microservice.product.MainApp"
```
