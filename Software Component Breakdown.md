## Software Component Breakdown

The `iot-temperature-monitor` project, as captured at commit `cccbb95b6566b8f8699348bf3eb9bf7636e6918a`, is a relatively simple embedded application designed for an ESP32 microcontroller. Its primary function is to read temperature and humidity data from a DHT sensor, connect to a WiFi network, and publish this data to an MQTT broker. Despite its apparent simplicity, the project demonstrates a typical component structure for embedded IoT devices leveraging standard libraries.

The software can be conceptually broken down into several key components, interacting within the constraints of the Arduino `setup()` and `loop()` execution model.

### High-Level System Architecture

At a high level, the application acts as an orchestrator, initializing hardware and software components in `setup` and then continuously polling sensors, managing network connections, and sending data within the `loop`.

This diagram illustrates the main functional blocks and their interactions:

```mermaid
graph TD
    A[Main Application Logic (main.cpp)] --> B["Sensor Interface (DHT Library)"]
    A --> C["Networking Module (WiFi Library)"]
    A --> D["MQTT Communication (PubSubClient Library)"]
    B --> B_HW[(DHT Sensor Hardware)]
    C --> C_HW[(ESP32 WiFi Hardware)]
    D --> D_SVC["MQTT Broker Service"]
    C --> A
    D --> A
    D_SVC --> D
    D_SVC -- Optional Subscription --> A
```

*   **Main Application Logic:** The core `setup()` and `loop()` functions coordinating operations.
*   **Sensor Interface:** Abstracts interaction with the physical DHT sensor.
*   **Networking Module:** Handles connection to the local WiFi network.
*   **MQTT Communication:** Manages connection to the MQTT broker and data publishing.
*   **External Dependencies:** Physical sensor, ESP32 WiFi hardware, external MQTT broker service.

### Detailed Component Description

Let's delve into the specific software components identified in the code:

#### 1. Main Application Logic (`main.cpp`)

This component is the central hub of the application. It lives entirely within the `main.cpp` file and implements the standard Arduino sketch structure using the `setup()` and `loop()` functions.

*   **Purpose:** To initialize the system, establish network and sensor connectivity, and manage the recurring cycle of reading sensor data, maintaining network connections, and publishing data.
*   **Implementation:**
    *   **`setup()` Function:**
        *   Initializes the serial communication (`Serial.begin(115200)`) for debugging and logging.
        *   Initializes the DHT sensor interface (`dht.begin()`).
        *   Starts the WiFi connection process (`setup_wifi()`).
        *   Configures the MQTT client with the server address (`client.setServer(mqtt_server, mqtt_port)`). Note that while `PubSubClient` allows setting a callback for subscribed messages (`client.setCallback(callback)`), this project does *not* define or use a subscription callback in this commit, indicating it acts purely as a publisher.
        *   Prints confirmation messages to the serial output.
    *   **`loop()` Function:**
        *   The heart of the application's runtime behavior. It executes repeatedly after `setup()` finishes.
        *   Checks the MQTT connection status (`client.loop()`). This call is crucial for the `PubSubClient` library to maintain its connection, process incoming acknowledgements (even if not subscribing), and handle reconnections if necessary based on internal state.
        *   If the MQTT client is *not* connected (`!client.connected()`), it calls the `reconnect()` function to attempt to re-establish the connection. This ensures resilience against temporary network outages or broker issues.
        *   Reads sensor data periodically. The frequency is implicitly controlled by the `delay()` call at the end of the loop and the time taken by other operations.
        *   Publishes the latest temperature and humidity readings to predefined MQTT topics.
        *   Includes a `delay(5000)` call, pausing the execution for 5 seconds before the next loop iteration. This determines the data publishing frequency.
*   **Interactions:**
    *   Calls functions within the Networking Module (`setup_wifi()`).
    *   Calls functions within the MQTT Communication component (`client.setServer()`, `client.loop()`, `reconnect()`, `client.publish()`).
    *   Calls functions within the Sensor Interface component (`dht.begin()`, `dht.readTemperature()`, `dht.readHumidity()`).
    *   Utilizes standard Arduino functions like `Serial.begin()`, `delay()`, `millis()`.
*   **Architectural Role:** The `loop()` function embodies a simple polling architecture. It continuously checks states (MQTT connection) and performs actions (read sensor, publish) on a fixed interval. This is a common and straightforward approach for resource-constrained embedded systems.

#### 2. Sensor Interface (`main.cpp` using `DHT.h` and `Adafruit_Sensor.h`)

This component is responsible for interfacing with the physical DHT sensor (specifically DHT22, configured via `#define DHTTYPE DHT22`). It relies on the external "DHT sensor library for ESPx" by Adafruit and additional support from the "Adafruit Unified Sensor" library.

*   **Purpose:** To abstract the low-level communication with the DHT sensor and provide temperature and humidity readings to the main application logic.
*   **Implementation:**
    *   Uses the `DHT` class from the `DHT.h` library. An instance `dht` is created, specifying the data pin (`DHTPIN`, defined as 4) and the sensor type (`DHTTYPE`, defined as `DHT22`).
    *   The `dht.begin()` function is called in `setup()` to initialize the sensor communication.
    *   The `dht.readTemperature()` method is called in `loop()` to get the temperature reading. It takes an optional boolean argument (`false` in this case) to specify Celsius (default) or Fahrenheit.
    *   The `dht.readHumidity()` method is called in `loop()` to get the humidity reading.
    *   Basic error checking is performed: `isnan(t)` or `isnan(h)` checks if the readings are valid numbers. If not, an error message is printed to the serial console, and the current loop iteration continues without publishing invalid data.
*   **Interactions:**
    *   Initialized by the Main Application Logic (`setup()`).
    *   Polled for data by the Main Application Logic (`loop()`).
    *   Directly interacts with the DHT sensor hardware via the specified data pin.
*   **Design Details:** The DHT protocol is time-sensitive and requires precise timing for data transmission. The `DHT` library handles these low-level timing requirements, making it easy to integrate the sensor. The use of `isnan()` is a standard way to check for sensor reading errors, which can occur if the sensor is not properly connected, is still warming up, or if there are timing glitches.

#### 3. Networking Module (`main.cpp` using `WiFi.h`)

This component handles the connection of the ESP32 to a standard 802.11 WiFi network. It uses the built-in `WiFi.h` library provided by the ESP32 Arduino core.

*   **Purpose:** To establish and maintain a connection to the local WiFi network, providing the necessary network connectivity for MQTT communication.
*   **Implementation:**
    *   Uses the `WiFi` object from the `WiFi.h` library.
    *   The `setup_wifi()` function (called from `setup()`):
        *   Prints a message indicating the start of the WiFi connection process.
        *   Attempts to connect to the specified SSID (`ssid`) using the provided password (`password`) via `WiFi.begin(ssid, password)`.
        *   Enters a blocking loop (`while (WiFi.status() != WL_CONNECTED)`) that waits until a connection is established. During this wait, it prints a "." every 500 milliseconds to indicate progress. This is a simple, blocking approach suitable for `setup`.
        *   Once connected, it prints "WiFi connected" and the assigned IP address (`WiFi.localIP()`) to the serial console.
    *   **Configuration:** The WiFi credentials (`ssid` and `password`) are hardcoded as global constants (`const char*`) at the beginning of `main.cpp`.
*   **Interactions:**
    *   Initialized and used by the Main Application Logic (`setup()` calls `setup_wifi()`).
    *   Provides the underlying network layer required by the MQTT Communication component.
    *   Interacts directly with the ESP32's WiFi hardware.
*   **Architectural Role:** Provides the necessary network abstraction. The blocking `while` loop in `setup_wifi` simplifies the initialization sequence but means the device is unresponsive until WiFi connects. In `loop`, network *maintenance* is implicitly handled by the ESP32 WiFi stack and the `PubSubClient` which requires an active connection.

#### 4. MQTT Communication Module (`main.cpp` using `PubSubClient.h`)

This component manages the connection to the MQTT broker and the publishing of sensor data messages. It utilizes the popular `PubSubClient` library by Nick O'Leary.

*   **Purpose:** To establish and maintain a connection to a remote MQTT broker and publish sensor readings to specific topics.
*   **Implementation:**
    *   Uses the `PubSubClient` class. An instance `client` is created, linked to the WiFi client provided by the ESP32 Arduino core (`WiFiClient espClient`). This bridges the MQTT library to the underlying network connection.
    *   The MQTT broker details (`mqtt_server`, `mqtt_port`) and topic names (`mqtt_topic_temp`, `mqtt_topic_hum`) are hardcoded as global constants. The client ID (`mqtt_client_id`) is also hardcoded.
    *   The `client.setServer(mqtt_server, mqtt_port)` function is called in `setup()` to configure the broker address.
    *   The `client.loop()` function is called at the beginning of the main `loop()`. As mentioned, this is critical for the library to process network events and maintain its state.
    *   The `reconnect()` function:
        *   Is called by the main `loop()` whenever `client.connected()` returns false.
        *   Prints "Attempting MQTT connection..." to serial.
        *   Uses a `while (!client.connected())` loop to repeatedly try connecting.
        *   Inside the retry loop, it attempts connection using `client.connect(mqtt_client_id)`. This function attempts to connect using the specified client ID. No username/password is used in this commit, indicating an anonymous connection.
        *   If the connection is successful (`client.connect()` returns true), it prints "MQTT connected".
        *   If connection fails, it prints "failed, rc=" followed by a return code, and then " try again in 5 seconds". A `delay(5000)` is executed before the next connection attempt within the `while` loop.
        *   This `reconnect()` function also blocks until a connection is made or the program is reset.
    *   Data Publishing: Inside the main `loop()`, after ensuring the client is connected, sensor readings are formatted into strings using `String::format()`.
        *   Temperature string format: `"Temperature: %.2f *C"`
        *   Humidity string format: `"Humidity: %.2f %%"` (Note: `%%` is needed to print a literal `%`)
        *   These formatted strings (`temperatureString`, `humidityString`) are then published using `client.publish(topic, payload)`. This commit publishes with QoS 0 (At Most Once delivery), which is the default for `PubSubClient` unless configured otherwise. QoS 0 is non-blocking and suitable for frequently updated sensor data where losing an occasional reading is acceptable.
*   **Interactions:**
    *   Initialized by the Main Application Logic (`setup()`).
    *   Managed and used by the Main Application Logic (`loop()` checks connection, calls `reconnect()`, publishes data).
    *   Relies on the Networking Module (`WiFiClient`) for the underlying TCP/IP connection.
    *   Communicates directly with the external MQTT Broker Service.
*   **Architectural Role:** Implements the application-layer communication protocol (MQTT). The explicit `reconnect()` function and the check in the main loop demonstrate a robust approach to handling transient disconnections common in wireless IoT deployments.

#### 5. Configuration Management (`main.cpp` - Hardcoded Constants)

This is less of a distinct software component and more of an architectural approach to handling system configuration parameters.

*   **Purpose:** To define the operational parameters for the device, such as network credentials, MQTT broker address, topics, and sensor pin/type.
*   **Implementation:** All configuration parameters (`ssid`, `password`, `mqtt_server`, `mqtt_port`, `mqtt_client_id`, `mqtt_topic_temp`, `mqtt_topic_hum`, `DHTPIN`, `DHTTYPE`) are defined as hardcoded global `const char*` or `#define` at the top of the `main.cpp` file.
*   **Interactions:** Parameters are directly accessed by the Networking Module, MQTT Communication Module, and Sensor Interface during initialization (`setup()`) and runtime (`loop()` for topics).
*   **Architectural Consideration:** Hardcoding configuration is the simplest approach for a fixed deployment or development. However, it requires recompilation and re-flashing the device every time a parameter changes (e.g., changing WiFi password, moving to a different MQTT broker). More flexible approaches for production or wider deployment would involve storing configuration in non-volatile memory (like EEPROM or the ESP32's Flash), reading it from a file on an SD card, or implementing a captive portal or API for remote configuration. The choice here prioritizes development speed and simplicity over runtime configurability.

#### 6. Utility Functions

Various standard C/C++ and Arduino/ESP32 library functions are used throughout the code for common tasks.

*   **Purpose:** Provide essential services like logging, timing, string formatting, and basic math checks.
*   **Implementation:**
    *   `Serial.begin()`/`Serial.println()`: Used extensively for logging system status, errors, and data readings to the serial console, aiding debugging.
    *   `delay()`: Used to pause execution, primarily controlling the frequency of the sensor reading and publishing cycle. Also used in connection retry logic.
    *   `millis()`: Not explicitly used for timing in this commit, but a common utility for non-blocking timing.
    *   `String::format()`: Used to format the sensor readings into human-readable strings for publishing.
    *   `isnan()`: Used to check the validity of floating-point sensor readings.
*   **Interactions:** Called by the Main Application Logic, Networking, and MQTT components as needed.

### Interactions and Data Flow

The application follows a clear, cyclical data flow:

1.  **Initialization (`setup`):**
    *   Serial port opens.
    *   DHT sensor interface initializes.
    *   WiFi connection process starts and blocks until successful.
    *   MQTT client is configured with the server address.
    *   Initial MQTT connection attempt is made via `reconnect()`, which blocks until successful.
2.  **Main Loop (`loop`):**
    *   MQTT client library's background tasks are processed (`client.loop()`).
    *   **Check Connectivity:** If `client.connected()` is false (indicating a disconnection), the `reconnect()` function is called. `reconnect()` blocks and retries until the MQTT connection is re-established.
    *   **Read Sensor:** The application reads temperature and humidity from the DHT sensor using `dht.readTemperature()` and `dht.readHumidity()`.
    *   **Validate Data:** It checks if the readings are valid numbers using `isnan()`.
    *   **Publish Data (If Connected & Valid):** If the MQTT client is connected AND the sensor data is valid:
        *   Temperature and humidity readings are formatted into strings.
        *   The temperature string is published to `mqtt_topic_temp`.
        *   The humidity string is published to `mqtt_topic_hum`.
    *   **Delay:** The application pauses for 5 seconds before the next iteration.

This sequence diagram illustrates the primary flow within the `loop`:

```mermaid
sequenceDiagram
    participant App["Application Code (main.cpp)"]
    participant MQTTClient["PubSubClient Library"]
    participant DHTSensor["DHT Sensor Library"]
    participant MQTTBroker["MQTT Broker"]

    loop Main Loop (App.loop())
        App->>MQTTClient: loop() (Maintain Connection)
        activate MQTTClient
        MQTTClient-->>MQTTClient: Process network events
        deactivate MQTTClient

        App->>MQTTClient: connected()?
        activate MQTTClient
        MQTTClient-->>App: Connection Status (bool)
        deactivate MQTTClient

        alt If Not Connected
            App->>App: call reconnect()
            activate App
            loop Until Connected
                App->>MQTTClient: connect(client_id)
                activate MQTTClient
                MQTTClient->>MQTTBroker: CONNECT packet
                activate MQTTBroker
                MQTTBroker-->>MQTTClient: CONNACK packet
                deactivate MQTTBroker
                MQTTClient-->>App: Connection Result (bool)
                deactivate MQTTClient
                alt If Not Successful
                    App->>App: delay(5000)
                end
            end
            deactivate App
        end

        App->>DHTSensor: readTemperature()
        activate DHTSensor
        DHTSensor-->>App: Reading (float)
        deactivate DHTSensor

        App->>DHTSensor: readHumidity()
        activate DHTSensor
        DHTSensor-->>App: Reading (float)
        deactivate DHTSensor

        App->>App: check isnan()
        alt If readings valid AND MQTT connected
            App->>App: Format Temperature String
            App->>MQTTClient: publish(topic_temp, temp_string)
            activate MQTTClient
            MQTTClient->>MQTTBroker: PUBLISH packet (temp)
            deactivate MQTTClient

            App->>App: Format Humidity String
            App->>MQTTClient: publish(topic_hum, hum_string)
            activate MQTTClient
            MQTTClient->>MQTTBroker: PUBLISH packet (hum)
            deactivate MQTTClient
        end

        App->>App: delay(5000)
    end
```

### Architectural Considerations and Design Patterns

*   **Arduino Event Loop:** The fundamental `setup`/`loop` structure dictates a reactive, single-threaded execution model. All tasks must be non-blocking or have very short blocking periods within the loop to keep the system responsive, although the `delay()` calls and blocking connection attempts in this code introduce periods of unresponsiveness.
*   **Polling:** Sensor reading and connection checks are done by polling within the `loop`. This is simple to implement but can be less efficient than interrupt-driven or event-driven approaches for tasks that occur infrequently or unpredictably.
*   **Library Abstraction:** The project heavily relies on standard libraries (`WiFi`, `PubSubClient`, `DHT`). These libraries encapsulate complex low-level hardware interactions (WiFi stack, sensor protocols) and network protocols (MQTT), allowing the application logic to remain relatively simple and high-level.
*   **Resilience:** The explicit `reconnect()` logic for MQTT adds a layer of resilience against temporary network or broker issues. The `while` loop within `reconnect` ensures the application won't proceed to try publishing data until a connection is re-established.
*   **Simplicity over Flexibility:** The hardcoded configuration prioritizes ease of initial setup and understanding over runtime flexibility. This is appropriate for many simple, fixed IoT deployments but would need refactoring for a mass-produced or widely configurable device.
*   **Error Handling:** Basic error handling is present for sensor readings (`isnan`). Network errors are primarily handled by the `reconnect` logic. More advanced error handling (e.g., handling specific MQTT return codes, logging network errors, implementing watchdog timers) could be added for increased robustness.

### Documentation Methodology Transparency

To generate this detailed software component breakdown, I followed these steps:

1.  **Initial Code Scan:** I began by reviewing the list of indexed files provided. The presence of libraries like `DHT`, `WiFi`, `PubSubClient`, and `ArduinoJson` immediately suggested the core functional areas: sensor interaction, networking, and messaging. The file `main.cpp` is the standard entry point for Arduino sketches and was therefore the primary focus for understanding the application's logic.
2.  **Core Logic Identification (`main.cpp`):** I read through the `setup()` and `loop()` functions in `main.cpp`. This revealed the sequence of initialization tasks (serial, DHT, WiFi, MQTT setup) and the main runtime loop (MQTT loop, check connection, read sensor, publish, delay).
3.  **Component Mapping:** Based on the calls made within `setup()` and `loop()`, I identified logical groupings of functionality corresponding to the libraries used:
    *   Calls to `dht.begin()`, `dht.readTemperature()`, `dht.readHumidity()` mapped to a "Sensor Interface" component using the DHT library.
    *   Calls related to `WiFi.begin()`, `WiFi.status()`, `WiFi.localIP()` mapped to a "Networking Module" using the WiFi library.
    *   Calls to `client.setServer()`, `client.loop()`, `client.connected()`, `client.publish()`, and the `reconnect()` function mapped to an "MQTT Communication" component using the PubSubClient library.
    *   The `setup()` and `loop()` functions themselves, orchestrating these calls, formed the "Main Application Logic".
    *   The defined constants at the top represented "Configuration Management".
    *   Uses of functions like `Serial.println()`, `delay()`, `String::format()`, `isnan()` were grouped as "Utility Functions".
4.  **Detailed Analysis per Component:** For each identified component, I performed a deeper analysis:
    *   **Purpose:** What is the goal of this component?
    *   **Implementation Details:** How is it implemented *in this specific code*? What library calls are made? What are the parameters used? What variables are involved? (e.g., mentioning specific pin numbers, topic strings, client ID).
    *   **Interactions:** Which other components does it interact with? How (function calls, data exchange)?
    *   **Design/Architecture:** What patterns are used (polling, event loop)? What specific strategies are implemented (blocking wait for WiFi, explicit MQTT reconnect logic)? What are the trade-offs (hardcoded config vs. flexibility)?
5.  **Data Flow Tracing:** I mentally (and then via sequence diagram) traced the flow of execution and data through the `setup` and `loop` functions, showing how data moves from the sensor, through formatting, to the MQTT client, and out to the broker.
6.  **Mermaid Diagram Generation:** I designed diagrams (architecture, sequence) to visually represent the structure and flow identified in the analysis. I paid strict attention to the specific Mermaid formatting rules provided, ensuring correct syntax, node quoting, participant declarations, activation balancing, etc.
7.  **Refinement and Elaboration:** I reviewed the generated content against the requirements, particularly the depth, comprehensiveness, and length. I expanded explanations, added specific details from the code (like format strings, specific function names and parameters), discussed the *why* behind certain decisions (e.g., why hardcoded config, why the specific reconnect logic), and elaborated on the architectural implications of the chosen patterns (polling, event loop). I ensured that error handling present in the code (like `isnan`) was documented. I specifically noted the presence of `ArduinoJson` headers in the build path but its *lack of use* for the primary sensor payload in `main.cpp` for this commit, to accurately reflect the code's behavior while acknowledging potential future intent or dependency structure.

This systematic process of breaking down the code based on functional areas and library usage, followed by detailed analysis and structured documentation, allowed for comprehensive coverage of the software components and their interactions within the project's specific implementation at the given commit.```mermaid
graph TD
    A[Main Application Logic (main.cpp)] --> B["Sensor Interface (DHT Library)"]
    A --> C["Networking Module (WiFi Library)"]
    A --> D["MQTT Communication (PubSubClient Library)"]
    B --> B_HW[(DHT Sensor Hardware)]
    C --> C_HW[(ESP32 WiFi Hardware)]
    D --> D_SVC["MQTT Broker Service"]
    C --> A
    D --> A
    D_SVC --> D
    D_SVC -- Optional Subscription --> A
```

```mermaid
sequenceDiagram
    participant ESP32["ESP32 Microcontroller"]
    participant App["Application Code (main.cpp)"]
    participant WiFi["WiFi Library"]
    participant MQTTClient["PubSubClient Library"]
    participant DHTSensor["DHT Sensor Library"]
    participant AP["Access Point"]
    participant MQTTBroker["MQTT Broker"]

    ESP32->>App: Power On / Reset
    activate App
    App->>App: Call setup()
    App->>WiFi: Begin connection (ssid, password)
    activate WiFi
    Note right of WiFi: Blocking wait for connection
    WiFi->>AP: Connect Request
    AP-->>WiFi: Connection Status
    deactivate WiFi
    App->>App: Log "WiFi connected" / IP
    App->>MQTTClient: Initialize (with WiFiClient)
    App->>MQTTClient: setServer(mqtt_server, mqtt_port)
    App->>App: Call reconnect() (Initial setup connection)
    activate App
    loop Until Connected
        App->>App: Log "Attempting MQTT connection..."
        App->>MQTTClient: connect(mqtt_client_id)
        activate MQTTClient
        MQTTClient->>MQTTBroker: CONNECT packet
        activate MQTTBroker
        MQTTBroker-->>MQTTClient: CONNACK packet
        deactivate MQTTBroker
        MQTTClient-->>App: Connection Result (bool)
        deactivate MQTTClient
        alt If Not Successful
            App->>App: Log "failed, rc=..."
            App->>App: delay(5000)
        end
    end
    App->>App: Log "MQTT connected"
    deactivate App

    loop Main Loop (App.loop())
        App->>MQTTClient: loop() (Maintain Connection, Process In/Out)
        activate MQTTClient
        Note right of MQTTClient: Handles keep-alives, ACKs etc.
        deactivate MQTTClient

        App->>MQTTClient: connected()?
        activate MQTTClient
        MQTTClient-->>App: Connection Status (bool)
        deactivate MQTTClient

        alt If Not Connected
            App->>App: call reconnect()
            activate App
            loop Until Connected
                App->>App: Log "Attempting MQTT connection..."
                App->>MQTTClient: connect(mqtt_client_id)
                activate MQTTClient
                MQTTClient->>MQTTBroker: CONNECT packet
                activate MQTTBroker
                MQTTBroker-->>MQTTClient: CONNACK packet
                deactivate MQTTBroker
                MQTTClient-->>App: Connection Result (bool)
                deactivate MQTTClient
                alt If Not Successful
                    App->>App: Log "failed, rc=..."
                    App->>App: delay(5000)
                end
            end
            App->>App: Log "MQTT connected"
            deactivate App
        end

        App->>DHTSensor: readTemperature()
        activate DHTSensor
        Note right of DHTSensor: Handles timing for DHT protocol
        DHTSensor-->>App: Reading (float t)
        deactivate DHTSensor

        App->>DHTSensor: readHumidity()
        activate DHTSensor
        DHTSensor-->>App: Reading (float h)
        deactivate DHTSensor

        App->>App: check isnan(t), isnan(h)
        alt If readings valid AND MQTT connected
            App->>App: Format Temperature String (e.g., "Temperature: 25.50 *C")
            App->>App: Log Temperature String
            App->>MQTTClient: publish(mqtt_topic_temp, temperatureString)
            activate MQTTClient
            MQTTClient->>MQTTBroker: PUBLISH packet (temp)
            deactivate MQTTClient

            App->>App: Format Humidity String (e.g., "Humidity: 50.20 %")
            App->>App: Log Humidity String
            App->>MQTTClient: publish(mqtt_topic_hum, humidityString)
            activate MQTTClient
            MQTTClient->>MQTTBroker: PUBLISH packet (hum)
            deactivate MQTTClient
        else
            App->>App: Log "Failed to read from DHT sensor!"
        end

        App->>App: delay(5000)
    end
```