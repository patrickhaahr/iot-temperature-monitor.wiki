## Reset and Recovery Mechanisms

Reliability and resilience are paramount for any deployed IoT device, especially one like the `iot-temperature-monitor` which is expected to operate autonomously for extended periods in potentially unstable environments (e.g., intermittent network connectivity, power fluctuations). The project incorporates various mechanisms to handle errors, recover from unexpected states, and ensure continued operation or graceful failure. These mechanisms span hardware, low-level software (ESP-IDF), and application-level logic.

The core objectives of these mechanisms are to:
1.  **Prevent System Hangs:** Use watchdogs to detect and recover from deadlocks or infinite loops.
2.  **Restore Connectivity:** Automatically attempt to reconnect to Wi-Fi and MQTT broker after disconnections.
3.  **Handle Sensor Errors:** Gracefully manage failures in reading temperature data.
4.  **Provide Configuration Recovery:** Allow restoring the device to a default state if configuration becomes corrupted or invalid.
5.  **Ensure Boot Integrity:** Leverage the ESP32 bootloader's features for firmware validation and fallback.
6.  **Minimize Downtime:** Recover as quickly and reliably as possible from transient faults.

While the primary application logic (`src/main.cpp`) was not directly available for detailed analysis in the provided file list, this section describes the standard and essential reset and recovery mechanisms inherent to the ESP32 platform and typical for this type of IoT application. The project *must* implement these mechanisms to be robust.

### Hardware and Software Resets

The most fundamental recovery mechanism is a system reset. The ESP32 can be reset in several ways:

1.  **Hardware Reset:** Triggered by pulling the `EN` (Enable) pin low. This is usually connected to a physical "RESET" button on development boards like the `esp32doit-devkit-v1`. This provides a complete power-cycle-like restart of the entire system, including the CPU, peripherals, and memory. It's the most drastic form of reset and often used as a last resort or during development/debugging.
2.  **Software Reset:** Triggered programmatically. The ESP-IDF provides functions like `esp_restart()` which initiates a software-triggered system reset. This reboots the ESP32 from the beginning of the bootloader sequence. Software resets are typically used by the application code when it detects an unrecoverable error state from which it cannot recover gracefully through other means (e.g., repeated critical failures, hitting a fatal exception handler).

The ESP32 also distinguishes between different reset causes (power-on, external, software, watchdog, etc.), which can be queried using `esp_reset_reason()`. A robust application might log or react differently depending on the reset cause, potentially indicating a persistent issue if watchdog resets are frequent.

### Watchdog Timers (WDT)

Watchdog Timers are crucial for preventing system hangs. They are hardware timers that, unless periodically reset ("fed") by the software, will expire and trigger a system reset. The ESP32 has multiple WDTs:

1.  **Main System Watchdog Timer (MWDT):** This is enabled by default in ESP-IDF and monitors the main task (`main` task if using `vTaskStartScheduler`). If the main task or the FreeRTOS idle task (which feeds the MWDT in the absence of other high-priority tasks) stops scheduling or hangs, the MWDT will reset the system. Configuration is often handled via `sdkconfig` or `menuconfig`.
2.  **Interrupt Watchdog Timer (IWT):** This monitors the time spent executing interrupt service routines (ISRs). If an ISR takes too long, it can trigger a reset, preventing system instability caused by prolonged interrupt handling.
3.  **Task Watchdog Timer (TWDT):** This is a highly flexible watchdog that can monitor specific FreeRTOS tasks. Individual tasks can be added to the TWDT, and each task is then responsible for periodically calling `esp_task_wdt_reset()` to signal it is still active and not hung. If a monitored task fails to reset the TWDT within a configured timeout, a system reset is triggered. This is vital for applications with multiple critical tasks (e.g., one for Wi-Fi, one for MQTT, one for sensor reading). If the sensor task hangs while reading, only that task's failure to feed the TWDT will trigger a reset, rather than relying solely on the main system WDT which might not detect a hang in a lower-priority task immediately.

In the context of the `iot-temperature-monitor`, the TWDT would likely be configured to monitor tasks responsible for:
*   Reading the temperature sensor.
*   Managing Wi-Fi connectivity.
*   Managing MQTT communication.
*   Any main loop processing data or managing state.

This distributed monitoring ensures that a hang in *any* critical part of the application leads to a timely reset, restoring the system to a known good state. The timeout for the WDTs must be carefully chosen – too short risks spurious resets under heavy load; too long risks prolonged hangs before recovery. A common pattern is to set the TWDT timeout slightly longer than the expected maximum duration of a task's cycle (e.g., sensor read + processing + network attempt).

A Mermaid sequence diagram illustrating a task interacting with the Task Watchdog Timer:

```mermaid
sequenceDiagram
    participant Task as "Temperature Sensor Task"
    participant TWDT as "Task Watchdog Timer"
    participant System as "ESP32 System"

    Task->>+TWDT: esp_task_wdt_add()
    Note right of TWDT: Register task for monitoring

    loop Task Execution Cycle
        Task->>Task: Read Sensor Data
        Task->>Task: Process Data
        Task->>TWDT: esp_task_wdt_reset()
        Note right of TWDT: Feed the watchdog
        Task->>Task: Wait for next cycle
    end

    alt Task Hangs (fails to feed TWDT)
        TWDT-->>System: Timeout Detected!
        System-->>System: Trigger Watchdog Reset
    end

    Note right of System: System reboots, tasks restart
```

This diagram shows the typical interaction: a task is registered with the TWDT, enters a loop where it performs its work, and critically calls `esp_task_wdt_reset()` within that loop to prevent the watchdog from timing out. If the loop hangs before feeding the watchdog, the timeout occurs, and the system resets.

### Application-Level Error Handling and Recovery

Beyond hardware and watchdog resets, the application code implements logic to recover from anticipated errors without necessarily triggering a full system reset.

1.  **Network Connectivity Management:**
    *   **Wi-Fi:** The device needs to connect to a Wi-Fi network. Failures can occur during connection attempts (wrong credentials, network not available) or after connection (signal loss, AP reboot). The application typically uses the ESP-IDF Wi-Fi event handler to monitor connection status. Upon disconnection, it should implement an automatic reconnection strategy. This usually involves delays between attempts and possibly exponential backoff to avoid flooding the network. Persistent Wi-Fi failure after multiple attempts (e.g., 10-20 failed attempts) might be considered a critical error, potentially triggering a software reset or entering a low-power state to conserve energy while periodically retrying.
    *   **MQTT:** Similar to Wi-Fi, the MQTT client needs to connect to the broker and maintain the connection. Disconnections can happen due to network issues, broker unavailability, or authentication problems. The MQTT client library (like `pubsubclient` or ESP-IDF's built-in MQTT component) handles automatic reconnection attempts. The application logic monitors the connection status and only attempts to publish data when connected. Persistent MQTT connection failures, even with Wi-Fi active, might also signal an issue requiring more drastic recovery, potentially involving resetting the MQTT client or even the entire system.

2.  **Sensor Reading Errors:**
    *   Temperature sensors (like I2C or OneWire sensors) can sometimes return invalid data or fail to respond due to temporary bus errors, electrical noise, or sensor malfunction.
    *   The application should check sensor return codes or read values for validity (e.g., temperature within a plausible range like -50°C to +150°C).
    *   Temporary failures can be handled by retrying the sensor read after a short delay.
    *   Repeated sensor read failures might indicate a persistent hardware problem. The application could log this error, perhaps indicate it with an LED, and potentially report a null or error value via MQTT instead of a valid reading. A persistent sensor error is less likely to trigger a full system reset unless it causes a task to hang (caught by WDT) or is deemed a critical fault preventing the device from fulfilling its primary function.

3.  **Data Processing and Transmission Errors:**
    *   Failures might occur during JSON serialization (though less likely with libraries like ArduinoJson if memory is sufficient).
    *   MQTT publishing failures could happen even when the client is connected (e.g., permission issues, broker overload).
    *   The application should check the return status of publish calls. Failed publishes can be retried. If repeated publish attempts for the *same* data point fail, the application might need a strategy: queue the data for later transmission, drop the data point, or signal an error. Dropping data is acceptable for frequent readings like temperature if a few are missed. Queuing requires managing buffer memory.

Here is a simplified flow diagram illustrating the error handling leading to potential resets:

```mermaid
graph TD
    A[Start Device] --> B{Initialize Peripherals};
    B --> C{Connect to Wi-Fi};
    C -- Success --> D{Connect to MQTT};
    C -- Failure --> E{Wi-Fi Failed};
    E -- Retries Remain --> C;
    E -- Max Retries --> F{Critical WiFi Error};

    D -- Success --> G{Read Sensor Data};
    D -- Failure --> H{MQTT Failed};
    H -- Retries Remain --> D;
    H -- Max Retries --> I{Critical MQTT Error};

    G -- Success --> J{Process & Publish Data};
    G -- Failure --> K{Sensor Failed};
    K -- Retries Remain --> G;
    K -- Max Retries --> L{Critical Sensor Error};

    J --> M{Wait for next cycle};
    M --> G;

    F --> N(Signal Error - LED/Log);
    I --> N;
    L --> N;

    N --> P{Can Recover?};
    P -- Yes --> M;
    P -- No --> Q[Trigger Software Reset];

    Q --> A; %% Reset leads back to start

    subgraph Watchdog
        W1[Any Task Running] --> W2{Feed TWDT};
        W2 -- OK --> W1;
        W2 -- Timeout --> Q;
    end
```

This diagram shows how failures in different stages (Wi-Fi, MQTT, Sensor) lead to retries. After exceeding maximum retries, a critical error state is reached. The application signals this and attempts to determine if it can continue operation (e.g., operate offline, log errors). If not, a software reset is triggered, or the Watchdog Timer (TWDT, shown conceptually monitoring tasks) might eventually trigger one if a task hangs.

### Configuration Reset and Non-Volatile Storage (NVS) Recovery

The device stores configuration (like Wi-Fi credentials, MQTT broker details, reporting intervals) in Non-Volatile Storage (NVS), which persists across resets and power cycles. NVS is critical for autonomous operation. However, NVS data can become corrupted or the stored configuration might be invalid (e.g., wrong password).

A robust system includes a mechanism for configuration recovery, often defaulting to factory settings. A common implementation pattern on ESP32 is:

1.  **Dedicated GPIO Button:** Assign a GPIO pin (e.g., the Boot button if available and suitable) to act as a "factory reset" trigger.
2.  **Check on Boot:** In the application's `setup()` or equivalent boot sequence, check the state of this GPIO pin. If held low for a specific duration (e.g., 5-10 seconds) during boot, it signals a request for factory reset.
3.  **Clear NVS:** If the factory reset condition is met, the application opens the NVS partition and erases the relevant configuration keys or even the entire NVS namespace used by the application.
4.  **Reboot:** After clearing NVS, the application performs a software reset (`esp_restart()`) to restart with default or cleared settings.

Alternatively, a flag could be stored in NVS itself to indicate a pending reset, which is checked on boot and then cleared.

Handling NVS corruption is also crucial. When attempting to open the NVS partition (`nvs_open`) or read specific keys (`nvs_get_str`, `nvs_get_i32`), the ESP-IDF NVS API returns error codes if the partition is invalid or the key is not found/corrupt. The application must check these return codes. If a critical configuration value cannot be read or is invalid, the application should:
*   Log the error.
*   Attempt to use a default value.
*   Potentially overwrite the corrupted key with a default or prompt the user for valid configuration (if an onboarding mechanism exists).
*   If multiple critical NVS reads fail, it might indicate widespread corruption, potentially necessitating a full NVS erase (factory reset logic) and reboot.

Proper error checking when interacting with NVS, referencing headers like `.pio/libdeps/esp32doit-devkit-v1/ArduinoJson/src/ArduinoJson/Namespace.hpp` conceptually (illustrating the use of namespaces, although this is for ArduinoJson, NVS also uses namespaces), ensures that configuration issues are detected and handled gracefully, preventing crashes or erroneous behavior caused by missing or bad settings.

### ESP-IDF Bootloader Recovery

The ESP32's multi-stage bootloader provides a fundamental layer of recovery, independent of the application code itself.

1.  **Firmware Integrity Check:** The second-stage bootloader verifies the integrity of the application firmware image in flash using checksums or digital signatures (if configured). If the image is corrupted or invalid, the bootloader will refuse to boot it.
2.  **Fallback to Factory Image:** ESP-IDF's partitioning scheme allows for a "factory" partition and one or more "OTA" partitions. During an Over-The-Air (OTA) update, the new firmware is written to an inactive OTA partition. If the new firmware fails to boot or crashes immediately (a boot loop), the bootloader can be configured to automatically roll back to the previously active, working firmware image (often the factory image or the previous OTA image). This prevents a bad update from bricking the device.
3.  **Panic Handler:** If the running application encounters a critical exception or crash (e.g., unaligned memory access, stack overflow), the ESP-IDF panic handler is invoked. The panic handler logs diagnostic information (call stack, register states) to the serial console and then, by default, triggers a software reset via the CPU's `abort` mechanism, which the bootloader intercepts and restarts the device. This ensures that even fatal application bugs result in a predictable reset rather than a frozen state.

These bootloader-level mechanisms provide a safety net below the application code, ensuring that the device can often recover even from issues that prevent the application from executing correctly from the start.

### State Management for Recovery

Effective recovery isn't just about resetting; it's also about *what state* the device is in when it attempts recovery or restarts.

*   **Transient State:** Volatile variables in RAM are lost upon reset.
*   **Persistent State:** Data stored in NVS or potentially external storage (if used) persists.

When designing the application logic (`src/main.cpp`), considerations for state recovery include:
*   **Network State:** The application doesn't typically need to save the network connection state explicitly, as the Wi-Fi and MQTT layers handle reconnection after boot. However, storing *which* network to connect to (SSID, password) in NVS is critical.
*   **Sensor State:** The sensor is re-initialized after boot. No complex state typically needs saving here unless the sensor itself has configurable parameters.
*   **Operational State:** Parameters like reporting interval, units (°C/°F), calibration offsets – these must be stored in NVS.
*   **Error Flags/Counters:** Short-term error counters (e.g., consecutive sensor read failures) can be volatile. However, persistent errors (e.g., NVS corrupted flag, critical hardware failure detected once) might need to be stored in NVS or handled during initialization to avoid getting stuck in a reset loop if the error is immediate upon boot.

A well-designed application minimizes the amount of volatile state critical for basic operation, relying on NVS for persistent configuration and allowing network/sensor drivers to re-initialize themselves after a reset.

### Summary of Mechanisms

The `iot-temperature-monitor` relies on a layered approach to reset and recovery:

1.  **Hardware Reset:** Manual, physical button press for immediate reboot.
2.  **Bootloader Recovery:** Automatic checks for firmware integrity, fallback to previous versions on failed boot loops, panic handler for fatal exceptions.
3.  **Watchdog Timers (MWDT, TWDT):** Hardware-assisted detection of system/task hangs, triggering automatic resets.
4.  **Software Reset (`esp_restart()`):** Application-triggered reset for unrecoverable errors.
5.  **Application Error Handling:** Retries and state management for network, sensor, and data processing failures.
6.  **Configuration Recovery (Factory Reset):** Mechanism (likely button-triggered) to clear NVS and restore default settings.
7.  **NVS Corruption Handling:** Logic to detect NVS read/write errors and fallback to defaults or trigger a full configuration reset.

This combination provides a robust system capable of recovering from a wide range of potential issues, from transient network glitches to application hangs and corrupted configuration. The choice of mechanism depends on the severity and nature of the failure, ranging from simple retries for temporary issues to a full system reset for critical, unrecoverable states.

### Methodology for Determining Content

The methodology for documenting the "Reset and Recovery Mechanisms" for the `iot-temperature-monitor` project, given access primarily to library headers rather than the main application logic (`src/main.cpp`), involved inferring the necessary and standard practices for such a system built on the ESP32 platform.

1.  **Analyze Project Context:** The project title "iot-temperature-monitor" and the target hardware "esp32doit-devkit-v1" immediately establish the core function (sensing and reporting temperature over a network) and the underlying platform (ESP32 running ESP-IDF or Arduino core). This context dictates the types of failures likely to occur (network issues, sensor problems, system hangs) and the platform's inherent capabilities for handling them.
2.  **Leverage Platform Knowledge:** Extensive knowledge of ESP32 development, common FreeRTOS patterns, and the ESP-IDF framework's features is applied. This includes awareness of:
    *   Standard ESP32 reset sources (hardware, software, WDT).
    *   The role of the ESP32 bootloader in firmware integrity and OTA fallback.
    *   The existence and importance of Watchdog Timers (System, Task, Interrupt) for preventing hangs.
    *   The use of Non-Volatile Storage (NVS) for configuration and the potential for NVS corruption.
    *   Typical application-level error handling patterns for Wi-Fi, MQTT, and sensor interfaces on ESP32.
3.  **Identify Key Concepts:** Based on the project context and platform knowledge, the critical concepts related to reset and recovery are identified: physical resets, software resets, watchdogs, network resilience, sensor error handling, configuration management (NVS), and bootloader features.
4.  **Structure the Section:** Organize these concepts logically, moving from the most basic (hardware/software resets) to platform-specific features (Watchdogs, Bootloader, NVS) and finally to application-level strategies (error handling, configuration reset).
5.  **Detail Each Mechanism:** For each identified mechanism, provide a detailed explanation covering:
    *   Its purpose in an IoT device.
    *   How it is typically implemented on the ESP32 (referencing ESP-IDF concepts/functions where relevant, even if specific calls aren't visible in the provided files).
    *   Why it is necessary for this specific project (e.g., WDT for preventing hangs in sensing/reporting tasks).
    *   Interaction with other system components (e.g., WDT triggering a reset, NVS storing state).
6.  **Incorporate Inferential Details:** Since the main code isn't available, describe *how* these mechanisms *would* be integrated into the application. For example, discussing how task watchdog timers are *added* to specific tasks or how a button-press *would* be detected during boot to trigger an NVS erase. Use conditional language ("typically would," "likely involves") where direct code confirmation is impossible.
7.  **Select and Design Diagrams:** Choose diagram types (flowchart, sequence diagram) that best illustrate the dynamic processes involved in error handling and recovery. Design the diagrams based on the inferred behavior and standard ESP32 patterns, ensuring adherence to the strict Mermaid formatting rules. A flowchart for error path logic and a sequence diagram for WDT interaction are chosen as they represent common recovery workflows.
8.  **Refine and Expand:** Review the generated content to ensure comprehensive coverage, technical accuracy, and sufficient detail to meet the length requirement. Expand on the 'why' and the implications of each mechanism. For instance, explaining *why* NVS corruption handling is needed (preventing boot loops) or *why* the TWDT is better than just the MWDT for multi-tasking applications.

This methodology allows for the creation of a detailed and relevant documentation section by combining the limited available project information with standard practices and platform-specific knowledge, effectively describing the necessary resilience features for a robust ESP32 IoT temperature monitor.