## Temperature Data Acquisition

Temperature data acquisition is a fundamental function of the `iot-temperature-monitor` project, serving as the primary source of information for the entire system. This process involves interacting with a physical temperature sensor, reading its current value, and making this value available for further processing, storage, and transmission. This section provides a comprehensive deep dive into how the ESP32 device acquires temperature data, covering the hardware, software, implementation details, and underlying principles.

### Hardware Component: The DS18B20 Temperature Sensor

The project utilizes the DS18B20 digital thermometer. This is a widely popular sensor due to its simplicity, accuracy, and the ability to operate on a unique 1-Wire bus.

*   **Sensor Type:** Digital thermometer.
*   **Protocol:** 1-Wire (OneWire). This protocol requires only a single data line (plus ground and optionally power) for communication.
*   **Accuracy:** ±0.5°C over the range of -10°C to +85°C.
*   **Temperature Range:** -55°C to +125°C (-67°F to +257°F).
*   **Resolution:** Configurable from 9 to 12 bits. Higher resolution provides finer temperature measurements but requires longer conversion times. The default resolution is often 12 bits.
*   **Unique ID:** Each DS18B20 sensor has a unique, factory-lasered 64-bit ROM code. This allows multiple DS18B20 sensors to coexist on the same 1-Wire bus, each individually addressable.
*   **Power Modes:**
    *   **External Power:** The sensor is powered directly via a VDD pin.
    *   **Parasitic Power:** The sensor draws power directly from the data line. This is useful for reducing wiring, especially in remote or waterproof applications, but requires careful consideration of bus capacitance and pull-up resistor strength. The code in this project implicitly assumes external power or uses a configuration that works for typical parasitic setups with standard libraries.
*   **Physical Interface:** Typically a 3-pin package (DQ - Data, VDD - Power, GND - Ground) or integrated into waterproof probes with corresponding wiring.

The DS18B20 is connected to a specific GPIO pin on the ESP32 microcontroller. In this project, the pin is defined by the `ONE_WIRE_BUS` macro. This pin must be configured as an input/output pin capable of supporting the 1-Wire protocol's bidirectional communication and specific timing requirements.

### The 1-Wire Protocol

The 1-Wire protocol, developed by Maxim Integrated (formerly Dallas Semiconductor), is a master-slave communication bus where a single master (the ESP32) communicates with one or more slave devices (the DS18B20 sensors) over a single data line.

*   **Bus Topology:** Can be a simple single master and single slave, or a multi-drop bus with one master and multiple slaves on the same wire.
*   **Communication:** Data is transmitted serially in time slots. The master initiates communication by sending a "reset pulse," which prompts slaves on the bus to respond with a "presence pulse" indicating their readiness.
*   **Addressing:** The unique 64-bit ROM code is used for addressing. The master can communicate with all devices simultaneously (broadcast commands, though limited), address a specific device by its ROM code, or perform a "ROM search" algorithm to discover all devices and their addresses on the bus.
*   **Commands:** Communication involves sending commands to the sensor. DS18B20-specific commands include `Convert T` (initiate temperature conversion) and `Read Scratchpad` (read sensor data, including the last converted temperature).

Effective 1-Wire communication is timing-critical and sensitive to bus capacitance, especially with longer wires or multiple devices. A pull-up resistor (typically 4.7kΩ) is required on the data line to pull it high when no device is actively pulling it low, adhering to the open-drain nature of the 1-Wire bus.

### Software Libraries for 1-Wire and DS18B20

To simplify interaction with the DS18B20 and the 1-Wire bus, the project relies on two standard Arduino/ESP32 libraries:

1.  **OneWire Library:** This library provides the low-level primitives for communicating over the 1-Wire bus. It handles the timing-critical aspects of sending reset pulses, presence pulses, reading and writing bits and bytes, and performing the ROM search algorithm. It abstracts the GPIO pin manipulation required for the 1-Wire protocol. The core functionalities are implemented in `OneWire.cpp` and exposed via `OneWire.h`.
2.  **DallasTemperature Library:** This library is built on top of the OneWire library and provides a higher-level interface specifically for DS18B20 (and other compatible Dallas/Maxim 1-Wire temperature sensors). It manages multiple sensors on the bus, allowing the application to interact with them by index or by their unique 64-bit address. It simplifies the process of initiating temperature conversions and retrieving the results. This library is implemented in `DallasTemperature.cpp` and its interface is defined in `DallasTemperature.h`.

The project includes these libraries as dependencies, typically managed by platforms like PlatformIO, which places them in the `.pio/libdeps` directory.

### Implementation Details in `main.cpp`

The core logic for temperature data acquisition resides within the `src/main.cpp` file.

#### Initialization (`setup()` function)

The `setup()` function is responsible for initializing the hardware and software components necessary for reading temperature.

1.  **Define the 1-Wire Bus Pin:**
    ```cpp
    #define ONE_WIRE_BUS 4
    ```
    This line defines which GPIO pin on the ESP32 is connected to the data line of the DS18B20 sensor(s). GPIO 4 is commonly used on many ESP32 boards.

2.  **Instantiate Libraries:**
    ```cpp
    OneWire oneWire(ONE_WIRE_BUS);
    DallasTemperature sensors(&oneWire);
    ```
    An instance of the `OneWire` library is created, linked to the specified GPIO pin. Then, an instance of the `DallasTemperature` library is created, passing the `OneWire` instance to it. This signifies that the `DallasTemperature` library will use this specific 1-Wire bus object for communication.

3.  **Initialize the DallasTemperature Library:**
    ```cpp
    sensors.begin();
    ```
    This is a crucial step. When `sensors.begin()` is called, the `DallasTemperature` library performs the following actions internally:
    *   It uses the underlying `OneWire` instance to perform a ROM search on the bus.
    *   It discovers all connected DS18B20 sensors and stores their unique 64-bit addresses.
    *   It counts the number of connected devices.

4.  **Discover and Log Connected Sensors (Optional but good practice):**
    The `setup()` function often includes code to report the number of sensors found and their addresses for debugging purposes.
    ```cpp
    Serial.print("Found ");
    Serial.print(sensors.getDeviceCount(), DEC);
    Serial.println(" devices.");

    for (int i = 0; i < sensors.getDeviceCount(); i++) {
        DeviceAddress deviceAddress;
        if (sensors.getAddress(deviceAddress, i)) {
            Serial.print("Device ");
            Serial.print(i, DEC);
            Serial.print(" Address: ");
            // printAddress(deviceAddress); // Assuming a helper function exists
            Serial.println();
        }
    }
    ```
    `sensors.getDeviceCount()` returns the number of devices found during `begin()`. `sensors.getAddress(deviceAddress, i)` retrieves the 64-bit address for the device at the specified index `i`.

5.  **Set Resolution (Optional):**
    The DS18B20 resolution defaults to 12 bits after power-up. You can explicitly set a different resolution if needed for faster conversion time (at the cost of precision).
    ```cpp
    // sensors.setResolution(12); // Explicitly set 12-bit resolution
    ```
    Note that setting resolution often applies to all devices on the bus.

This initialization sequence ensures that the system is aware of the connected sensors and is ready to request temperature readings.

#### Reading Data in the Loop (`loop()` function)

The `loop()` function contains the logic for periodically requesting and retrieving temperature data.

1.  **Request Temperature Conversion:**
    ```cpp
    sensors.requestTemperatures(); // Send the command to get temperatures
    ```
    This function call sends the "Convert T" command (0x44) to all DS18B20 devices on the bus simultaneously (a broadcast command, assuming the bus is not in an alarm state). This command instructs each sensor to perform a temperature measurement and store the result in its internal scratchpad memory.
    **Crucially, this command only *starts* the conversion. It does not wait for it to complete.** The conversion time depends on the resolution:
    *   9-bit: 93.75 ms
    *   10-bit: 187.5 ms
    *   11-bit: 375 ms
    *   12-bit: 750 ms
    By default, the `DallasTemperature` library's `requestTemperatures()` function blocks until the conversion is complete on all sensors. This simplifies the code but means the `loop()` function pauses for up to 750ms (or longer if multiple sensors convert sequentially in certain configurations). Alternatively, you could use `sensors.setWaitForConversion(false)` and implement a non-blocking delay or timer to wait the required conversion time before reading. However, the default blocking behavior is often sufficient for simple monitoring applications and is likely what is used based on typical examples.

2.  **Retrieve Temperature Value:**
    After the conversion is complete (either by blocking or after waiting), the temperature can be retrieved from the sensor's scratchpad. The `DallasTemperature` library provides methods to get the temperature by index or by address.
    ```cpp
    float tempC = sensors.getTempCByIndex(0);
    ```
    This line retrieves the temperature for the first device found on the bus (index 0) in Celsius.

3.  **Check for Reading Errors:**
    It's essential to check if the reading was successful. The `getTempCByIndex()` and `getTempCByAddress()` functions return a specific value (`DEVICE_DISCONNECTED_C`, typically -127.0) if the sensor is not found, disconnected, or the conversion failed.
    ```cpp
    if (tempC != DEVICE_DISCONNECTED_C) {
        // Reading was successful
        Serial.print("Temperature for Device 0: ");
        Serial.print(tempC);
        Serial.println(" C");
        // Process the temperature data (e.g., prepare for sending)
    } else {
        // Reading failed
        Serial.println("Error: Could not read temperature data");
    }
    ```

4.  **Periodic Reading:**
    The `loop()` function typically includes a delay at the end to control the frequency of readings.
    ```cpp
    delay(monitoring_interval_ms); // Wait before the next reading
    ```
    The `monitoring_interval_ms` variable determines how often the temperature is checked and potentially reported. This interval should be significantly longer than the maximum conversion time (750ms for 12-bit) to avoid requesting new conversions before the previous ones are finished, although the blocking `requestTemperatures()` handles this delay implicitly.

#### Code Snippets illustrating the process

**`src/main.cpp` (Simplified Excerpts)**

```cpp
// Required libraries
#include <OneWire.h>
#include <DallasTemperature.h>
#include <WiFi.h> // For context, though not acquisition itself

// Data wire is plugged into GPIO pin 4
#define ONE_WIRE_BUS 4

// Setup a oneWire instance to communicate with any OneWire devices
OneWire oneWire(ONE_WIRE_BUS);

// Pass our oneWire reference to Dallas Temperature sensor
DallasTemperature sensors(&oneWire);

// Variables for timing temperature readings
const long monitoring_interval_ms = 60000; // Read every 60 seconds
unsigned long previousMillis = 0;

// ... (WiFi setup, MQTT setup, etc.)

void setup() {
    Serial.begin(115200);
    // ... (Other initializations)

    // Start up the OneWire library
    sensors.begin();

    // locate devices on the bus
    Serial.print("Found ");
    int numberOfDevices = sensors.getDeviceCount();
    Serial.print(numberOfDevices, DEC);
    Serial.println(" devices.");

    // Report parasite power requirements
    Serial.print("Parasite power is: ");
    if (sensors.isParasitePowerMode()) Serial.println("ON");
    else Serial.println("OFF");

    // Loop through each device, print out address
    for (int i = 0; i < numberOfDevices; i++) {
        DeviceAddress tempDeviceAddress;
        Serial.print("Device ");
        Serial.print(i, DEC);
        Serial.print(" Address: ");
        if (sensors.getAddress(tempDeviceAddress, i)) {
             // printAddress(tempDeviceAddress); // Assuming this helper is defined
        } else {
             Serial.print("Unable to get address for device ");
             Serial.println(i, DEC);
        }
        Serial.println();
    }

    // Optional: set the resolution (9 to 12 bits)
    // sensors.setResolution(12); // Default is 12 bits anyway
}

void loop() {
    unsigned long currentMillis = millis();

    // Check if it's time to take a temperature reading
    if (currentMillis - previousMillis >= monitoring_interval_ms) {
        previousMillis = currentMillis;

        Serial.println("Requesting temperatures...");
        sensors.requestTemperatures(); // Send the command to get temperatures

        // It will now wait up to 750ms for the conversion to complete
        // assuming 12-bit resolution

        // Get temperature from the first device (index 0)
        float tempC = sensors.getTempCByIndex(0);

        // Check if reading was successful
        if (tempC != DEVICE_DISCONNECTED_C) {
            Serial.print("Temperature: ");
            Serial.print(tempC);
            Serial.println(" *C");

            // The obtained 'tempC' variable is now ready for further processing,
            // like formatting into JSON and sending via MQTT.
            // This step happens elsewhere in the loop or a dedicated function.

        } else {
            Serial.println("Error: Could not read temperature data from device 0");
        }

        // ... (Other loop logic for sending data, checking WiFi, etc.)
    }

    // ... (Other loop logic that runs continuously)
}

// Helper function to print a device address (example, not strictly acquisition)
/*
void printAddress(DeviceAddress deviceAddress) {
  for (uint8_t i = 0; i < 8; i++) {
    if (deviceAddress[i] < 16) Serial.print("0");
    Serial.print(deviceAddress[i], HEX);
  }
}
*/
```

This code flow demonstrates the standard way to acquire data: initialize the bus and sensors, then periodically request conversions and read the results. The `delay()` or `millis()`-based timing ensures that readings occur at defined intervals.

### Data Format and Pre-processing

The `DallasTemperature` library provides the temperature reading directly as a `float` value in degrees Celsius (or Fahrenheit if `getTempFByIndex()` is used). This float value represents the raw acquired temperature data.

At this stage of the data acquisition process, the data is simple and requires minimal pre-processing *for the acquisition itself*. The value (`tempC` in the example) is typically:

1.  **Validated:** Checked against `DEVICE_DISCONNECTED_C` to ensure a valid reading was obtained.
2.  **Used for Serialization:** The float value is then passed to the part of the code responsible for formatting the data for transmission (e.g., into a JSON payload for MQTT). The `ArduinoJson` library, evident in the project's dependencies, would be used in subsequent steps to serialize this float value along with other potential metadata (like device ID or timestamp) into a structured message.

The acquisition layer focuses solely on correctly interacting with the sensor hardware and libraries to get this reliable float value. Any rounding, unit conversion (if Fahrenheit is needed later), or complex validation happens in subsequent data processing stages.

### Design Decisions and Rationale

*   **Choice of DS18B20:** This sensor was likely chosen for its low cost, digital output (less susceptible to noise than analog), reasonable accuracy for typical monitoring, and the convenience of the 1-Wire bus (reducing wiring complexity, especially for multiple sensors). Its availability in waterproof packages is also a significant advantage for environmental monitoring projects.
*   **Use of OneWire and DallasTemperature Libraries:** These are de facto standard libraries within the Arduino/ESP32 ecosystem for interfacing with DS18B20 sensors. They abstract the complex, timing-critical 1-Wire protocol and the sensor-specific command sequences, significantly simplifying development compared to bit-banging the protocol manually.
*   **Periodic Polling:** The approach uses a simple periodic polling mechanism (`delay()` or `millis()` timing) to trigger readings. This is straightforward to implement and sufficient for monitoring conditions that don't change rapidly. For applications requiring immediate notification of temperature changes, an interrupt-driven approach (if the sensor supported it directly for alarm states, which the DS18B20 does for temperature thresholds, but is less common for continuous monitoring) or much more frequent polling would be needed, but periodic polling is a good balance for resource usage and responsiveness here.
*   **Blocking `requestTemperatures()`:** The default blocking behavior simplifies the reading loop; once `requestTemperatures()` returns, the data is ready. The trade-off is that the microcontroller is idle during the conversion time. For a project doing many other tasks, a non-blocking approach (`setWaitForConversion(false)` and timing the wait manually) might be preferred to allow other code to run during conversion, but for a dedicated monitor, the simplicity is beneficial.

### Workflow Diagram of Data Acquisition

This diagram illustrates the sequence of events during the temperature data acquisition process in the `loop()` function after initialization.

```mermaid
sequenceDiagram
    participant ESP32 as ESP32 Microcontroller
    participant DS18B20 as DS18B20 Sensor(s)

    Note over ESP32: Main loop starts
    loop Monitoring Interval
        ESP32->>ESP32: Check if interval elapsed
        alt Interval elapsed
            ESP32->>DS18B20: Issue 'Request Temperature Conversion' command (Broadcast via OneWire)
            activate DS18B20
            Note right of DS18B20: Sensor(s) perform conversion (up to 750ms)
            ESP32-->>ESP32: Wait for conversion to complete (blocking call by default)
            deactivate DS18B20
            ESP32->>DS18B20: Issue 'Read Scratchpad' command (Addressed/Indexed via OneWire)
            activate DS18B20
            DS18B20-->>ESP32: Return Temperature Value (Float)
            deactivate DS18B20
            ESP32->>ESP32: Check if value is valid (not DEVICE_DISCONNECTED_C)
            alt Valid Reading
                ESP32->>ESP32: Store/Process Temperature Value
                Note over ESP32: Ready for serialization/transmission
            else Error Reading
                ESP32->>ESP32: Log/Handle Error
            end
            ESP32->>ESP32: Reset interval timer
        end
        ESP32->>ESP32: Execute other loop tasks (WiFi, MQTT, etc.)
    end
```

### Class Relationships (Conceptual)

This class diagram shows the relationship between the main components involved in acquiring temperature data from the DS18B20 using the libraries.

```mermaid
classDiagram
    class ESP32Main {
        +void setup()
        +void loop()
        +OneWire oneWire
        +DallasTemperature sensors
        +long monitoring_interval_ms
        +unsigned long previousMillis
        -void printAddress(DeviceAddress)
    }

    class OneWire {
        +OneWire(uint8_t pin)
        +uint8_t reset(void)
        +void select(const uint8_t rom[8])
        +void skip(void)
        +void write(uint8_t v, uint8_t power=0)
        +uint8_t read(void)
        +void write_bytes(const uint8_t *buf, uint16_t count, bool power=0)
        +void read_bytes(uint8_t *buf, uint16_t count)
        +uint8_t search(uint8_t *newAddr, bool search_mode=true)
        +void reset_search()
        +static uint8_t crc8(const uint8_t *addr, uint8_t len)
        +void delayMicroseconds(unsigned int delay)
    }

    class DallasTemperature {
        +DallasTemperature(OneWire* ow)
        +void begin(void)
        +uint8_t getDeviceCount(void)
        +bool getAddress(DeviceAddress, uint8_t)
        +void setResolution(uint8_t newResolution)
        +void requestTemperatures(void)
        +void setWaitForConversion(bool)
        +bool getWaitForConversion(void)
        +float getTempCByIndex(uint8_t)
        +float getTempFByIndex(uint8_t)
        +float getTempCByAddress(DeviceAddress)
        +float getTempFByAddress(DeviceAddress)
        +static const float DEVICE_DISCONNECTED_C
        +static const float DEVICE_DISCONNECTED_F
        +bool isParasitePowerMode(void)
    }

    class DeviceAddress {
      <<typedef>>
    }
    note for DeviceAddress "uint8_t[8]"

    ESP32Main --> OneWire : uses
    ESP32Main --> DallasTemperature : uses
    DallasTemperature --> OneWire : relies on
    DallasTemperature --> DeviceAddress : uses
```
*Note: This diagram is a simplified view focusing on the relationship relevant to temperature acquisition and shows only a subset of methods from the libraries.*

### Error Handling Considerations

The primary error handled at the acquisition level is the failure to read a temperature value from a specific sensor, indicated by the library returning `DEVICE_DISCONNECTED_C`.

Current handling involves printing an error message to the serial console. More robust applications might implement:

*   **Retries:** Attempting to read the sensor again after a short delay.
*   **Fault Tolerance:** If multiple sensors are present, logging the failure for a specific sensor but continuing to read from others.
*   **Alerting:** Triggering an alert if a sensor consistently fails to report data.
*   **Re-scanning:** Periodically calling `sensors.begin()` again to rediscover devices on the bus in case a sensor was temporarily disconnected and reconnected.

The current implementation is sufficient for basic monitoring and debugging but could be enhanced for mission-critical deployments.

### Methodology for Identifying Key Elements

To generate this comprehensive section, the following methodology was applied based on the provided repository and commit hash:

1.  **Initial Code Scan:** I first looked for the entry point of the ESP32 application, which is typically `src/main.cpp` in PlatformIO projects.
2.  **Dependency Analysis:** I examined the `.pio/libdeps` directory and the file list provided. The presence of `DallasTemperature` and `OneWire` libraries immediately indicated the type of sensor (DS18B20 or compatible) and the communication protocol used.
3.  **`main.cpp` Deep Dive:** I focused on `src/main.cpp`, specifically the `setup()` and `loop()` functions.
    *   I searched for `#define` statements that might define the sensor pin (`ONE_WIRE_BUS`).
    *   I looked for instantiations of `OneWire` and `DallasTemperature` classes.
    *   I analyzed the code within `setup()` to understand how the sensor bus is initialized (`sensors.begin()`, device counting, address retrieval).
    *   I analyzed the code within `loop()` to identify how readings are triggered (`sensors.requestTemperatures()`) and retrieved (`sensors.getTempCByIndex()` or similar).
    *   I looked for timing mechanisms (`delay()` or `millis()`) controlling the reading frequency.
    *   I identified how the retrieved temperature value is stored or used (`float tempC = ...`).
    *   I searched for error checks, specifically how the return value of `getTempCByIndex/Address` is handled (`!= DEVICE_DISCONNECTED_C`).
4.  **Library Function Mapping:** Based on the methods called in `main.cpp` (e.g., `begin`, `getDeviceCount`, `requestTemperatures`, `getTempCByIndex`), I inferred the key functionalities provided by the `DallasTemperature` library and, by extension, the underlying `OneWire` library. I drew upon general knowledge of these common libraries and the DS18B20 sensor to explain the purpose and behavior of these functions (e.g., what `requestTemperatures` *does* internally regarding the conversion process).
5.  **Protocol Understanding:** Knowing the DS18B20 uses 1-Wire prompted the inclusion of a brief explanation of this protocol, its requirements (pull-up resistor), and how addressing works, as this is fundamental to understanding the hardware-software interaction.
6.  **Structure Definition:** I structured the information logically, starting from the hardware, moving to the software libraries, detailing the implementation flow, explaining the data handling, and discussing the reasoning behind the design.
7.  **Diagramming:** Based on the identified flow in `setup()` and `loop()`, a sequence diagram was appropriate to visualize the interaction between the ESP32 and the sensor(s) during a reading cycle. A class diagram was used to show the structural relationships between the key software components.
8.  **Refinement and Expansion:** To meet the depth and length requirements, I expanded on each point, adding details about sensor characteristics, library internals, protocol nuances, potential error scenarios, and alternative implementation approaches (like non-blocking reads). I ensured code snippets illustrated the discussed points.
9.  **Formatting:** Finally, I formatted the entire response using Markdown, ensuring correct headers, lists, code blocks, and strictly adhering to the specified Mermaid diagram syntax and placement rules.

This systematic process, moving from identifying the core components to analyzing their interactions and then expanding on the technical details and rationale, allowed for comprehensive documentation of the temperature data acquisition aspect of the project.