
# Spring Boot Maven Docker Demo

This is a simple Spring Boot application that prints **"Hello World!"** when opened in a browser.  
It can be built and run using **Maven**, **Docker**, or **Jenkins**.

---

## Run Locally (Maven)

### Build the JAR
```bash
mvn clean package
```

### Run the application
```bash
java -jar target/springboot-maven-docker-demo-1.0.0.jar
```

## 🐳 Run with Docker
### Build Docker image

```bash
docker build -t springboot-maven-demo .
```
### Run container

```bash
docker run -p 8080:8080 springboot-maven-demo
```

### Verify 

```bash

http://localhost:8080

```
