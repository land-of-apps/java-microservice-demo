# Service A

This service runs on port 8080 and calls `service-b`.

## How to Run

1.  Make sure `service-b` is running.
2.  Run the service: `java -jar target/service-a-1.0-SNAPSHOT.jar`
3.  Test the service: `curl http://localhost:8080`
