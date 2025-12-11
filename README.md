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

## AppMap Recording

To record the execution of a service with AppMap, use the `appmap` Maven profile.
This profile configures the `spring-boot-maven-plugin` to attach the AppMap Java agent.

**1. Build the project (if not already built):**
```bash
mvn clean install
```

**2. Run Service B with AppMap agent:**
```bash
mvn spring-boot:run -Pappmap -f service-b/pom.xml
```

**3. Run Service A with AppMap agent:**
```bash
mvn spring-boot:run -Pappmap -f service-a/pom.xml
```

**Optional: Specify a custom AppMap agent path:**
If the AppMap agent is not located at `~/.appmap/lib/java/appmap.jar`, you can specify its path:
```bash
mvn spring-boot:run -Pappmap -Dappmap.agent.path=/path/to/your/appmap.jar -f service-b/pom.xml
```

After running the services and making requests, AppMap files will be generated in `service-a/tmp/appmap` and `service-b/tmp/appmap` (or the configured output directory in their respective `appmap.yml` files, if they exist).

### Working with IntelliJ IDEA

This guide explains how to open, run, and record both microservices in IntelliJ IDEA, treating them as if they were in separate repositories.

**1. Opening Projects in a Single IntelliJ Window**

-   **Open service-a:**
    -   From the IntelliJ welcome screen, select **Open**.
    -   Navigate to `microservice-demo/service-a` and select its `pom.xml` file. This will open `service-a` as a new IntelliJ project window.
-   **Add service-b as a module:**
    -   In the IntelliJ window for `service-a`, go to **File -> Project Structure...** (Ctrl+Alt+Shift+S or Cmd+;).
    -   In the Project Structure dialog, select **Modules** on the left.
    -   Click the **+** button above the modules list and select **Import Module**.
    -   Navigate to `microservice-demo/service-b` and select its `pom.xml` file. Click **OK**.
    -   Follow the prompts to import it as a Maven module. Ensure that "Import Maven projects automatically" is checked, or manually import it after adding. Click **OK** to close the Project Structure dialog.
    -   Now both `service-a` and `service-b` will appear as modules within the same IntelliJ window.

**2. Running with AppMap Recording**

To run both services with AppMap enabled, you need to activate the `appmap` Maven profile and create a run configuration for each service.

-   **Activate the `appmap` Profile:**
    -   Open the **Maven** tool window (**View -> Tool Windows -> Maven**).
    -   In the Maven tool window, click the **Profiles** button (or find the "Profiles" section).
    -   Check the box next to **appmap**. This will enable the profile for all Maven goals run from within the IDE.

-   **Start the Services:**
    -   In the Maven tool window, expand **service-a -> Plugins -> spring-boot**.
    -   Double-click the `spring-boot:run`.
    -   Repeat the process for **service-b**.

**3. Generating and Viewing AppMaps**

-   **Trigger a Recording:**
    -   Once both services are running, open a web browser and navigate to `http://localhost:8080`. This request to `service-a` will trigger a call to `service-b`, generating traces for both.

-   **View the AppMaps:**
    -   Open the **AppMap** tool window in IntelliJ (**View -> Tool Windows -> AppMap**).
    -   You will see new AppMaps appear under `service-a` and `service-b`. Opening the map for the `http://localhost:8080` request will show the full sequence diagram.

-   **Analyze with Navie:**
    -   Open the Navie chat and ask a specific question about the cross-service interaction, such as: "**Describe the sequence of HTTP requests and method calls that occur between Service A and Service B, and highlight any significant data transfers.**" Navie will use the data from both AppMaps to provide a comprehensive answer.
