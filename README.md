# Microservice Demo

This project is a simple demonstration of two cooperating microservices built with Java and Spring Boot.

## Services

*   **service-a**: A service that runs on port 8080 and calls `service-b`.
*   **service-b**: A simple service that runs on port 8081 and returns a message.

## How to Run

1.  Build the project: `mvn clean install`
2.  Open two separate terminals.
3.  In the first terminal, run `service-b`: `java -jar service-b/target/service-b-1.0-SNAPSHOT.jar`
4.  In the second terminal, run `service-a`: `java -jar service-a/target/service-a-1.0-SNAPSHOT.jar`
5.  Test the services by running: `curl http://localhost:8080`
