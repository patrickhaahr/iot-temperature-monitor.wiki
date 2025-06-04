## Web Server and API Endpoints

The `iot-temperature-monitor` project relies on a central web server component to act as the intermediary between the IoT device(s) and client applications (like a potential web UI). This server is responsible for receiving temperature and humidity data transmitted by the devices, storing it persistently, and serving this historical data to clients upon request through a defined set of API endpoints.

This section provides an in-depth look at the web server's architecture, the technologies employed, the specific API endpoints it exposes, their implementation details, and the underlying design considerations.

### Technology Stack

The web server is built using the following core technologies:

*   **Node.js:** Asynchronous, event-driven JavaScript runtime. Node.js is well-suited for I/O-bound tasks like handling multiple incoming HTTP requests and interacting with a database concurrently, which is typical for a web server receiving data from multiple devices and serving multiple clients. Its non-blocking nature allows it to handle many connections efficiently without requiring a high number of threads, making it a good fit for moderately scaled applications.
*   **Express.js:** A minimalist web application framework for Node.js. Express simplifies the process of building web servers and APIs by providing robust routing, middleware support, and HTTP utility methods. Its unopinionated nature allows for flexibility in structuring the application.
*   **PostgreSQL:** A powerful, open-source relational database system. PostgreSQL is used for persistent storage of the temperature and humidity readings. Its reliability, ACID compliance, and support for various data types (including timestamp with time zone) make it a solid choice for storing time-series data like environmental readings.
*   **`pg`:** A non-blocking PostgreSQL client for Node.js. This library provides an interface to connect to and interact with the PostgreSQL database from the Node.js server. It supports features like connection pooling, prepared statements, and asynchronous query execution, which are crucial for performance and security.
*   **`dotenv`:** A zero-dependency module that loads environment variables from a `.env` file into `process.env`. This is used for managing configuration settings such as database connection credentials and server port, keeping sensitive information out of the codebase and making deployment easier across different environments.

### Server Architecture and Setup

The server application follows a typical layered architecture, separating concerns into routing, database interaction, and configuration management.

1.  **Configuration:** The server loads configuration from environment variables, primarily using `dotenv`. This includes database connection parameters (host, port, database name, user, password) and the port on which the server should listen for HTTP requests. This approach enhances security and flexibility.
2.  **Database Connection:** A connection pool to the PostgreSQL database is established using the `pg` library. Connection pooling is essential for performance in a server environment as it avoids the overhead of establishing a new database connection for every incoming request. Connections are managed by the pool, which reuses existing connections, significantly reducing latency and resource consumption. The connection pool is typically initialized once when the server starts.
3.  **Express Application:** An Express application instance is created.
4.  **Middleware:** Essential middleware is configured:
    *   `express.json()`: This built-in Express middleware is used to parse incoming requests with JSON payloads. It populates the `req.body` property with the parsed JSON object. This is crucial for handling the data sent by the IoT device via `POST` requests.
5.  **Routing:** API routes are defined and attached to the Express application. The project organizes routes using `express.Router()`, typically separating them into dedicated files (`server/routes/temperature.js` in this case). The `/api` base path is often used for versioning or simply namespacing the API endpoints. The main `index.js` file mounts these route modules using `app.use('/api', temperatureRoutes);`.
6.  **Server Activation:** The Express application starts listening on the configured port, making it ready to accept incoming HTTP connections.

A high-level architectural diagram illustrating the server's position within the system:

```mermaid
graph TD
    IoT_Device["IoT Device"] -->|Sends Data (POST /api/temperature)| Web_Server["Web Server (Node.js/Express)"]
    Client_App["Client Application (Web UI, etc.)"] -->|Requests Data (GET /api/temperatures)| Web_Server
    Web_Server -->|Queries/Inserts Data (pg)| Database["Database (PostgreSQL)"]
```

### Database Schema

The server interacts with a PostgreSQL database primarily containing a table to store the sensor readings. Based on the `seed.sql` file at the specified commit, the relevant table schema is:

```sql
CREATE TABLE temperatures (
    id SERIAL PRIMARY KEY,
    temperature FLOAT NOT NULL,
    humidity FLOAT NOT NULL,
    timestamp TIMESTAMP WITH TIME ZONE NOT NULL,
    device_id TEXT NOT NULL
);
```

*   `id`: A unique serial identifier for each record, automatically generated.
*   `temperature`: The temperature reading (as a floating-point number).
*   `humidity`: The humidity reading (as a floating-point number).
*   `timestamp`: The time at which the reading was taken, stored with time zone information. This is critical for correctly ordering and filtering time-series data.
*   `device_id`: An identifier for the device that recorded the reading. This allows distinguishing data from multiple deployed devices.

The server's database interaction logic (`server/db/index.js`) sets up a connection pool that route handlers then use to execute queries against this table. Parameterized queries are used (`$1`, `$2`, etc.) to prevent SQL injection vulnerabilities by separating the SQL command from the values being inserted or queried.

Let's represent the `temperatures` table structure conceptually as a class for clarity in diagrams:

```mermaid
classDiagram
    class TemperatureReading {
        +int id
        +float temperature
        +float humidity
        +timestamp timestamp
        +string device_id
    }
```

### API Endpoints

The web server exposes the following API endpoints:

#### `POST /api/temperature`

*   **Purpose:** This endpoint is designed to receive temperature and humidity data from the IoT device(s). It is the primary interface for devices to report their sensor readings to the server.
*   **Method:** `POST`
*   **URL:** `/api/temperature`
*   **Request Body:** Expects a JSON object containing the sensor data. Based on the device's likely payload structure and the database schema, the expected format is:
    ```json
    {
        "temperature": 25.5,
        "humidity": 60.2,
        "timestamp": "2023-10-27T10:00:00.000Z", // ISO 8601 format recommended
        "deviceId": "esp32-001"
    }
    ```
    *   `temperature` (float): The recorded temperature value.
    *   `humidity` (float): The recorded humidity value.
    *   `timestamp` (string): The timestamp when the reading was taken. It's crucial for devices to send a timestamp (ideally synchronized, e.g., via NTP on the device) rather than relying solely on the server's reception time to account for potential network delays. ISO 8601 format is standard and recommended for easy parsing.
    *   `deviceId` (string): A unique identifier for the device sending the data.
*   **Implementation Details:**
    *   The `express.json()` middleware parses the incoming JSON body.
    *   The route handler extracts `temperature`, `humidity`, `timestamp`, and `deviceId` from `req.body`.
    *   **Validation:** Basic presence checks might be performed, although robust type and range validation might be limited in a simple project. The database schema (e.g., `FLOAT NOT NULL`) provides some level of validation during insertion.
    *   **Database Insertion:** The server executes an `INSERT` query into the `temperatures` table using the data received. Parameterized queries (`INSERT INTO temperatures (temperature, humidity, timestamp, device_id) VALUES ($1, $2, $3, $4)`) are used with the `pg` client to prevent SQL injection. The `timestamp` string from the request body is directly used, assuming it's in a format that PostgreSQL can parse into `TIMESTAMP WITH TIME ZONE`.
    *   **Response:**
        *   If insertion is successful, the server typically responds with a `201 Created` status code and potentially the newly created record's ID or a success message.
        *   If validation fails or a database error occurs (e.g., constraint violation, connection issue), the server should respond with an appropriate error status code (e.g., `400 Bad Request` for validation errors, `500 Internal Server Error` for database issues) and an error message in the response body.
*   **Code Flow (Conceptual - `server/routes/temperature.js` handler for POST):**

    ```javascript
    // Inside temperature.js route handler for POST /api/temperature
    const { temperature, humidity, timestamp, deviceId } = req.body;

    // Basic validation (can be expanded)
    if (temperature === undefined || humidity === undefined || !timestamp || !deviceId) {
        return res.status(400).json({ error: 'Missing required fields' });
    }

    try {
        const query = 'INSERT INTO temperatures (temperature, humidity, timestamp, device_id) VALUES ($1, $2, $3, $4) RETURNING id';
        const values = [temperature, humidity, timestamp, deviceId];
        const result = await db.query(query, values); // db is the pg pool

        res.status(201).json({ id: result.rows[0].id, message: 'Data inserted successfully' });

    } catch (err) {
        console.error('Database insert error:', err);
        res.status(500).json({ error: 'Failed to save data to database', details: err.message });
    }
    ```
*   **Sequence Diagram (Device Sending Data):** This diagram illustrates the interaction flow when an IoT device sends data to the server.

    ```mermaid
    sequenceDiagram
        participant Device as "IoT Device"
        participant Server as "Web Server (Node.js/Express)"
        participant DB as "PostgreSQL Database"

        Device->>+Server: POST /api/temperature\n{ temperature, humidity, timestamp, deviceId }
        activate Server
        Server->>Server: Parse JSON Body
        Server->>Server: Validate Data
        Server->>+DB: INSERT INTO temperatures (...)\nVALUES ($1, $2, $3, $4)
        activate DB
        DB-->>-Server: Success / Error Result
        deactivate DB
        alt Successful Insertion
            Server-->>-Device: 201 Created\n{ id: ..., message: "Success" }
        else Database Error or Validation Failed
            Server-->>-Device: 400 / 500 Error\n{ error: ... }
        end
        deactivate Server
    ```

#### `GET /api/temperatures`

*   **Purpose:** This endpoint allows client applications to retrieve historical temperature and humidity data stored in the database. Clients can request data based on time ranges, device IDs, and limit the number of results.
*   **Method:** `GET`
*   **URL:** `/api/temperatures`
*   **Query Parameters:** Data retrieval can be filtered and limited using query parameters in the URL (e.g., `/api/temperatures?deviceId=esp32-001&start=2023-10-26T00:00:00Z&end=2023-10-27T23:59:59Z&limit=100`):
    *   `deviceId` (string, optional): Filter results to a specific device.
    *   `start` (string, optional): Filter results to readings taken after or at this timestamp (inclusive). Expects a parseable timestamp format (e.g., ISO 8601).
    *   `end` (string, optional): Filter results to readings taken before or at this timestamp (inclusive). Expects a parseable timestamp format.
    *   `limit` (integer, optional): Limit the number of results returned. Useful for pagination or retrieving only recent data.
*   **Implementation Details:**
    *   The route handler accesses query parameters via `req.query`.
    *   **Parameter Parsing and Validation:** Query parameters are parsed (e.g., `limit` to an integer) and validated. Timestamp strings need to be checked for validity.
    *   **Database Query Construction:** A base `SELECT` query (`SELECT id, temperature, humidity, timestamp, device_id FROM temperatures`) is constructed.
    *   `WHERE` clauses are conditionally added based on the presence of `deviceId`, `start`, and `end` query parameters. Parameterized queries are used for all parameter values to prevent SQL injection.
    *   An `ORDER BY timestamp ASC` clause is typically added to retrieve data in chronological order.
    *   A `LIMIT` clause is added if the `limit` query parameter is provided and is a valid number.
    *   **Database Execution:** The constructed `SELECT` query is executed using the `pg` client.
    *   **Response:**
        *   If the query is successful, the server responds with a `200 OK` status code and a JSON array containing the retrieved records. If no data matches the criteria, an empty array `[]` is returned.
        *   If parameter validation fails, a `400 Bad Request` is returned.
        *   If a database error occurs, a `500 Internal Server Error` is returned.
*   **Code Flow (Conceptual - `server/routes/temperature.js` handler for GET):**

    ```javascript
    // Inside temperature.js route handler for GET /api/temperatures
    const { deviceId, start, end, limit } = req.query;
    const values = [];
    const whereClauses = [];
    let paramIndex = 1;

    // Build WHERE clauses and values array dynamically
    if (deviceId) {
        whereClauses.push(`device_id = $${paramIndex++}`);
        values.push(deviceId);
    }
    if (start) {
        // Basic timestamp validation/parsing might be needed
        whereClauses.push(`timestamp >= $${paramIndex++}`);
        values.push(start); // Assume pg can parse string timestamp
    }
    if (end) {
        // Basic timestamp validation/parsing might be needed
        whereClauses.push(`timestamp <= $${paramIndex++}`);
        values.push(end); // Assume pg can parse string timestamp
    }

    let query = 'SELECT id, temperature, humidity, timestamp, device_id FROM temperatures';
    if (whereClauses.length > 0) {
        query += ' WHERE ' + whereClauses.join(' AND ');
    }

    query += ' ORDER BY timestamp ASC'; // Chronological order

    if (limit && !isNaN(parseInt(limit))) {
       query += ` LIMIT $${paramIndex++}`;
       values.push(parseInt(limit));
    }

    try {
        const result = await db.query(query, values); // db is the pg pool

        // Format timestamps if necessary (pg returns Date objects by default)
        const formattedData = result.rows.map(row => ({
            id: row.id,
            temperature: row.temperature,
            humidity: row.humidity,
            timestamp: row.timestamp.toISOString(), // Convert Date object to ISO string
            deviceId: row.device_id
        }));

        res.status(200).json(formattedData);

    } catch (err) {
        console.error('Database select error:', err);
        res.status(500).json({ error: 'Failed to retrieve data from database', details: err.message });
    }
    ```
*   **Sequence Diagram (Client Fetching Data):** This diagram illustrates the interaction flow when a client requests data from the server.

    ```mermaid
    sequenceDiagram
        participant Client as "Client Application"
        participant Server as "Web Server (Node.js/Express)"
        participant DB as "PostgreSQL Database"

        Client->>+Server: GET /api/temperatures?params
        activate Server
        Server->>Server: Parse Query Parameters
        Server->>Server: Validate Parameters
        Server->>Server: Construct SQL Query
        Server->>+DB: SELECT ... FROM temperatures\nWHERE ... ORDER BY ... LIMIT ...
        activate DB
        DB-->>-Server: Result Set (rows) / Error
        deactivate DB
        Server->>Server: Format Results (e.g., Timestamps)
        alt Successful Retrieval (0 or more rows)
            Server-->>-Client: 200 OK\n[ { id, temp, humid, ts, devId }, ... ]
        else Database Error or Parameter Error
            Server-->>-Client: 400 / 500 Error\n{ error: ... }
        end
        deactivate Server
    ```

### Design Considerations and Patterns

*   **RESTful Principles:** The API attempts to adhere to RESTful principles by using standard HTTP methods (`POST` for creating resources, `GET` for retrieving resources) and resource-based URLs (`/temperature`, `/temperatures`). It uses standard HTTP status codes to indicate the outcome of requests (`200 OK`, `201 Created`, `400 Bad Request`, `500 Internal Server Error`).
*   **Layering:** While not strictly enforced with dedicated controller/service layers in this project structure, there is a separation between the routing logic (handling incoming requests and sending responses in `temperature.js`) and the database interaction logic (encapsulated within the `db` module). This separation makes the code more organized and testable.
*   **Asynchronous Operations:** Node.js's inherent asynchronous nature, combined with the `async`/`await` syntax, is leveraged for database operations. This allows the server to perform non-blocking I/O, handling other incoming requests while waiting for database queries to complete. The `pg` library is designed to work asynchronously, fitting well into this model.
*   **Configuration Management:** Using environment variables (`dotenv`) for configuration is a standard and recommended practice. It externalizes configuration from the code, making it easier to manage different settings for development, testing, and production environments without code changes.
*   **Error Handling:** Basic error handling is implemented within route handlers using `try...catch` blocks to catch potential errors during database operations or validation. Errors are logged on the server side, and an appropriate HTTP status code and JSON error message are returned to the client. More sophisticated error handling (e.g., a global error middleware) could be implemented for a larger application.
*   **Scalability:** The use of Node.js with Express and a connection pool for the database provides a reasonable foundation for handling a moderate load. For higher scalability, considerations like load balancing, database replication, and potentially migrating to a time-series database or a message queue for ingesting data from many devices would be necessary.
*   **Security:** The use of parameterized queries with `pg` is the primary defense against SQL injection, which is critical when building dynamic database queries based on user/device input. However, the API lacks authentication or authorization, meaning any client can send data to the `/api/temperature` endpoint or retrieve data from `/api/temperatures`. For production use, especially in untrusted environments, implementing API key authentication for the device and user authentication/authorization for data retrieval would be essential. Input validation is basic and could be strengthened (e.g., ensuring `temperature` and `humidity` are indeed numbers, validating timestamp formats more strictly).

### Methodology for Documentation

To generate this detailed section on the web server and API endpoints, the following methodology was applied by analyzing the provided Git repository and commit:

1.  **Identify Server Entry Point:** Locate the main server file where the application is initialized. This was identified as `server/index.js`.
2.  **Analyze Server Setup:** Examine `index.js` to understand how the server is configured:
    *   What libraries are included (Express, pg, dotenv)?
    *   How is middleware configured (`express.json`, etc.)?
    *   How is the database connection established (`server/db/index.js`) and managed (pooling)?
    *   How are routes mounted (`app.use`)?
    *   What port does the server listen on?
3.  **Discover API Routes:** Identify files containing route definitions, typically within a `routes` directory (`server/routes/temperature.js`). Analyze these files to find defined endpoints using `router.get()`, `router.post()`, etc.
4.  **Examine Route Handlers:** For each discovered endpoint:
    *   Determine the HTTP method (`GET`, `POST`).
    *   Determine the URL path.
    *   Analyze the request handling logic:
        *   How is input received (e.g., `req.body` for POST, `req.query` for GET)?
        *   What data is expected (JSON structure for POST, query parameters for GET)?
        *   Is any input validation performed?
        *   How does it interact with the database (`db.query`)?
        *   What SQL queries are executed (INSERT for POST, SELECT for GET)? Note column names and query structure.
        *   How is the database response handled?
        *   What is the format of the server's response (JSON)?
        *   What HTTP status codes are used for success and error?
        *   Is error handling implemented (`try...catch`)?
5.  **Analyze Database Interaction Code:** Review the database setup file (`server/db/index.js`) to understand how the connection pool is configured and exported for use by route handlers.
6.  **Inspect Database Schema:** Examine the database schema definition (e.g., `server/db/seed.sql`) to understand the table structure used for storing the data (table name, column names, data types, constraints). This is crucial for understanding the data expected by the POST endpoint and returned by the GET endpoint.
7.  **Synthesize and Structure:** Organize the findings logically, starting with the overall architecture and technologies, then detailing each API endpoint individually. Describe the request/response formats, implementation steps, and error handling for each. Include explanations of underlying technologies (Node.js async, Express middleware, pg pooling, parameterized queries) and design choices (environment variables, basic layering).
8.  **Create Diagrams:** Based on the identified components (IoT Device, Server, Database, Client) and the interaction flows (POST data, GET data), design relevant Mermaid diagrams (Architecture, Sequence). Represent the database table structure as a Class Diagram.
9.  **Refine and Elaborate:** Flesh out the descriptions with technical details, explaining *why* certain approaches are taken (e.g., why connection pooling, why parameterized queries). Ensure comprehensive coverage of all identified significant aspects related to the web server and API. Add a section on security considerations and potential improvements.
10. **Format:** Apply Markdown formatting (headers, lists, code blocks, tables if necessary) and adhere strictly to the Mermaid diagram syntax and placement rules. Review for clarity, accuracy, and completeness, ensuring the target length and depth requirements are met.

This systematic process, focusing on the code's structure and the function of each component involved in handling HTTP requests and database interactions, allowed for the extraction and detailed documentation of the web server and API endpoints.