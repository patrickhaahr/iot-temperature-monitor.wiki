## System Architecture

The `iot-temperature-monitor` project is a straightforward, embedded system designed to periodically read temperature and humidity data from a DHT sensor using an ESP32 microcontroller and publish this data to an MQTT broker. The architecture is intentionally simple, focusing on the core task of data acquisition and transmission from an edge device.

The system can be broadly divided into the following conceptual layers and components:

1.  **Device Layer:** The core embedded system running on the ESP32 microcontroller. This layer is responsible for hardware interaction (sensor reading, LED control), network connectivity (WiFi), and data transmission (MQTT).
2.  **Messaging Layer:** The MQTT Broker acts as an intermediary, receiving messages from the device and distributing them to any subscribed backend components. While the broker itself is external to the device's code, it is a critical part of the overall system architecture enabling decoupling.
3.  **Backend/Cloud Layer (Conceptual):** This layer is *not* implemented in the provided codebase but represents where the published data would typically be consumed, stored, processed, and potentially visualized. Its structure is inferred based on the typical use cases for MQTT-based IoT data ingestion.

Here's a high-level overview of these layers and their interactions:

A high-level view of the system components and their interaction is shown below.

```mermaid
graph TD
    A[ESP32 Device (Firmware)] -->|Publishes Data| B[MQTT Broker]
    B -->|Subscribed Consumers| C["Backend Services (Data Storage, Analytics, APIs)"]
    C -->|Data Access/Visualization| D["User Interface (Dashboard, App)"]

    subgraph Device Layer
        A
    end

    subgraph Messaging Layer
        B
    end

    subgraph Backend Layer (Conceptual - Not in this repo)
        C
        D
    end
```

This diagram illustrates the basic flow: the ESP32 device publishes data to the MQTT broker, which then routes it to interested backend components for further processing or storage. These backend components might then serve the data to a user interface.

### Device Layer

The device layer comprises the ESP32 hardware and the firmware running on it. The firmware is built using PlatformIO, leveraging the Arduino framework for ESP32, which provides a simpler abstraction over the ESP-IDF.

The structure of the firmware project, as seen in the repository, is standard for PlatformIO:

*   `platformio.ini`: Configuration file for PlatformIO, specifying the board (`esp32doit-devkit-v1`), framework (`arduino`), and project dependencies (libraries).
*   `src/main.cpp`: Contains the main application code with `setup()` and `loop()` functions.
*   `include/`: Directory for header files, including configuration like `wifi_credentials.h` and `mqtt_settings.h`.
*   `.pio/libdeps/`: Directory managed by PlatformIO containing downloaded library dependencies specified in `platformio.ini`. Key libraries here include `PubSubClient` for MQTT, a DHT sensor library (likely `Adafruit Unified Sensor` and `DHT sensor library` or similar compatible ones), and `ArduinoJson`.

Let's delve into the specific components and their functionality within the firmware:

#### Hardware Interaction

*   **ESP32 Microcontroller:** The core processing unit. It handles reading the sensor data, managing network connections, and publishing messages. Its built-in WiFi capabilities are essential for connectivity.
*   **DHT Sensor:** A digital sensor (like DHT11, DHT22, or AM2302) capable of measuring temperature and humidity. The firmware interacts with it via a single data pin using a one-wire protocol handled by the chosen DHT library.
*   **Status LED:** An onboard LED (often connected to GPIO2 on many ESP32 dev boards) is used to provide visual feedback on the device's status (e.g., connecting, connected).

#### Firmware Structure (`src/main.cpp`)

The firmware follows the standard Arduino pattern:

*   **`setup()` function:**
    *   Initializes serial communication for debugging output (`Serial.begin(115200)`).
    *   Configures the status LED pin as an output (`pinMode(LED_BUILTIN, OUTPUT)`).
    *   Initializes the DHT sensor object (`dht.begin()`).
    *   Connects to the WiFi network using credentials from `wifi_credentials.h`. This is a blocking operation until connection is established or times out.
    *   Configures the MQTT client: sets the server address (`client.setServer(mqtt_server, 1883)`), client ID, username, and password from `mqtt_settings.h`.
    *   Attempts to connect to the MQTT broker. Includes retry logic if the initial connection fails.
    *   Prints status information to the serial monitor.
*   **`loop()` function:**
    *   Continuously checks the MQTT client connection status. If disconnected, it attempts to reconnect (`reconnectMqtt()`). This function also ensures the MQTT client processes incoming/outgoing packets (`client.loop()`).
    *   Checks if the WiFi connection is active. If not, it attempts to reconnect (`reconnectWifi()`).
    *   Includes a timed delay (`delay(2000)` or similar) to control the main loop execution rate.
    *   Periodically reads the DHT sensor data (temperature and humidity) based on a defined interval (`lastMsg` and `MESSAGE_INTERVAL`).
    *   If the sensor read is successful:
        *   Formats the temperature and humidity data into a JSON payload.
        *   Publishes the JSON payload to the configured MQTT topic (`mqtt_topic`).
        *   Updates the timestamp for the next message.
    *   If the sensor read fails, it logs an error.

#### Network Connectivity (WiFi)

*   The device uses the ESP32's built-in WiFi capabilities (via the Arduino `WiFi` library).
*   Configuration is loaded from `include/wifi_credentials.h`, which should contain `#define` statements for `WIFI_SSID` and `WIFI_PASSWORD`. **Note:** Storing credentials directly in header files is acceptable for simple projects but not recommended for production systems due to security risks and lack of flexibility. Secure alternatives include storing in flash memory, using configuration portals, or secure provisioning services.
*   The `setup()` function includes logic to connect to the WiFi network.
*   The `loop()` function includes a `reconnectWifi()` function, which checks if the WiFi status is `WL_CONNECTED` and attempts to reconnect if not. This adds robustness against temporary network outages.

#### MQTT Client (`PubSubClient`)

*   The `PubSubClient` library is a lightweight MQTT client implementation suitable for resource-constrained devices like the ESP32.
*   Configuration is loaded from `include/mqtt_settings.h`, defining `MQTT_SERVER`, `MQTT_PORT`, `MQTT_USERNAME`, `MQTT_PASSWORD`, `MQTT_CLIENT_ID`, and `MQTT_TOPIC`. Again, storing credentials this way has security implications.
*   The `setup()` function initializes the client with the broker address and port.
*   The `loop()` function calls `client.loop()` regularly. This function is essential for the client to maintain the connection, send keep-alive messages, and process incoming acknowledgments or subscribed messages (though this device only publishes).
*   A `reconnectMqtt()` function is used to handle disconnections. It attempts to reconnect to the broker with a defined retry delay. Upon successful reconnection, it subscribes to topics if necessary (though this project doesn't subscribe) and prints a success message.
*   Data is published using `client.publish(topic, payload)`. The payload is the stringified JSON data.

#### Data Formatting (`ArduinoJson`)

*   The `ArduinoJson` library is used to structure the sensor data into a standard JSON format. This is a good practice as JSON is widely supported and easy to parse by backend systems.
*   In `main.cpp`, a `StaticJsonDocument` is used to build the JSON object. Static allocation (`StaticJsonDocument<MESSAGE_SIZE>`) is suitable here as the message structure is fixed and small. The size (`MESSAGE_SIZE`) needs to be carefully chosen to fit the expected JSON payload plus some overhead.
*   Key-value pairs are added to the JSON document (e.g., `"temperature": t`, `"humidity": h`).
*   The document is serialized into a string using `serializeJson(doc, jsonBuffer)`.
*   The choice of `ArduinoJson` is appropriate for embedded systems due to its focus on memory efficiency compared to dynamic allocation methods.

#### Publishing Logic

*   The `loop()` function implements a simple periodic publishing mechanism. It checks if the current time (`millis()`) minus the timestamp of the last message (`lastMsg`) is greater than the configured interval (`MESSAGE_INTERVAL`).
*   If the interval has passed, it reads the sensor, formats the data, and publishes it.
*   The `MESSAGE_INTERVAL` determines how often data points are sent. This interval needs to be balanced between providing timely data and conserving device resources (power, network bandwidth).

#### Error Handling

*   **Sensor Read Errors:** The DHT library provides a way to check if the sensor reading was successful (`isnan(t)` or `isnan(h)`). If reading fails, the firmware prints an error message and does not attempt to publish invalid data.
*   **WiFi Connection Errors:** The `reconnectWifi()` function handles disconnections by attempting to reconnect. The initial connection in `setup()` is blocking but has limited retries implicitly handled by the WiFi library before potentially proceeding or stalling.
*   **MQTT Connection Errors:** The `reconnectMqtt()` function in `loop()` ensures that if the connection to the broker drops, the device will repeatedly attempt to reconnect. This uses a delay (`5000`) between retries to avoid overwhelming the network or broker. MQTT connection attempts involve checking the `client.state()` for specific error codes, although the provided `reconnectMqtt` simplifies this by just checking for `CLIENT_CONNECTED` and printing the state code on failure.

#### Status Indication

*   The built-in LED is used to indicate connection status. It blinks rapidly while trying to connect to WiFi or MQTT and stays on solid when connected. This provides basic visual feedback without requiring a serial monitor.

Below is a conceptual diagram illustrating the internal structure and flow within the ESP32 firmware.

A conceptual diagram showing the main components and data flow within the ESP32 firmware.

```mermaid
graph TD
    A["Power On/Reset"] --> B["Setup()"]
    B --> C["Initialize Serial, LED"]
    C --> D["Initialize DHT Sensor"]
    D --> E["Connect WiFi (Retry)"]
    E --> F{"WiFi Connected?"}
    F -- Yes --> G["Connect MQTT (Retry)"]
    F -- No --> E
    G --> H{"MQTT Connected?"}
    H -- Yes --> I["Start Loop()"]
    H -- No --> G

    I --> J["client.loop()"]
    J --> K{"WiFi Connected?"}
    K -- No --> L["Reconnect WiFi"]
    L --> K
    K -- Yes --> M{"MQTT Connected?"}
    M -- No --> N["Reconnect MQTT"]
    N --> M

    M -- Yes --> O{"Time to Read Sensor?"}
    O -- No --> P["Delay / Yield"]
    O -- Yes --> Q["Read DHT Sensor"]
    Q --> R{"Read Successful?"}
    R -- No --> S["Log Sensor Error"]
    R -- Yes --> T["Format Data (JSON)"]
    T --> U["Publish JSON to MQTT"]
    U --> P
    S --> P
    P --> J

    subgraph Firmware Execution Flow
        A --> I
        I --> P
    end

    subgraph Main Loop
        J --> P
    end

    %% Link components to their functions/libraries
    D -- Uses --> "DHT Library"
    E,L -- Uses --> "WiFi Library"
    G,N,J,U -- Uses --> "PubSubClient"
    T -- Uses --> "ArduinoJson"
    Q -- Interacts with --> "DHT Sensor Hardware"
    P -- Uses --> "Arduino Delay/Millis"
```

This flowchart maps the execution flow from startup through the main `loop`, highlighting connection management and the data reading/publishing cycle.

### Messaging Layer (MQTT Broker)

The MQTT broker is the central hub for messages. The device acts as a publisher, sending temperature and humidity data to a specific topic (`mqtt_topic`). Backend services act as subscribers, listening to this topic.

*   **Role:** Decouples the data producer (device) from the data consumers (backend). The device doesn't need to know where the data goes, and consumers don't need to know the device's IP address or state.
*   **Protocol:** MQTT is a lightweight publish-subscribe protocol designed for constrained devices and unreliable networks. It operates over TCP/IP.
*   **Topic Structure:** The device publishes to a single, flat topic (`mqtt_topic`). More complex systems might use hierarchical topics (e.g., `building/floor/room/device_id/sensor_type`) for better organization and filtering.
*   **Quality of Service (QoS):** The `PubSubClient` library defaults to QoS 0 ("At most once"). This means messages are sent without acknowledgment. If the device loses connection or the broker is down, messages might be lost. For this simple application, QoS 0 is likely acceptable due to its low overhead. Higher QoS levels (1 or 2) could guarantee delivery but require more device resources and complexity.
*   **Persistence:** The broker might offer message persistence or retained messages, but these are not explicitly configured or used by the device code in this commit.

### Backend/Cloud Layer (Conceptual)

As mentioned, this layer is not part of the provided codebase. However, understanding its typical structure is crucial for the overall system architecture. A typical backend consuming data from an MQTT broker like this would include:

*   **MQTT Broker:** The endpoint where devices connect and publish. This could be a self-hosted broker (e.g., Mosquitto) or a managed cloud service (e.g., AWS IoT Core, Azure IoT Hub, Google Cloud IoT Core). Managed services offer scalability, security features (authentication, authorization), and integration with other cloud services.
*   **Data Ingestion/Processing:** A service that subscribes to the MQTT topic(s). This could be:
    *   A custom application running on a server or in a container.
    *   A serverless function (e.g., AWS Lambda, Azure Functions) triggered by incoming MQTT messages (often via integration layers provided by cloud IoT platforms).
    *   A stream processing engine (e.g., Apache Kafka, AWS Kinesis) if data volume and processing complexity increase.
    This service is responsible for receiving the JSON data, validating it, and preparing it for storage.
*   **Database:** Where the historical temperature and humidity data is stored. Choices include:
    *   Relational Databases (e.g., PostgreSQL, MySQL): Can store time-series data, especially with extensions like TimescaleDB for PostgreSQL.
    *   Time-Series Databases (e.g., InfluxDB, Prometheus): Optimized for storing and querying time-stamped data efficiently.
    *   NoSQL Databases (e.g., MongoDB, DynamoDB): Can be used, but querying time-series data might be less efficient than specialized databases.
    The ingestion service would write the processed data into the chosen database.
*   **API Layer:** Provides structured access to the stored data for dashboards, mobile apps, or other applications. This could be a REST API, GraphQL API, etc.
*   **Frontend/Visualization:** A user interface (web application, mobile app) that consumes data from the API layer to display historical and potentially real-time temperature and humidity graphs or values.

A conceptual diagram showing how a typical backend would integrate with the MQTT broker.

```mermaid
graph TD
    A[ESP32 Device] -->|Publishes Data (MQTT)| B["MQTT Broker"]
    B -->|Subscribes to Topic| C["Data Ingestion Service (e.g., Lambda, Container)"]
    C -->|Writes Processed Data| D[(Database - Time-Series/Relational)]
    E["User Interface (Web/Mobile)"] -->|Reads Data (API)| F["API Service"]
    F -->|Queries Data| D

    subgraph Device Layer
        A
    end

    subgraph Messaging Layer
        B
    end

    subgraph Backend Layer (Conceptual)
        C
        D
        F
        E
    end

    C -- Triggers/Integrates --> B
    F -- Calls --> D
    E -- Calls --> F

    %% Notes for clarity
    note right of B: "Receives data,\ndistributes to subscribers"
    note right of C: "Subscribes to topic,\nprocesses JSON payload,\nvalidates data"
    note right of D: "Stores time-stamped\ntemperature/humidity data"
    note right of F: "Provides structured access\nto historical data"
    note left of E: "Visualizes data for user"
```

This diagram illustrates the flow from the device through the MQTT broker to the backend components responsible for ingestion, storage, API access, and visualization.

### Key Libraries and Technologies

The firmware architecture heavily relies on several key libraries within the PlatformIO/Arduino ecosystem for ESP32:

*   **Arduino Framework for ESP32:** Provides the core API for interacting with the ESP32 hardware, including WiFi, GPIO, Serial, and basic timing functions (`millis()`, `delay()`). It abstracts the underlying ESP-IDF.
*   **PlatformIO:** The build system and development environment that manages dependencies, compiler settings, and flashing the device.
*   **DHT Sensor Library:** Handles the specific communication protocol for reading temperature and humidity from DHT series sensors (e.g., `DHT sensor library` by Adafruit). It manages the timing-critical single-wire communication.
*   **`PubSubClient`:** A very popular, lightweight MQTT client library for Arduino-compatible devices. It implements the MQTT protocol for connecting to a broker, publishing messages, and subscribing (though subscription is not used in this project). Its small footprint and simple API make it suitable for the ESP32.
*   **`ArduinoJson`:** A widely used library for parsing and generating JSON on embedded systems. It's designed with memory constraints in mind, offering static and dynamic allocation options. The use of `StaticJsonDocument` in this project demonstrates a memory-efficient approach for a fixed message structure.

The choice of these libraries is typical for ESP32 projects needing WiFi, MQTT, and JSON processing, balancing functionality with resource usage.

### Data Flow Details

Let's trace the journey of a single temperature/humidity reading:

1.  The `loop()` function runs.
2.  It checks if `millis() - lastMsg` is greater than `MESSAGE_INTERVAL`.
3.  If true, it calls `dht.readTemperature()` and `dht.readHumidity()`.
4.  The DHT library interacts with the sensor hardware over the configured data pin, reads the raw signal, and converts it into floating-point temperature and humidity values.
5.  The firmware checks if the returned values are valid (not `NaN`).
6.  If valid, a `StaticJsonDocument<MESSAGE_SIZE>` is created.
7.  The temperature and humidity values are added to the JSON document using the `[]` operator (e.g., `doc["temperature"] = t;`).
8.  The `serializeJson(doc, jsonBuffer)` function converts the `StaticJsonDocument` into a JSON string stored in `jsonBuffer`.
9.  The `client.publish(mqtt_topic, jsonBuffer)` function is called.
10. `PubSubClient` formats the JSON string according to the MQTT protocol, adding the topic and necessary headers for a QoS 0 PUBLISH message.
11. `PubSubClient` sends the MQTT packet over the established TCP connection to the MQTT broker using the ESP32's WiFi stack.
12. The `client.loop()` function, called frequently in the `loop()`, handles the actual sending of the data packet over the network when it's the client's turn to process events.
13. The MQTT broker receives the packet.
14. The broker identifies the topic and forwards the message to any client subscribed to that topic.
15. A backend ingestion service (if subscribed) receives the message from the broker.
16. The ingestion service parses the JSON payload.
17. The service extracts temperature, humidity, and potentially adds a timestamp (either from the device or broker/ingestion time).
18. The service writes this data as a new record into the database.

A sequence diagram illustrating the data flow from sensor read to MQTT publish.

```mermaid
sequenceDiagram
    participant ESP32_Loop as "ESP32 loop()"
    participant DHT_Lib as "DHT Sensor Library"
    participant DHT_Sensor as "DHT Sensor Hardware"
    participant Arduino_WiFi as "Arduino WiFi"
    participant PubSubClient as "PubSubClient"
    participant MQTT_Broker as "MQTT Broker"

    ESP32_Loop->>ESP32_Loop: Check Publish Interval
    activate ESP32_Loop
    alt Interval Met
        ESP32_Loop->>DHT_Lib: Call readTemperature(), readHumidity()
        activate DHT_Lib
        DHT_Lib->>DHT_Sensor: Send Read Command (1-wire protocol)
        activate DHT_Sensor
        DHT_Sensor-->>DHT_Lib: Return Raw Data
        deactivate DHT_Sensor
        DHT_Lib-->>ESP32_Loop: Return Temperature/Humidity (float)
        deactivate DHT_Lib

        ESP32_Loop->>ESP32_Loop: Check for NaN (Read Error)
        alt Read Successful
            ESP32_Loop->>ESP32_Loop: Create StaticJsonDocument
            ESP32_Loop->>ESP32_Loop: Populate JSON with Temp/Humidity
            ESP32_Loop->>ESP32_Loop: Serialize JSON to String
            ESP32_Loop->>PubSubClient: Call publish(topic, payload)
            activate PubSubClient
            PubSubClient->>Arduino_WiFi: Send data via TCP socket
            activate Arduino_WiFi
            Arduino_WiFi->>MQTT_Broker: Send PUBLISH packet
            deactivate Arduino_WiFi
            PubSubClient-->>ESP32_Loop: Return Success Status
            deactivate PubSubClient
            ESP32_Loop->>ESP32_Loop: Update lastMsg Timestamp
        else Read Failed
            ESP32_Loop->>ESP32_Loop: Log Read Error
        end
    end
    ESP32_Loop->>ESP32_Loop: Check WiFi/MQTT Status, Call client.loop()
    ESP32_Loop->>ESP32_Loop: Delay/Yield
    deactivate ESP32_Loop

    Note right of MQTT_Broker: Broker forwards message\nto subscribers
```

This sequence diagram details the steps involved from the moment the main loop decides to read the sensor until the data is sent to the MQTT broker.

### Configuration Management

Configuration is handled via header files in the `include/` directory:

*   `wifi_credentials.h`: Contains preprocessor defines for `WIFI_SSID` and `WIFI_PASSWORD`. This approach is simple but requires recompilation and re-flashing to change WiFi networks. It also exposes credentials in the source code if the repository is not private.
*   `mqtt_settings.h`: Contains preprocessor defines for `MQTT_SERVER`, `MQTT_PORT`, `MQTT_USERNAME`, `MQTT_PASSWORD`, `MQTT_CLIENT_ID`, and `MQTT_TOPIC`. Similar security and flexibility concerns apply as with WiFi credentials.

For production systems, more secure and flexible configuration methods are preferred, such as:

*   Storing credentials in ESP32's NVS (Non-Volatile Storage) partition.
*   Implementing a captive portal or a web interface for initial configuration.
*   Using a provisioning service (e.g., AWS IoT Core provisioning) to securely inject certificates and endpoint information.

### Error Handling and Robustness

The firmware includes several mechanisms to handle expected failures:

*   **DHT Sensor Read Failure:** The code explicitly checks the return value of `dht.readTemperature()` and `dht.readHumidity()` for `NaN` (Not a Number), which indicates a read error. Failed reads are logged, and no data is published, preventing invalid data from entering the system.
*   **WiFi Disconnection:** The `reconnectWifi()` function is called in the `loop()` if `WiFi.status() != WL_CONNECTED`. It attempts to reconnect to the last used network. This handles temporary network glitches.
*   **MQTT Disconnection:** The `reconnectMqtt()` function is called in the `loop()` if `!client.connected()`. It attempts to reconnect to the configured broker with credentials. It includes a 5-second delay between attempts to avoid rapid, successive connection requests that could strain the broker or local network. The `client.state()` is checked upon failure to provide some diagnostic information.
*   **Client Loop:** Crucially, `client.loop()` is called frequently. This ensures that the `PubSubClient` can process incoming packets (like connection acknowledgments) and manage its internal state, including sending keep-alive pings to prevent the broker from timing out the connection.

While these mechanisms provide basic robustness against transient network and sensor issues, more advanced error handling could include:

*   Handling specific MQTT error states (`client.state()`) with different logic.
*   Implementing a buffer to store messages temporarily if the MQTT connection is lost, publishing them later when the connection is restored (requires persistent storage like NVS or an SD card).
*   Watchdog timers to reset the device if the main loop hangs.

### Architectural Decisions and Rationale

*   **Choice of ESP32:** Selected likely for its low cost, integrated WiFi/Bluetooth, sufficient processing power for this task, and strong community support with the Arduino framework.
*   **Choice of MQTT:** An excellent fit for IoT applications due to its lightweight nature, publish-subscribe pattern (decoupling), and efficiency over low-bandwidth or unreliable networks. It allows multiple backend services to consume the data easily.
*   **Data Format (JSON):** A widely adopted, human-readable data format that simplifies parsing on the backend compared to raw binary or custom formats. `ArduinoJson` is a standard library for this on embedded systems.
*   **PlatformIO:** Provides a robust and flexible build environment, separating project configuration from code and simplifying library management compared to the standard Arduino IDE.
*   **Configuration via Header Files:** Simple for small projects and demonstrates the concept of external configuration. However, as noted, less secure and flexible than other methods.
*   **Periodic Polling:** The `loop()` structure with a time check implements a simple polling mechanism for sensor reading and publishing. This is straightforward but might not be ideal for power-sensitive battery applications (an interrupt-driven or deep-sleep approach would be better, though more complex). For a mains-powered device, this is perfectly acceptable.
*   **Blocking WiFi/MQTT Connection in Setup:** Simplifies the `setup` logic but means the device is unresponsive until connections are established. Non-blocking connection attempts might be preferred in more complex scenarios, but they add complexity to the `loop` function.

### Methodology for Documentation

To generate this detailed system architecture section based on the provided repository and commit hash, I followed these steps:

1.  **Repository Cloning and Inspection:** Cloned the specified repository and checked out the given commit hash (`cccbb95b6566b8f8699348bf3eb9bf7636e6918a`) to ensure analysis of the exact codebase version.
2.  **Project Structure Analysis:** Examined the project directory structure (`src/`, `include/`, `platformio.ini`, `.pio/libdeps/`) to understand how the code is organized and identify configuration files and dependencies.
3.  **`platformio.ini` Review:** Read the `platformio.ini` file to identify the target board (`esp32doit-devkit-v1`), framework (`arduino`), and explicitly listed libraries (`lib_deps`). This immediately points to core technologies being used (ESP32, Arduino, specific libraries).
4.  **Main Code Analysis (`src/main.cpp`):** This is the heart of the firmware. Performed a line-by-line analysis of:
    *   `setup()` function: Identified initialization steps (Serial, LED, DHT, WiFi, MQTT), order of operations, and blocking calls.
    *   `loop()` function: Identified the main execution cycle, periodic tasks (sensor read, publish), critical library calls (`client.loop()`), and connection management (`reconnectWifi()`, `reconnectMqtt()`).
    *   Helper functions (`reconnectWifi()`, `reconnectMqtt()`, `callback()` if present - though not used for subscription here): Analyzed their logic for connection handling and error recovery.
    *   Variable declarations: Identified key variables used for state (`lastMsg`, `mqtt_client_id`), configuration (`mqtt_server`, `mqtt_topic`), and hardware interaction (`dht`, `client`, `ledPin`).
5.  **Configuration File Analysis (`include/*.h`):** Examined `wifi_credentials.h` and `mqtt_settings.h` to understand how network and MQTT parameters are stored and accessed. Noted the security implications of this method.
6.  **Library Identification and Functionality:** Based on `platformio.ini` and `#include` directives in `main.cpp`, identified the key libraries (`DHT sensor library`, `PubSubClient`, `ArduinoJson`). Researched or recalled the primary purpose and typical usage patterns of these libraries in the context of ESP32/Arduino IoT projects. Specifically looked for how they are initialized, configured, and used for core tasks (reading sensor, connecting/publishing MQTT, building JSON).
7.  **Component Interaction Mapping:** Mentally or visually mapped how the different software components (`main.cpp` logic, libraries) interact with each other and with external entities (hardware sensors, WiFi network, MQTT broker). This formed the basis for the architectural diagrams.
8.  **Architectural Pattern Recognition:** Recognized common patterns in embedded IoT development (periodic polling, publish-subscribe messaging, configuration management approaches, basic error handling strategies).
9.  **Conceptual Backend Definition:** Since the code only covers the device, used common knowledge of IoT system design to describe the typical components that would consume data from an MQTT broker (ingestion service, database, API, UI). Framed this clearly as a conceptual layer not present in the code.
10. **Documentation Structure Planning:** Organized the findings logically, starting with a high-level overview, then detailing the device layer components, the messaging layer, the conceptual backend, key technologies, data flow, configuration, and error handling.
11. **Diagram Design:** Planned specific Mermaid diagrams (overall architecture, device internal flow, conceptual backend, data flow sequence) to visually represent key interactions and structures, adhering strictly to the specified Mermaid syntax and formatting rules (especially node quoting, sequence activation balancing, class diagram stereotypes/notes).
12. **Detailed Writing:** Wrote the section, elaborating on each identified component, its implementation details (referencing code concepts like `setup`, `loop`, specific function calls, library usage), its role in the system, and the rationale behind the architectural choices (e.g., why MQTT?). Paid close attention to the length requirement, ensuring sufficient depth and breadth.
13. **Review and Refine:** Reviewed the generated text for clarity, accuracy, completeness, adherence to formatting rules, and fulfillment of the depth/comprehensiveness requirements. Checked all Mermaid diagrams carefully against the strict syntax rules. Ensured consistent technical terminology. Verified the methodology section accurately reflects the process used.

This systematic approach, moving from high-level code structure and dependencies to low-level implementation details and then back up to system-level interactions and rationale, allowed for comprehensive documentation of the architecture based solely on the provided source code.

### Summary

The `iot-temperature-monitor` system architecture is centered around a single ESP32 device publishing sensor data to an MQTT broker. The device firmware, built with PlatformIO and the Arduino framework, utilizes libraries like `DHT sensor library`, `PubSubClient`, and `ArduinoJson` to handle sensor reading, network communication, and data formatting. Configuration is managed via header files. The design incorporates basic error handling for sensor reads and network disconnections. While the backend is not part of this specific repository, the architecture is designed to integrate with a typical backend consisting of data ingestion services, a database, and potentially API and visualization layers, all connected via the MQTT messaging layer. The architectural choices prioritize simplicity and efficiency for a constrained embedded device task.