# 🚨 CrashGuard --- Smart Accident Detection & Emergency Alert System

> **What if your vehicle could call for help when you couldn't?**\
> CrashGuard is an IoT-based prototype designed to detect a potential
> vehicle accident and notify registered emergency contacts through an
> automated SMS alert.

```{=html}
<p align="center">
```
`<strong>`{=html}ESP32 · MPU6050 · IoT · Wi-Fi ·
Twilio`</strong>`{=html}
```{=html}
</p>
```

------------------------------------------------------------------------

## 📌 Table of Contents

-   [Overview](#-overview)
-   [Problem Statement](#-problem-statement)
-   [Key Features](#-key-features)
-   [System Architecture](#-system-architecture)
-   [Hardware Components](#-hardware-components)
-   [How It Works](#-how-it-works)
-   [Circuit and Connections](#-circuit-and-connections)
-   [Software Requirements](#-software-requirements)
-   [Getting Started](#-getting-started)
-   [Twilio Configuration](#-twilio-configuration)
-   [Testing and Demonstration](#-testing-and-demonstration)
-   [Safety, Reliability and
    Limitations](#-safety-reliability-and-limitations)
-   [Future Improvements](#-future-improvements)
-   [Project Structure](#-project-structure)
-   [Contributing](#-contributing)
-   [License](#-license)

------------------------------------------------------------------------

## 🌟 Overview

CrashGuard is a compact accident-detection and emergency-notification
prototype built around the **ESP32** microcontroller. It uses motion
data from an **MPU6050 accelerometer and gyroscope** to identify sudden
impacts or abnormal changes in orientation.

When the programmed accident-detection conditions are met, the system
activates a local buzzer alert and uses Wi-Fi connectivity to initiate
an SMS notification through the **Twilio API**.

The prototype is intended to demonstrate how embedded systems and IoT
connectivity can help reduce the delay between a possible road accident
and notifying someone who can provide assistance.

> **Important:** CrashGuard is an academic/prototype system. It is not a
> certified vehicle safety device and must not replace an approved
> emergency response or vehicle safety system.

## 🎯 Problem Statement

After a road accident, an injured person may be unconscious,
disoriented, or unable to call family members or emergency services.
This can delay the communication of an emergency.

CrashGuard explores an automated approach: detect a possible accident
using sensor readings, provide a local alert, and send an SMS
notification to a configured contact.

## ✨ Key Features

-   **Motion monitoring:** Reads acceleration and gyroscope data from
    the MPU6050.
-   **Potential impact detection:** Evaluates sensor readings for sudden
    or abnormal motion according to the firmware's configured logic.
-   **Abnormal orientation monitoring:** Uses motion/orientation data to
    help identify a possible fall or unusual vehicle position.
-   **Audible indication:** Activates a buzzer when the alert condition
    is triggered.
-   **Remote notification:** Uses Wi-Fi and Twilio to send an SMS to a
    configured phone number.
-   **Portable power design:** Uses a rechargeable battery-based supply
    with charging and voltage-boost circuitry.

Feature availability depends on the hardware revision and the firmware
version installed on the ESP32.

------------------------------------------------------------------------

## 🏗️ System Architecture

The following diagram illustrates the complete architecture
of CrashGuard, showing the sensing, processing, power
management, and emergency notification layers.

<p align="center">
  <img src="architecture.png"
       alt="CrashGuard System Architecture"
       width="100%">
</p>

<p align="center">
  <img src="circuit_diagram.png"
       alt="Circuit Diagram"
       width="100%">
</p>

### High-level architecture

``` text
          VEHICLE / HELMET MOVEMENT
                    |
                    v
          +----------------------+
          |      MPU6050         |
          | Accelerometer +      |
          | Gyroscope            |
          +----------------------+
                    |
              I2C communication
                    |
                    v
          +----------------------+
          |        ESP32         |
          | Sensor processing    |
          | Accident logic       |
          | Alert control        |
          +----------------------+
              |             |
              |             +--------------------+
              v                                  v
       +-------------+                    +--------------+
       |   Buzzer    |                    |  Wi-Fi       |
       | Local alert |                    | Connectivity |
       +-------------+                    +--------------+
                                                  |
                                                  v
                                         +------------------+
                                         |   Twilio API     |
                                         | SMS notification |
                                         +------------------+
                                                  |
                                                  v
                                         +------------------+
                                         | Emergency Contact|
                                         | Receives SMS     |
                                         +------------------+
```

### Architecture explanation

  -----------------------------------------------------------------------
  Layer                   Component               Responsibility
  ----------------------- ----------------------- -----------------------
  Sensing                 MPU6050                 Measures acceleration
                                                  and angular velocity
                                                  across three axes.

  Processing              ESP32                   Reads sensor data and
                                                  evaluates the
                                                  programmed detection
                                                  conditions.

  Local alert             Buzzer                  Provides an audible
                                                  indication when the
                                                  alert logic is
                                                  activated.

  Connectivity            ESP32 Wi-Fi             Connects the prototype
                                                  to a network with
                                                  internet access.

  Notification            Twilio API              Delivers an SMS
                                                  notification to the
                                                  configured recipient.

  Power                   Li-ion battery,         Supplies portable power
                          charging and boost      to the prototype.
                          circuitry               
  -----------------------------------------------------------------------

**Notification path:** MPU6050 → ESP32 → Wi-Fi → Twilio → SMS →
Emergency contact.

The SMS delivery path requires internet access and a correctly
configured Twilio account. The exact message content and any location
information depend on what is implemented in the installed firmware.

------------------------------------------------------------------------

## 🔩 Hardware Components

The following components are part of the project's documented hardware
design. Verify the ratings and module variants of the parts in your own
build before wiring them.

  -----------------------------------------------------------------------
  Component                           Purpose
  ----------------------------------- -----------------------------------
  ESP32 development board             Main microcontroller and Wi-Fi
                                      connectivity

  MPU6050 module                      3-axis accelerometer and 3-axis
                                      gyroscope

  Buzzer                              Audible alert indication

  3.7 V rechargeable Li-ion battery   Portable power source

  TP4056 charging module              Li-ion battery charging

  MT3608 boost converter              Boosts battery voltage to the
                                      required supply rail

  Connecting wires / PCB              Electrical interconnections
  -----------------------------------------------------------------------

**Additional sensing:** A vibration sensor and NEO-6M GPS module have
also been considered in the broader hardware design. Include them in the
active component list and wiring diagram only if they are physically
connected and supported by the firmware version being demonstrated.

### Power architecture

``` text
       USB charging input
               |
               v
       +----------------+
       | TP4056 Module  |
       | Battery charger|
       +----------------+
               |
               v
       +----------------+
       | 3.7 V Li-ion   |
       | Battery        |
       +----------------+
               |
               v
       +----------------+
       | MT3608 Boost   |
       | Converter      |
       +----------------+
               |
               v
       Regulated supply rail
               |
               v
       ESP32 / circuit power
```

The boost converter output must be adjusted and verified with a
multimeter **before connecting it to the ESP32 or any sensor**. Do not
assume every module or ESP32 board uses the same input voltage. Follow
the specifications of the exact board and modules in your build. The
TP4056 board variant, battery protection, current rating, grounding, and
charging arrangement must also be checked before use.

------------------------------------------------------------------------

## ⚙️ How It Works

1.  **System startup:** The ESP32 initializes the MPU6050 and the
    required peripherals.
2.  **Continuous sensing:** The MPU6050 supplies acceleration and
    gyroscope readings over I²C.
3.  **Data evaluation:** The ESP32 evaluates the readings using the
    accident-detection conditions programmed in the firmware.
4.  **Alert trigger:** When the programmed conditions indicate a
    possible accident, the ESP32 activates the buzzer.
5.  **Network communication:** The ESP32 uses an available Wi-Fi
    connection to reach the notification service.
6.  **SMS notification:** The firmware initiates a Twilio SMS request
    for the configured emergency contact.
7.  **Emergency awareness:** The recipient receives the alert and can
    attempt to contact the person involved.

### Detection logic --- conceptual flow

``` text
          +------------------+
          |  Power on system |
          +------------------+
                    |
                    v
          +------------------+
          | Initialize ESP32 |
          | and MPU6050      |
          +------------------+
                    |
                    v
          +------------------+
          | Read motion data |
          +------------------+
                    |
                    v
          +----------------------+
          | Evaluate programmed  |
          | detection conditions |
          +----------------------+
                    |
                    v
             +-------------+
             | Potential   |
             | accident?   |
             +-------------+
               |         |
             No|         |Yes
               |         v
               |   +------------------+
               |   | Activate buzzer  |
               |   +------------------+
               |         |
               |         v
               |   +------------------+
               |   | Send SMS request |
               |   | using Twilio     |
               |   +------------------+
               |         |
               +---------+
                    |
                    v
          +------------------+
          | Continue sensing |
          +------------------+
```

This diagram describes the intended operating sequence. The actual
firmware may include additional checks, delays, retry handling, or
cancellation logic. Do not assume those behaviors are present unless
they are implemented in your code.

------------------------------------------------------------------------

## 🔌 Circuit and Connections

The MPU6050 communicates with the ESP32 using the I²C protocol. The
commonly used I²C signals are:

  MPU6050 pin   ESP32 connection
  ------------- --------------------------------------------------------------
  VCC           Supply voltage supported by the exact MPU6050 breakout board
  GND           GND
  SDA           Configured ESP32 I²C SDA GPIO
  SCL           Configured ESP32 I²C SCL GPIO

The buzzer signal connects to a GPIO configured as an output, using a
suitable driver circuit if required by the buzzer's voltage/current
rating.

> **GPIO warning:** The exact SDA, SCL, buzzer, and any additional
> sensor pin numbers must match your circuit and firmware. They are
> intentionally not guessed here. Add your verified pin mapping below
> before publishing the repository.

### Pin mapping to complete for your hardware revision

  Signal              ESP32 GPIO / connection
  ------------------- -------------------------
  MPU6050 SDA         `ADD_VERIFIED_GPIO`
  MPU6050 SCL         `ADD_VERIFIED_GPIO`
  Buzzer control      `ADD_VERIFIED_GPIO`
  Additional sensor   `ADD_ONLY_IF_USED`

Include a clear circuit schematic or wiring photograph in the
repository, ideally under `docs/`.

------------------------------------------------------------------------

## 💻 Software Requirements

-   Arduino IDE
-   ESP32 board support package for Arduino
-   MPU6050-compatible sensor library
-   I²C support (`Wire`)
-   Wi-Fi support for ESP32
-   HTTPS / HTTP client support used by the firmware
-   A Twilio account with SMS capability
-   A 2.4 GHz Wi-Fi network with internet access

Library names and versions should be taken from the actual firmware
source and recorded here once finalized. Avoid installing multiple
libraries with the same header names unless the code requires them.

------------------------------------------------------------------------

## 🚀 Getting Started

### 1. Clone the repository

``` bash
git clone https://github.com/<YOUR-USERNAME>/<YOUR-REPOSITORY>.git
cd <YOUR-REPOSITORY>
```

Replace the placeholders with your actual GitHub username and repository
name.

### 2. Install the ESP32 board package

1.  Open Arduino IDE.
2.  Open **Boards Manager**.
3.  Search for **esp32**.
4.  Install the ESP32 platform from Espressif Systems.
5.  Select the board that matches your ESP32 development module.
6.  Select the correct serial/COM port.

### 3. Install the required libraries

Install the sensor and other libraries referenced by your firmware
through Arduino IDE's Library Manager, or use the dependency list
included in the repository.

### 4. Configure Wi-Fi and notification settings

Create a local configuration section or secrets file for the firmware.
The exact variable names must match your source code.

``` cpp
// Example configuration placeholders.
// Replace these with the names and configuration format used by your firmware.

const char* WIFI_SSID = "YOUR_WIFI_NAME";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";

// Configure Twilio credentials securely.
// Do not commit real credentials to GitHub.
```

**Never upload Wi-Fi passwords, Twilio Account SID, Twilio Auth Token,
private keys, or personal phone numbers to a public repository.** Use a
local, untracked secrets file or a secure backend. If credentials have
already been committed, revoke/rotate them; deleting them in a later
commit does not remove them from Git history.

### 5. Configure Twilio

See [Twilio Configuration](#-twilio-configuration) below. Confirm that
your Twilio account, sender number, recipient number, and SMS
permissions are configured correctly.

### 6. Verify the circuit

-   Check the battery polarity and module connections.
-   Verify the boost converter output with a multimeter before
    connecting the load.
-   Confirm that the ESP32 and sensor share a common ground where
    required.
-   Check SDA/SCL wiring and the GPIO definitions in the firmware.
-   Power the board using a supply appropriate for the exact ESP32
    development board.

### 7. Upload the firmware

1.  Open the project's `.ino` file in Arduino IDE.
2.  Confirm the board, port, GPIO definitions, and local configuration.
3.  Compile the sketch.
4.  Upload it to the ESP32.
5.  Open Serial Monitor at the baud rate configured in the firmware.
6.  Check that sensor initialization and Wi-Fi connection complete
    successfully.

------------------------------------------------------------------------

## 📲 Twilio Configuration

Twilio provides the SMS delivery service used by the prototype.

1.  Create an account at [Twilio](https://www.twilio.com/).
2.  Obtain the Account SID and Auth Token from the Twilio Console.
3.  Configure an SMS-capable Twilio sender number.
4.  Configure the recipient number in the format required by Twilio
    (E.164, for example `+91XXXXXXXXXX`).
5.  Check the account's trial restrictions, recipient verification
    requirements, available balance, and destination-country SMS
    support.
6.  Add the required credentials to the local configuration used by your
    implementation.

### Security recommendation

For a public or production deployment, avoid embedding the Twilio Auth
Token directly in ESP32 firmware. A safer architecture is:

``` text
ESP32
  |
  | HTTPS request with event data
  v
Authenticated backend endpoint
  |
  | Twilio credentials stored server-side
  v
Twilio API
  |
  v
Emergency contact SMS
```

The backend approach is a security recommendation; use it only if you
have implemented that service. If your current prototype calls Twilio
directly from the ESP32, clearly document that as a prototype limitation
and never publish the token.

Official documentation: [Twilio SMS
API](https://www.twilio.com/docs/messaging/api).

------------------------------------------------------------------------

## 🧪 Testing and Demonstration

Test the prototype in a controlled environment. Do not create a real
road hazard or perform dangerous impact tests.

  -----------------------------------------------------------------------
  Test                    Procedure               Expected observation
  ----------------------- ----------------------- -----------------------
  Power-on test           Power the circuit using ESP32 starts and
                          its intended supply     initializes the
                                                  configured peripherals

  Sensor test             Observe MPU6050         Motion readings are
                          readings in Serial      received
                          Monitor                 

  Normal movement         Move the prototype      Firmware continues
                          gently                  monitoring without an
                                                  unintended emergency
                                                  notification

  Controlled trigger test Perform a safe,         Alert logic activates
                          controlled movement     
                          that meets the          
                          configured test         
                          condition               

  Buzzer test             Trigger the alert       Buzzer responds as
                          condition               configured

  Wi-Fi test              Connect to a working    ESP32 reports
                          Wi-Fi network           successful network
                                                  connection

  SMS test                Trigger a test          Configured recipient
                          notification with valid receives the SMS,
                          Twilio configuration    subject to
                                                  Twilio/network
                                                  availability
  -----------------------------------------------------------------------

Record actual results, timestamps, and any false-positive/false-negative
observations when evaluating the detection logic.

------------------------------------------------------------------------

## 📸 Prototype Gallery

Here is a closer look at the physical implementation of CrashGuard, including the hardware integration, circuit assembly, and working prototype.

### 🔧 Hardware Prototype

<p align="center">
    <img src="prototype_front.jpeg" 
        width="75%" 
        alt="CrashGuard hardware prototype"> 
</p>

### ⚡ Circuit Implementation

<p align="center">   
    <img src="docs/images/circuit.jpeg" 
        width="75%" 
        alt="CrashGuard circuit implementation"> 
</p>

## ⚠️ Safety, Reliability and Limitations

-   **Prototype, not a certified safety product:** The system has not
    been established as a replacement for vehicle-installed emergency
    systems.
-   **False positives and false negatives:** Sudden braking, potholes,
    drops, rough roads, and other movements may resemble an accident.
    Some accidents may not produce the configured sensor pattern.
-   **Network dependency:** SMS notification through Twilio requires
    working Wi-Fi, internet connectivity, and an available Twilio
    service path.
-   **Power dependency:** Battery discharge, loose wiring, charging
    faults, or voltage instability can interrupt operation.
-   **SMS delivery is not guaranteed:** Provider availability, carrier
    routing, account restrictions, and recipient network conditions can
    affect delivery.
-   **Detection calibration:** Thresholds and timing must be calibrated
    and validated for the actual mounting position and use case.
-   **Location availability:** Do not claim that an SMS contains live
    GPS coordinates unless a GPS module is connected, its fix is
    validated, and the firmware actually includes that information.

Always test with a designated test recipient and make sure people
involved in testing know that messages are automated.

------------------------------------------------------------------------

## 🔭 Future Improvements

Potential directions for further development include:

-   GPS-based location sharing with a verified map link.
-   Better filtering and multi-stage accident classification to reduce
    false alerts.
-   A cancellation window that allows the user to dismiss an accidental
    trigger, if implemented and validated.
-   Secure backend-based notification handling and delivery-status
    logging.
-   Battery-level monitoring and low-power optimization.
-   Extensive testing across different mounting positions, vehicles, and
    road conditions.
-   A companion mobile application for device status and
    emergency-contact management.

These are possible improvements, not claims about features already
present in the current prototype.

------------------------------------------------------------------------

## 📁 Project Structure

A suggested repository layout is shown below. Adapt it to match the
files that actually exist in your GitHub repository.

``` text
CrashGuard/
├── firmware/
│   └── CrashGuard.ino
├── docs/
│   ├── architecture.png
│   ├── circuit-diagram.png
│   └── prototype.jpg
├── .gitignore
├── LICENSE
└── README.md
```

Do not add placeholder files to the repository merely to match this
diagram. Update this section when your actual folder structure is
finalized.

------------------------------------------------------------------------

## 🤝 Contributing

Suggestions, bug reports, and improvements are welcome.

1.  Fork the repository.
2.  Create a feature branch.
3.  Make and test your changes.
4.  Open a pull request with a clear description of the change.

For hardware-related changes, include the component/module variant,
wiring changes, and test observations.

------------------------------------------------------------------------

## 📄 License

Choose and add a license before accepting reuse or contributions. For
example, you may use the [MIT
License](https://opensource.org/license/mit) by adding a `LICENSE` file,
if that matches your intended sharing terms. Until a license is added,
do not assume that the repository is open for unrestricted reuse.

------------------------------------------------------------------------

## 👨‍💻 Author

**Your Name**\
Add your GitHub and LinkedIn profile links here.

------------------------------------------------------------------------

```{=html}
<p align="center">
```
`<strong>`{=html}Built with the goal of making emergency response faster
through connected technology. ❤️`</strong>`{=html}
```{=html}
</p>
```
