# Hello API — Spring Boot REST API

A simple Spring Boot REST API with a Hello World endpoint.

## Requirements
- Java 17+
- Maven 3.6+

## Run Locally

```bash
./mvnw spring-boot:run
```

## Endpoints

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/api/hello` | Returns hello message |
| GET | `/api/hello?name=Vishal` | Returns personalized greeting |
| GET | `/api/health` | Health check |

## Example Responses

```bash
# Default
curl http://localhost:8080/api/hello
# {"message":"Hello, World!","status":"success"}

# With name param
curl http://localhost:8080/api/hello?name=Vishal
# {"message":"Hello, Vishal!","status":"success"}
```

## Build JAR

```bash
./mvnw clean package
java -jar target/hello-api-0.0.1-SNAPSHOT.jar
```
# Hello-Rest
