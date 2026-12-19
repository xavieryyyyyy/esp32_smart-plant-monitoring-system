<p align="center">
  <img src="docs/assets/readme/header.png" alt="ESP32 smart plant monitoring system. ESP-IDF, C, FreeRTOS, ESP32-S3 N16R8. Notifications through Gmail, Telegram, Discord, and Slack." width="100%">
</p>

# ESP32 Smart Plant Monitoring System

An ESP32-S3 reads a potentiometer and a DHT11 every five seconds, confirms changes in simulated moisture, and sends condition updates through four Internet services. Separate FreeRTOS tasks handle sampling, state decisions, and delivery.

**BCA152 Microcontrollers · B186 · Project 1 · MSU–IIT**<br>
Yestin John Paraguya · Kenneth Restauro · Regine Bermudo

[Repository](https://github.com/xavieryyyyyy/esp32_smart-plant-monitoring-system) · [Development record](docs/progress.md) · [Technical report](docs/technical-report.pdf) · [Test evidence](#verification) · [Submission checklist](#lab-requirements)

> **Hardware and channel adaptations**  
> A potentiometer simulates moisture; a DHT11 measures air temperature and relative humidity. The earlier plant-monitor brief specifies a capacitive soil sensor, DHT22, Gmail, WhatsApp, Telegram, and X. This implementation uses Gmail, Telegram, Discord, and Slack. The team reports instructor permission for these plant-monitor adaptations. Simulated moisture is not soil calibration, and the substituted channels are identified throughout this guide.

<a id="contents"></a>
**Contents**

[Project Overview](#overview) · [Features](#features) · [Learning Objectives](#learning-objectives) · [System Architecture](#architecture) · [FreeRTOS Architecture](#freertos-architecture) · [Hardware / Simulated Components](#hardware) · [Pin Configuration](#wiring) · [Task Design](#task-design) · [Inter-Task Communication](#inter-task-communication) · [State Machine](#state-machine) · [Repository Structure](#repository-map) · [Getting Started](#setup) · [Building the Project](#building-the-project) · [Unit Testing](#unit-testing) · [Static Code Analysis](#static-code-analysis) · [Functional Verification](#verification) · [Engineering Decisions](#engineering-decisions) · [Limitations](#limitations) · [Future Improvements](#future-improvements) · [References and Acknowledgments](#references)

<a id="overview"></a>
## Project Overview

The potentiometer makes dry, normal, and wet input levels repeatable on the bench without a soil sensor. The DHT11 supplies independent environmental readings. The firmware uses C, ESP-IDF, and its integrated FreeRTOS implementation. There is no Arduino code, `setup()`, or `loop()`.

The device sends directly to the four services. It has no application server, MQTT broker, cloud database, custom mobile app, or irrigation controller.

<a id="features"></a>
## Features

| Behavior | Current implementation |
|---|---|
| Acquisition period | 5 seconds with `vTaskDelayUntil()` |
| Input conversion | 12-bit ADC raw value mapped to a simulated 0–100% index |
| States | DRY below 30%; NORMAL from 30–70%; WET above 70% |
| Confirmation | 3 consecutive matching, valid, fresh ADC readings |
| Monitoring freshness | Reject samples older than 10 seconds or with future timestamps |
| Repeated-alert cooldown | 15 minutes independently for DRY and WET |
| Network setup | Phone-to-ESP32 BLE provisioning; credentials retained in NVS |
| Dispatch order | Slack, Discord, Telegram, then Gmail, sequentially |
| Time display | Captured UTC measurement shown in twelve-hour PhST (UTC+08:00) |
| Quality checks | Six monitoring cases; offline layout/MIME checks; build and Cppcheck records |

The repository includes the assembly photograph, editable technical report, and rendered PDF. The demonstration video is deferred, and several fault-path checks remain open. The [rubric checklist](docs/rubric-checklist.md) maps evidence and gaps to the original grading categories; unresolved checks remain listed there.

<a id="learning-objectives"></a>
## Learning Objectives

This project gives us practice in:

- Reading ADC and DHT measurements through ESP-IDF drivers, with errors kept separate from valid values.
- Splitting acquisition, monitoring, and network delivery into tasks with explicit priorities and blocking waits.
- Passing copied samples through queues and using event flags and task notifications for connection state.
- Keeping classification and cooldown logic separate from hardware so it can be tested.
- Checking firmware through builds, unit tests, static analysis, and recorded hardware observations.
- Documenting configuration, debugging decisions, and test limits so another developer can reproduce the work.

The supplied *Laboratory Activity No. 1: Real-Time Multisensor Room Monitoring System* also requires a mutex, Wokwi, display navigation, and an ACTIVE/INACTIVE state machine. Those are not implemented in this plant monitor. Its README structure is used here; its room-monitor requirements are not treated as completed.

<a id="architecture"></a>
## System Architecture

### System block diagram

```mermaid
flowchart LR
    POT[Potentiometer: simulated moisture] --> ADC[ESP32-S3 ADC]
    DHT[DHT11: air temperature and humidity] --> GPIO[ESP32-S3 GPIO]
    ADC --> FW[ESP-IDF and FreeRTOS]
    GPIO --> FW
    PHONE[Android provisioning app] -. BLE setup .-> FW
    FW <-->|Wi-Fi| NET[Internet]
    NET --> NTP[Time synchronization]
    NET --> SLACK[Slack HTTPS]
    NET --> DISCORD[Discord HTTPS]
    NET --> TELEGRAM[Telegram HTTPS]
    NET --> GMAIL[Gmail SMTP over TLS]
```

Figure: sensors connect to the ESP32-S3; BLE configures Wi-Fi, which carries time synchronization and service requests.

### Processing flow

```mermaid
flowchart TD
    READ[Acquire and timestamp] --> Q[Reading queue]
    Q --> SEQ[Check sequence; reset on gap]
    SEQ --> AGE{Age within 0 to 10 seconds?}
    AGE -->|No| DROP[Reset streak and discard]
    AGE -->|Yes| VALID{ADC result OK?}
    VALID -->|No| RESET[Reset streak and log error]
    VALID -->|Yes| PCT[Convert and classify]
    PCT --> CONF{Third consecutive match and state changed?}
    CONF -->|No| LOCAL[Continue local logging]
    CONF -->|Yes| COOL{Notification eligible?}
    COOL -->|No| SUP[Log cooldown suppression]
    COOL -->|Yes| EVENT[Queue event; record cooldown if queued]
    EVENT --> FORMAT[Format captured sample]
    FORMAT --> SEND[Attempt each external service]
```

DHT health is independent from ADC validity. A DHT timeout does not invalidate a valid moisture observation; its notification reports temperature/humidity as unavailable. A stale sample is discarded before either sensor is processed.

Figure: acquisition, validation, confirmation, cooldown, and dispatch in the order the firmware processes each sample.

<a id="freertos-architecture"></a>
## FreeRTOS Architecture

### Task-communication diagram

```mermaid
flowchart TB
    MAIN[app_main] --> START[app_tasks_start]
    MAIN --> CONN[connectivity_start]
    START --> S[Sensor: priority 5 / 4096 bytes]
    S -->|Copies sensor_reading_t| RQ[Reading queue: 4 samples]
    RQ --> M[Monitoring: priority 4 / 4096 bytes]
    M -->|Copies notification_event_t| NQ[Event queue: 4 events]
    NQ --> N[Notifications: priority 3 / 8192 bytes]
    N --> API[Slack then Discord then Telegram then Gmail]
    CONN --> EG[Event group: Wi-Fi / provisioning / time]
    CONN --> RC[Reconnect: priority 3 / 4096 bytes]
    EG -. readiness checks .-> N
    EG -. connection state .-> RC
    EVENTS[Wi-Fi / IP / provisioning events] --> EG
    EVENTS -->|Task notification| RC
```

Figure: samples and confirmed events pass through separate queues. Connectivity callbacks update readiness flags and wake the reconnect task.

### Scheduling and task states

The sensor task has priority 5, monitoring has priority 4, and notification delivery and Wi-Fi reconnection have priority 3. Sampling takes precedence over processing and network work. Monitoring needs to drain samples promptly; delivery can tolerate more delay. These choices have not been validated as hard real-time deadlines.

| State | Meaning in this firmware |
|---|---|
| Running | A task is executing, such as the sensor task reading the ADC |
| Ready | A task can execute and is waiting for a CPU to schedule it |
| Blocked | The sensor task waits for its next period; consumers wait on queues; reconnect waits for a notification or backoff |
| Suspended | No normal application path explicitly suspends these worker tasks |
| Deleted | No normal application path explicitly deletes these worker tasks |

`vTaskDelayUntil()` uses the previous scheduled wake time to set the next five-second period. A relative `vTaskDelay()` after each read would add the work's execution time to every interval and allow timing drift. A long overrun can still make a sample late; the delay API alone does not guarantee deadlines.

<a id="hardware"></a>
## Hardware / Simulated Components

| Item | Purpose | Details |
|---|---|---|
| ESP32-S3 N16R8 development board | Firmware, Wi-Fi, BLE | Module designation: 16 MB flash and 8 MB PSRAM; PSRAM operation unverified |
| Three-terminal potentiometer | Simulated moisture | Outer terminals across 3V3/GND; center wiper to GPIO1 |
| DHT11 HW-481 V0.2 module | Air temperature and humidity | Check the actual S/VCC/minus labels |
| Breadboard and jumper wires | Connections | All devices share ground |
| USB data cable | Power, upload, serial console | COM10 used during development; use your computer's port |
| Android phone | First-time provisioning | Espressif ESP BLE Provisioning app |
| Wi-Fi and Internet connection | Time and service requests | Network must support the ESP32-S3's 2.4 GHz Wi-Fi |

### Recorded build environment

| Tool or setting | Observed value |
|---|---|
| PlatformIO Core | 6.2.0 |
| Cppcheck | 2.11; reported scope `src` |
| PlatformIO Espressif32 platform | 7.1.2 |
| ESP-IDF | 6.1.0 |
| Xtensa toolchain package | `15.2.0+20251204` |
| Base board profile | `esp32-s3-devkitc-1` |
| Framework | `espidf` |
| Serial console | 115200 baud |
| Flash configuration | 16 MB |
| Factory app partition | 4 MB |

`platformio.ini` currently uses the unpinned platform identifier `espressif32`. A fresh installation may resolve different versions. Managed-component versions and hashes are in [dependencies.lock](dependencies.lock).

PlatformIO may describe the base profile as N8 / 8 MB / no PSRAM; that description does not identify the physical module. Flash size is overridden in this project. PSRAM operation has not been verified.

<a id="wiring"></a>
## Pin Configuration

Disconnect USB power before changing connections. Follow the actual GPIO labels rather than the position of a pin in a photograph of another board.

| Terminal | ESP32-S3 | Firmware mapping |
|---|---|---|
| Potentiometer outer terminal A | 3V3 | Supply end |
| Potentiometer center / wiper | GPIO1 | `ADC_UNIT_1`, `ADC_CHANNEL_0` |
| Potentiometer outer terminal B | GND | Ground end |
| DHT11 S | GPIO2 | `GPIO_NUM_2` |
| DHT11 VCC | 3V3 | Supply |
| DHT11 minus | GND | Common ground |

<img src="docs/assets/readme/wiring.svg" alt="Electrical nets: potentiometer across 3V3 and GND, wiper to GPIO1; DHT11 VCC to 3V3, S to GPIO2, minus to common GND. Labels are electrical identities, not physical header positions." width="100%">

The drawing shows electrical connections, not physical board pin positions. DHT module layouts vary. The code enables GPIO2's internal pull-up; the module's external pull-up was not independently measured.

If knob direction is reversed, swap only the potentiometer's two outer supply connections with power disconnected. Keep the center connected to GPIO1. Left-decreases/right-increases was discussed, but a separate direction acceptance test was not recorded.

### Assembled prototype

<p align="center">
  <a href="docs/images/hardware-setup.jpg"><img src="docs/images/hardware-setup.jpg" alt="Actual breadboard prototype with the ESP32-S3 N16R8 at left, rotary potentiometer below, and blue DHT11 module at right" width="100%"></a>
</p>

The actual bench assembly uses the ESP32-S3 N16R8, a rotary potentiometer, and the DHT11 module. Open the photo for full resolution. Refer to the electrical diagram and pin table for individual connections; some terminal labels are obscured in the photograph.

<a id="task-design"></a>
## Task Design

| Task | Responsibility | Trigger / period | Priority | Communication | Typical blocked condition |
|---|---|---|---|---|---|
| Sensor | Initializes ADC/DHT; timestamps and acquires samples | Five seconds | 5 | Sends copied samples to reading queue | `vTaskDelayUntil()` |
| Monitoring | Checks sequence/age, classifies, confirms, evaluates cooldown | Incoming sample | 4 | Receives readings; sends confirmed events | Waiting for reading queue |
| Notification | Formats a captured event and attempts each service | Incoming confirmed event | 3 | Receives event snapshot; calls service senders | Waiting for event queue or network I/O |
| Reconnect | Retries station association using stored credentials | Wi-Fi/provisioning task notification | 3 | Reads event flags; retries connection with backoff up to 30 seconds | Notification wait or backoff delay |

Sensor, monitoring, and reconnect each receive a 4096-byte stack; notification delivery receives 8192 bytes. These are ESP-IDF byte allocations, not measured stack headroom. Sensing has precedence over monitoring and networking when those tasks are ready on the same CPU; response deadlines have not been measured. The tasks are not explicitly pinned to cores.

<a id="inter-task-communication"></a>
## Inter-Task Communication

The sensor task owns hardware access. Queue sends copy structures by value, so a later acquisition cannot overwrite a queued sample. Each sample carries sequence, monotonic acquisition time, optional UTC time, ADC/DHT results, and values. Notification events copy the sample and an eight-byte state string. Monitoring owns its state/cooldown object. Only the notification task calls senders; Slack's static retry state relies on this single-caller design.

Both queues use nonblocking sends: a full queue logs a warning and drops the new item. A later sequence gap resets confirmation. Dropped notification transitions are not automatically replayed.

### Connectivity event flags

| Flag | Producer and changes | Consumer |
|---|---|---|
| `WIFI_READY_BIT` / `BIT0` | IP-acquired callback sets it; station-disconnect callback clears it | Readiness queries and reconnect task |
| `PROVISIONING_BIT` / `BIT1` | Setup path/provisioning start sets it; provisioning end clears it | Reconnect task pauses its attempts while setup is active |
| `TIME_READY_BIT` / `BIT2` | SNTP synchronization callback sets it; a Wi-Fi drop does not clear it | Acquisition time-valid check and sender readiness queries |

Wi-Fi and provisioning callbacks notify the reconnect task to perform delayed work outside the callbacks. These notifications request connection work; they do not carry sensor readings.

### Shared resources and the mutex requirement

Sensor hardware belongs to the sensor task, monitoring state belongs to the monitoring task, and external senders have one caller. Queues copy data and event-group APIs manage the readiness flags. There is no application-created FreeRTOS mutex in the current source. The supplied room-monitor lab explicitly requires a meaningful mutex and an explanation of its shared resource, competing tasks, and prevented failure. Single ownership does not satisfy that separate mutex requirement.

<a id="state-machine"></a>
## State Machine

The moisture state starts at `UNKNOWN`. Three matching valid readings confirm DRY, NORMAL, or WET. A new candidate resets the consecutive count; an ADC error, a missing sequence, or a stale sample breaks the streak.

```mermaid
stateDiagram-v2
    [*] --> UNKNOWN
    UNKNOWN --> DRY: 3 matching valid readings below 30%
    UNKNOWN --> NORMAL: 3 matching valid readings from 30% to 70%
    UNKNOWN --> WET: 3 matching valid readings above 70%
    DRY --> NORMAL: 3 NORMAL readings
    DRY --> WET: 3 WET readings
    NORMAL --> DRY: 3 DRY readings
    NORMAL --> WET: 3 WET readings
    WET --> DRY: 3 DRY readings
    WET --> NORMAL: 3 NORMAL readings
```

Figure: confirmed moisture states. Cooldown affects notification eligibility after a transition; it does not stop the local state from changing. This is separate from the ACTIVE/INACTIVE motion state machine required by the supplied room-monitor lab.

<a id="policy"></a>
### Sensor and notification policy

#### Conversion and thresholds

```text
simulated_percent = (raw × 100) / 4095
```

The ADC uses 12-bit readings and 12 dB attenuation. Integer division truncates the result: 0 maps to 0%, 4095 to 100%. This is not a calibrated voltage, knob angle, or soil water percentage; endpoint saturation is possible.

| Index | State | Demonstration meaning |
|---|---|---|
| Below 30% | DRY | Low input |
| 30–70%, inclusive | NORMAL | Middle input; recovery state |
| Above 70% | WET | High input |

Stationary raw ranges of 3345–3355 and 1814–1819 were observed at two positions. No smoothing was added. Thresholds were selected for bench demonstration, not a particular plant. A future real-sensor calibration must measure dry/wet soil endpoints, establish response direction, derive an index, and repeat threshold/fault tests. Those soil measurements have not been performed.

#### Validation

- ADC errors preserve the driver result; successful values must lie within 0–4095.
- DHT errors preserve the driver result; successful temperature/humidity must be finite, and humidity must lie within 0–100%.
- Caller outputs update only after success and validation.
- Temperature finiteness is checked, but a DHT-specific physical temperature-range check is not implemented.
- Monitoring rejects future acquisition timestamps or age above 10 seconds. Exactly 10 seconds is accepted by the comparison but not separately tested.
- ADC errors, stale rejection, and sequence gaps break the confirmation streak.

An in-range ADC value does not prove that the potentiometer is connected. Freshness is checked at monitoring, not again before each external delivery.

#### Confirmation, initial report, and recovery

The confirmed state starts at `UNKNOWN`. Three matching valid readings establish the initial state and queue an eligible first event. Later confirmed changes produce further events. Confirmation uses consecutive readings. Separate entry and exit hysteresis bands are not implemented.

At a five-second period the first-to-third sample span is about ten seconds. The initial two-second sensor delay explains confirmations near 12.5 seconds in recorded runs.

DRY and WET each have a 15-minute cooldown; NORMAL recovery remains eligible. The default is initialized in `monitoring_init()` as `15LL * 60LL * 1000000LL`. It is a field of `monitoring_t`, not a phone setting.

Cooldown starts on successful **enqueue**, not completed recipient delivery, and resets on reboot. Holding a state does not produce periodic reminders. Suppressed transitions are not automatically retried when cooldown expires. Failed events are not stored durably or replayed on reconnect.

#### Message contents and layout

The notification task passes one `notification_message_t` snapshot to all four senders. The shared [formatter](components/notifications/notification_format.c) chooses each service's native layout, keeping the same captured values. Example display values, not a new delivery observation:

```text
Plant-01
Condition update
State: DRY
Simulated moisture: 26%
Temperature: 28.0 °C
Humidity: 77.0%
Measured: 26 October 2026, 8:15:54 AM PhST
UTC+08:00
Reason: Confirmed moisture state
Moisture is simulated using a potentiometer.
```

| Service | Presentation |
|---|---|
| Gmail | Fluid green card with vertically stacked readings, smaller padding/type on narrow screens, measured time and reason; HTML plus a complete plain-text alternative and an inline plant mark |
| Telegram | Bold labels, grouped readings and captured PhST time, using HTML parse mode |
| Slack | Native header and full-width text sections; grouped readings wrap without a two-column field grid, with complete notification/screen-reader fallback text |
| Discord | Native colored embed with six full-width fields, no blank spacer, qualification footer, and mentions disabled |

The [approved phone-layout preview](docs/assets/notifications/mobile-design-preview.png) is illustrative; the [earlier design](docs/assets/notifications/design-preview.png) is retained for comparison. Inter is the preferred email font with Arial/system fallbacks; native chat fonts and exact spacing remain client-controlled. The firmware does not fetch remote fonts or images for the email mark.

Measurement Unix time is captured at acquisition start and kept unchanged. A copy is converted to PhST for display without changing the process timezone or monotonic cooldown/freshness timers. Clock-not-synchronized and DHT-unavailable paths retain explicit labels and the `Measured` field. The old failed-DHT timestamp omission is fixed. The serial clock-synchronization log remains UTC.

Plain/Telegram text has a 768-byte limit and HTML a 6144-byte limit. Formatting rejects invalid input and truncation. Initial, alert, and recovery messages still share the generic reason; no periodic summaries are added. See the [offline formatting and MIME test record](docs/results/notification-formatting-test.md). The [responsive follow-up](docs/results/responsive-notification-test.md) records 30 browser layouts from 320 to 1280 px, native payload checks, and a passing firmware build. These are offline checks; actual phone/web recipient rendering remains pending. The gallery below records the earlier UTC/plain-text checkpoint.

<a id="repository-map"></a>
## Repository Structure

Start with the [code guide](docs/code-guide.md) for a file-by-file explanation, ownership rules, error paths, and serial-log meanings. The same connections are summarized in Appendix C of the [technical report](docs/technical-report.pdf).

| Read in this order | What it does | Where its output goes |
|---|---|---|
| `src/main.c` | Starts tasks and connectivity | `app_tasks_start()` and `connectivity_start()` |
| `components/sensors/include/sensors.h` | Defines the sample shared by tasks | Acquisition, monitoring, notification snapshots |
| `components/sensors/sensors.c` | Reads GPIO1 ADC and GPIO2 DHT11; validates measurements | `sensor_task` puts samples in `reading_queue` |
| `components/monitoring/monitoring.c` | Converts, classifies, confirms, checks per-state cooldown | `monitoring_task` queues eligible transition snapshots |
| `src/app_tasks.c` | Owns application queues/tasks and a shared event snapshot | `notification_task` calls four senders sequentially |
| `components/connectivity/connectivity.c` | BLE provisioning, Wi-Fi recovery, SNTP, readiness flags | Acquisition timestamps and sender readiness queries |
| `components/notifications/notification_format.c` | Shared native layouts, PhST conversion, email HTML and fallbacks | Used by all four senders; tested without networking |
| `components/notifications/*.c` | Slack/Discord/Telegram HTTPS and Gmail SMTP | External services, then recipient applications |
| `test/test_monitoring/test_main.c` | Six monitoring logic tests | Unity results; test firmware replaces the application |

Headers declare interfaces; CMake compiles sources and exposes required components; `idf_component.yml` files declare managed packages. The [build-file guide](docs/code-guide.md#build-and-configuration-files) explains why all three are needed.

Documentation entry points: [guide](docs/README.md), [code guide](docs/code-guide.md), [grading coverage](docs/rubric-checklist.md), [test/access plan](docs/test-plan.md), and [results index](docs/results/README.md).

```text
.
├── README.md
├── platformio.ini
├── CMakeLists.txt
├── partitions.csv
├── sdkconfig.esp32-s3-devkitc-1
├── dependencies.lock
├── src/
│   ├── main.c                       # Startup only
│   ├── app_tasks.c                  # Tasks, queues, captured event data
│   ├── app_tasks.h
│   ├── CMakeLists.txt
│   └── idf_component.yml            # DHT dependency
├── components/
│   ├── sensors/                     # Acquisition and checks
│   ├── monitoring/                  # Conversion, states, cooldown
│   ├── connectivity/                # BLE, Wi-Fi, SNTP
│   └── notifications/
│       ├── notifications.c          # Slack and bounded retry policy
│       ├── discord.c
│       ├── telegram.c
│       ├── notification_format.c/.h  # Layouts, PhST, fallbacks
│       ├── assets/                  # Inline email mark and notice
│       ├── gmail.c
│       ├── config.example.h         # Placeholders, tracked
│       ├── config.local.h           # Private, ignored; create locally
│       ├── include/notifications.h
│       ├── CMakeLists.txt
│       └── idf_component.yml
├── scripts/                         # CMake refresh and offline format-test runner
├── tests/host/                      # Offline formatting/SMTP checks
├── test/test_monitoring/test_main.c
└── docs/
    ├── progress.md
    ├── results/                     # Test records and screenshots
    └── assets/readme/               # Header, logos, icons, wiring
```

Custom components expose APIs through their own `include/` directories and declare dependencies in CMake. Root `include/`, `lib/`, and `test/README` are PlatformIO scaffolding. `.pio/` and `managed_components/` are generated/downloaded content and are ignored.

The refresh script compares component CMake/manifest modification times against `build.ninja`, then touches root CMake to trigger reconfiguration. It addressed stale source lists encountered when adding sender files. Explicit `SRCS` entries are still required; future untested build changes can still need a clean rebuild.

<a id="setup"></a>
## Getting Started

### 1. Open the project root

Use VS Code with PlatformIO and Git. The first build may download the toolchain and managed components. Commands below are for a PowerShell/PlatformIO terminal.

```powershell
git clone https://github.com/xavieryyyyyy/esp32_smart-plant-monitoring-system.git
cd esp32_smart-plant-monitoring-system
```

Open the folder containing `platformio.ini`, `src/`, and `components/`. The original local folder was named `plant-monitor`; the clone's folder name does not need to match it.

### 2. Create the private configuration

When `config.local.h` does not already exist, copy the example once:

```powershell
Copy-Item components/notifications/config.example.h components/notifications/config.local.h
```

Edit the local file; keep the example sanitized:

```c
#pragma once

#define SLACK_WEBHOOK_URL "https://hooks.slack.com/services/REPLACE_ME"
#define DISCORD_WEBHOOK_URL "https://discord.com/api/webhooks/REPLACE_ME"
#define TELEGRAM_BOT_TOKEN "REPLACE_ME"
#define TELEGRAM_CHAT_ID "REPLACE_ME"
#define GMAIL_ADDRESS "REPLACE_ME@gmail.com"
#define GMAIL_APP_PASSWORD "REPLACE_ME"
#define GMAIL_RECIPIENT "REPLACE_ME@gmail.com"
```

Replace all seven values using [service setup](#integrations). The header is required to compile the notifications component. Placeholders cannot deliver messages. Wi-Fi credentials are sent from the phone, not placed in this header.

```powershell
git check-ignore components/notifications/config.local.h
```

Expected output: `components/notifications/config.local.h`.

### 3. Check configuration

```ini
[env:esp32-s3-devkitc-1]
platform = espressif32
board = esp32-s3-devkitc-1
framework = espidf
monitor_speed = 115200
board_upload.flash_size = 16MB
board_build.partitions = partitions.csv
extra_scripts = pre:scripts/refresh_component_cmake.py
test_framework = unity
test_build_src = no
```

The tracked `sdkconfig.esp32-s3-devkitc-1` includes the settings below. Use `pio run -t menuconfig` for configuration changes.

```ini
CONFIG_ESPTOOLPY_FLASHSIZE_16MB=y
CONFIG_BT_NIMBLE_ENABLED=y
CONFIG_ESP_PROTOCOMM_SUPPORT_SECURITY_VERSION_1=y
CONFIG_MBEDTLS_CERTIFICATE_BUNDLE=y
CONFIG_MBEDTLS_CERTIFICATE_BUNDLE_DEFAULT_FULL=y
CONFIG_MBEDTLS_CERTIFICATE_BUNDLE_CROSS_SIGNED_VERIFY=y
CONFIG_MBEDTLS_HAVE_TIME_DATE=y
```

Flash capacity and application capacity differ. [partitions.csv](partitions.csv) reserves NVS at `0x9000`, PHY data at `0xf000`, and a 4 MB factory app at `0x10000`. The earlier 1 MB app slot was too small after BLE support was added. This table has no OTA update slots.

### 4. Build, upload, and monitor

```powershell
pio run
pio device list
pio run -t upload
pio device monitor
```

If automatic port detection fails, substitute your board's port:

```powershell
pio run -t upload --upload-port COM10
pio device monitor --port COM10 --baud 115200
```

PlatformIO's Build checkmark compiles; Upload writes the board. Exit the monitor with **Ctrl+C** if it holds the port. Compilation, boot, sensor operation, and recipient delivery are separate checks.

<a id="architecture"></a>
## <img src="docs/assets/readme/icons/Workflow.svg" width="24" height="24" alt=""> Architecture and data ownership

### System block diagram

```mermaid
flowchart LR
    POT[Potentiometer: simulated moisture] --> ADC[ESP32-S3 ADC]
    DHT[DHT11: air temperature and humidity] --> GPIO[ESP32-S3 GPIO]
    ADC --> FW[ESP-IDF and FreeRTOS]
    GPIO --> FW
    PHONE[Android provisioning app] -. BLE setup .-> FW
    FW <-->|Wi-Fi| NET[Internet]
    NET --> NTP[Time synchronization]
    NET --> SLACK[Slack HTTPS]
    NET --> DISCORD[Discord HTTPS]
    NET --> TELEGRAM[Telegram HTTPS]
    NET --> GMAIL[Gmail SMTP over TLS]
```

### Task diagram

```mermaid
flowchart TB
    MAIN[app_main] --> START[app_tasks_start]
    MAIN --> CONN[connectivity_start]
    START --> S[Sensor: priority 5 / 4096 bytes]
    S -->|Copies sensor_reading_t| RQ[Reading queue: 4 samples]
    RQ --> M[Monitoring: priority 4 / 4096 bytes]
    M -->|Copies notification_event_t| NQ[Event queue: 4 events]
    NQ --> N[Notifications: priority 3 / 8192 bytes]
    N --> API[Slack then Discord then Telegram then Gmail]
    CONN --> EG[Event group: Wi-Fi / provisioning / time]
    CONN --> RC[Reconnect: priority 3 / 4096 bytes]
    EG -. readiness checks .-> N
    EG -. connection state .-> RC
    EVENTS[Wi-Fi / IP / provisioning events] --> EG
    EVENTS -->|Task notification| RC
```

| Task | Responsibility | Scheduling |
|---|---|---|
| Sensor | Initializes ADC/DHT; timestamps and acquires samples | `vTaskDelayUntil()`, five-second period |
| Monitoring | Checks sequence/age, classifies, confirms, evaluates cooldown | Blocks on reading queue |
| Notification | Formats one captured event; attempts each service | Blocks on event queue; networking runs here |
| Reconnect | Retries station association using stored credentials | Task notifications and backoff up to 30 seconds |

Stack allocations are ESP-IDF bytes, not measured headroom. Higher sensing priority gives it precedence over monitoring/network work; this is not a measured hard real-time guarantee. Tasks are not explicitly pinned to cores.

The sensor task owns hardware access. Queue sends copy structures by value, so a later acquisition cannot overwrite a queued sample. Each sample carries sequence, monotonic acquisition time, optional UTC time, ADC/DHT results, and values. Notification events copy the sample and an eight-byte state string. Monitoring owns its state/cooldown object. Only the notification task calls senders; Slack's static retry state relies on this single-caller design.

Both queues use nonblocking sends: a full queue logs a warning and drops the new item. A later sequence gap resets confirmation. Dropped notification transitions are not automatically replayed.

### Processing flow

```mermaid
flowchart TD
    READ[Acquire and timestamp] --> Q[Reading queue]
    Q --> SEQ[Check sequence; reset on gap]
    SEQ --> AGE{Age within 0 to 10 seconds?}
    AGE -->|No| DROP[Reset streak and discard]
    AGE -->|Yes| VALID{ADC result OK?}
    VALID -->|No| RESET[Reset streak and log error]
    VALID -->|Yes| PCT[Convert and classify]
    PCT --> CONF{Third consecutive match and state changed?}
    CONF -->|No| LOCAL[Continue local logging]
    CONF -->|Yes| COOL{Notification eligible?}
    COOL -->|No| SUP[Log cooldown suppression]
    COOL -->|Yes| EVENT[Queue event; record cooldown if queued]
    EVENT --> FORMAT[Format captured sample]
    FORMAT --> SEND[Attempt each external service]
```

DHT health is independent from ADC validity. A DHT timeout does not invalidate a valid moisture observation; its notification reports temperature/humidity as unavailable. A stale sample is discarded before either sensor is processed.

<a id="policy"></a>
## <img src="docs/assets/readme/icons/Activity.svg" width="24" height="24" alt=""> Sensor and notification policy

### Conversion and thresholds

```text
simulated_percent = (raw × 100) / 4095
```

The ADC uses 12-bit readings and 12 dB attenuation. Integer division truncates the result: 0 maps to 0%, 4095 to 100%. This is not a calibrated voltage, knob angle, or soil water percentage; endpoint saturation is possible.

| Index | State | Demonstration meaning |
|---|---|---|
| Below 30% | DRY | Low input |
| 30–70%, inclusive | NORMAL | Middle input; recovery state |
| Above 70% | WET | High input |

Stationary raw ranges of 3345–3355 and 1814–1819 were observed at two positions. No smoothing was added. Thresholds were selected for bench demonstration, not a particular plant. A future real-sensor calibration must measure dry/wet soil endpoints, establish response direction, derive an index, and repeat threshold/fault tests. Those soil measurements have not been performed.

### Validation

- ADC errors preserve the driver result; successful values must lie within 0–4095.
- DHT errors preserve the driver result; successful temperature/humidity must be finite, and humidity must lie within 0–100%.
- Caller outputs update only after success and validation.
- Temperature finiteness is checked, but a DHT-specific physical temperature-range check is not implemented.
- Monitoring rejects future acquisition timestamps or age above 10 seconds. Exactly 10 seconds is accepted by the comparison but not separately tested.
- ADC errors, stale rejection, and sequence gaps break the confirmation streak.

An in-range ADC value does not prove that the potentiometer is connected. Freshness is checked at monitoring, not again before each external delivery.

### Confirmation, initial report, and recovery

The confirmed state starts as `UNKNOWN`. Three matching valid readings establish the initial state and queue an eligible first event. Later confirmed changes produce further events. This uses consecutive readings rather than separate entry/exit hysteresis bands.

At a five-second period the first-to-third sample span is about ten seconds. The initial two-second sensor delay explains confirmations near 12.5 seconds in recorded runs.

DRY and WET each have a 15-minute cooldown; NORMAL recovery remains eligible. The default is initialized in `monitoring_init()` as `15LL * 60LL * 1000000LL`. It is a field of `monitoring_t`, not a phone setting.

Cooldown starts on successful **enqueue**, not completed recipient delivery, and resets on reboot. Holding a state does not produce periodic reminders. Suppressed transitions are not automatically retried when cooldown expires. Failed events are not stored durably or replayed on reconnect.

### Message contents and layout

The notification task passes one `notification_message_t` snapshot to all four senders. The shared [formatter](components/notifications/notification_format.c) chooses each service's native layout, keeping the same captured values. Example display values, not a new delivery observation:

```text
Plant-01
Condition update
State: DRY
Simulated moisture: 26%
Temperature: 28.0 °C
Humidity: 77.0%
Measured: 26 October 2026, 8:15:54 AM PhST
UTC+08:00
Reason: Confirmed moisture state
Moisture is simulated using a potentiometer.
```

| Service | Presentation |
|---|---|
| Gmail | Fluid green card with vertically stacked readings, smaller padding/type on narrow screens, measured time and reason; HTML plus a complete plain-text alternative and an inline plant mark |
| Telegram | Bold labels, grouped readings and captured PhST time, using HTML parse mode |
| Slack | Native header and full-width text sections; grouped readings wrap without a two-column field grid, with complete notification/screen-reader fallback text |
| Discord | Native colored embed with six full-width fields, no blank spacer, qualification footer, and mentions disabled |

The [approved phone-layout preview](docs/assets/notifications/mobile-design-preview.png) is illustrative; the [earlier design](docs/assets/notifications/design-preview.png) is retained for comparison. Inter is the preferred email font with Arial/system fallbacks; native chat fonts and exact spacing remain client-controlled. The firmware does not fetch remote fonts or images for the email mark.

Measurement Unix time is captured at acquisition start and kept unchanged. A copy is converted to PhST for display without changing the process timezone or monotonic cooldown/freshness timers. Clock-not-synchronized and DHT-unavailable paths retain explicit labels and the `Measured` field. The old failed-DHT timestamp omission is fixed. The serial clock-synchronization log remains UTC.

Plain/Telegram text has a 768-byte limit and HTML a 6144-byte limit. Formatting rejects invalid input and truncation. Initial, alert, and recovery messages still share the generic reason; no periodic summaries are added. See the [offline formatting and MIME test record](docs/results/notification-formatting-test.md). The [responsive follow-up](docs/results/responsive-notification-test.md) records 30 browser layouts from 320 to 1280 px, native payload checks, and a passing firmware build. These are offline checks; actual phone/web recipient rendering remains pending. The gallery below records the earlier UTC/plain-text checkpoint.

<a id="wifi"></a>
## <img src="docs/assets/readme/icons/Wifi.svg" width="24" height="24" alt=""> Wi-Fi, BLE provisioning, and time

BLE configures Wi-Fi; it does not deliver Internet notifications. The ESP32 runs NimBLE and Espressif `network_provisioning`, using security version 1 and a generated proof-of-possession code.

### First connection

1. Upload the application and open the monitor.
2. On an unprovisioned board, find the logged device name beginning `PROV_PLANT_`.
3. Open **ESP BLE Provisioning** on Android, allow its required Bluetooth permissions, and select the device.
4. Enter the private setup code shown in the monitor. Do not include it in public screenshots.
5. Select Wi-Fi and send credentials.
6. Confirm IP acquisition, credential acceptance, and setup completion. BLE provisioning ends and its configured cleanup releases Bluetooth memory.
7. Wait for `TIME: Clock synchronized` before expecting service requests.

The current workflow uses the printed name/code, not a generated QR code. Provisioning credential failure allows another setup attempt.

### Saved connections and recovery

NVS retains credentials after restart. The provisioned path starts station mode without onboarding. Wi-Fi event handlers and task notifications drive retries at 1, 2, 4, 8, 16, then up to 30-second delays. Temporary disconnects do not require restarting the board.

The [device-originated disconnect test](docs/results/wifi-reconnection-test.md) reacquired IP about 4.83 seconds after disconnection. The shared router was not changed. Router outage, prolonged unavailability, and sensing continuity during the exact disconnected interval are not proven by that excerpt.

SNTP uses `pool.ntp.org`; synchronization sets the time-ready flag. All sender functions check network/time readiness. An event dispatched before readiness can fail and is not automatically replayed; generate a new confirmed transition after readiness.

**Changing Wi-Fi credentials:** no user-facing reset/reprovision command is implemented. Rebooting does not erase saved credentials. A controlled reset procedure still needs implementation/verification; full flash erase is not a normal demonstration step.

<a id="integrations"></a>
## <img src="docs/assets/readme/icons/Send.svg" width="24" height="24" alt=""> Service setup

| Service | Role | Credentials | Firmware acceptance check |
|---|---|---|---|
| <img src="docs/assets/readme/gmail.svg" width="18" alt=""> Gmail | Email record | Address and app password | Expected SMTP codes, including post-DATA `250` |
| <img src="docs/assets/readme/telegram.svg" width="18" alt=""> Telegram | Personal bot alert | Token and chat ID | HTTP `200` plus JSON `ok: true` |
| <img src="docs/assets/readme/discord.svg" width="18" alt=""> Discord | Channel update | Webhook URL | HTTP `200` with `wait=true` |
| <img src="docs/assets/readme/slack.svg" width="18" alt=""> Slack | Workspace update | Webhook URL | HTTP `200` |

Requests originate on the ESP32; no paid relay is configured. Provider eligibility, limits, and future pricing remain provider-controlled; this guide does not promise unlimited free service. Only Slack has a retry loop. Failure in one sender is logged and later senders are still attempted.

<details>
<summary><strong>Gmail account setup and SMTP flow</strong></summary>

1. Use a Google account eligible for app passwords and enable 2-Step Verification where required.
2. Create an app password for this device. Work/school policies may prevent this; see [Google's account guidance](https://support.google.com/accounts/answer/185833).
3. Set `GMAIL_ADDRESS`, the 16-character `GMAIL_APP_PASSWORD` without display spaces, and `GMAIL_RECIPIENT` in the private header.
4. Sender/recipient may be the same account for testing; they remain separate fields.
5. Trigger an event and compare the actual inbox message with its device log.

The sender uses immediate TLS at `smtp.gmail.com:465`, then `EHLO`, `AUTH LOGIN`, `MAIL FROM`, `RCPT TO`, `DATA`, and `QUIT`. MIME body transfer is Base64; Base64 is encoding, while TLS encrypts the connection. The email `Date` header is submission time; the message body carries captured acquisition time displayed in PhST, including when the DHT is unavailable. The MIME message contains plain-text and HTML alternatives plus an inline PNG; Base64 lines stay within 76 characters.

Codes `235` and post-DATA `250` were observed, followed by inbox delivery. SMTP acceptance alone is not inbox proof. Account password changes may revoke app passwords. OAuth refresh, Gmail retries, and delivery receipts are not implemented.

</details>

<details>
<summary><strong>Telegram bot and chat ID</strong></summary>

1. Open the verified `@BotFather`, use `/newbot`, and save the token privately.
2. Open the new bot, send `/start`, then a fresh message.
3. Read `message.chat.id` from the bot's `getUpdates` response. If empty, send another fresh message. Do not publish token-bearing URLs or private response data.
4. Set `TELEGRAM_BOT_TOKEN` and the quoted `TELEGRAM_CHAT_ID` in the local header.
5. Trigger an event and inspect the recipient chat.

See the official [bot guide](https://core.telegram.org/bots/features#botfather) and [Bot API](https://core.telegram.org/bots/api).

The sender posts JSON `chat_id`, formatted `text`, and `parse_mode: HTML` to `sendMessage`. It bounds the response buffer to 4096 bytes, detects overflow, parses JSON, and requires `ok: true`. The token is in the API URL and must not appear in diagnostics. This firmware does not implement inbound commands or replies; `/start` establishes the recipient conversation.

</details>

<details>
<summary><strong>Discord incoming webhook</strong></summary>

1. In a channel/server you control, create an incoming webhook in its integration settings.
2. Set `DISCORD_WEBHOOK_URL` to the plain `https://discord.com/api/webhooks/...` URL, without query parameters or a fragment.
3. The firmware appends `?wait=true`; trigger an event and check its channel.

JSON uses a native `embeds` payload and disables automatic mention parsing with `allowed_mentions`. No separately hosted bot is needed. HTTPS uses a 10-second configured client timeout and disables automatic redirects. See [Discord's webhook reference](https://docs.discord.com/developers/resources/webhook).

</details>

<details>
<summary><strong>Slack incoming webhook and retry policy</strong></summary>

1. Create an app for your Slack workspace.
2. Enable Incoming Webhooks, add a workspace webhook, and authorize its channel.
3. Set `SLACK_WEBHOOK_URL` to the generated `https://hooks.slack.com/services/...` URL.
4. Trigger a confirmed event and inspect the channel.

Only the webhook is used: Slack CLI, Bolt, Socket Mode, bot events, and bot tokens are unnecessary for this path. See [Slack's incoming-webhook guide](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks/).

The sender posts native `blocks` plus complete fallback `text`, with up to three attempts. Selected temporary errors use roughly two- then four-second waits. A `429` uses a numeric `Retry-After`; a missing/invalid value pauses Slack until restart. A required wait above the 30-second waiting budget abandons that event while retaining the deadline. This is not a total transaction deadline.

Controlled 503/429 injections tested attempt limits and delays, not real header parsing. Ambiguous transport retries may duplicate delivery. HTTP 200 is checked, but the body is not independently required to equal `ok`.

</details>

<a id="security"></a>
## <img src="docs/assets/readme/icons/ShieldCheck.svg" width="24" height="24" alt=""> Security and error handling

All senders attach ESP-IDF's root certificate bundle. Date checking is enabled and sends require synchronized time. Full-bundle/cross-signed support was enabled without disabling certificate verification.

| Area | Implemented | Limit |
|---|---|---|
| Credentials | Ignored private header, sanitized example; Wi-Fi in NVS | Secrets compiled into firmware; encrypted storage and secure boot unverified |
| Time | SNTP gate, captured UTC measurement time | No readiness-triggered replay or independent clock calibration |
| TLS | Root bundle and certificate date checking | Invalid-date certificate rejection not tested |
| HTTPS | 10-second configured client timeout; no automatic redirects | Not a guaranteed total dispatch deadline |
| SMTP | Verified TLS, expected reply codes, bounded reply processing | Multi-command session can exceed one client timeout |
| Retries | Slack attempt limit and rate-delay logic | Other channels lack retry loops |
| Queue pressure | Fixed capacities and logged drops | No durable queue, replay, or overflow experiment |
| Sensor errors | Independent result codes; failed DHT values not used | Finite implausible temperature and in-range wiring faults can pass |

The BLE proof-of-possession code is printed for local setup and remains private. Exclude it, tokens, passwords, full credential URLs, and private recipient identifiers from public evidence. Compiled firmware contains configured secrets and is not a sanitized release artifact. Git ignore rules do not remove secrets already committed.

<a id="verification"></a>
## <img src="docs/assets/readme/icons/ClipboardCheck.svg" width="24" height="24" alt=""> Verification and acceptance evidence

These records distinguish hardware observations, controlled fault injection, and pending checks. API acceptance and visible recipient delivery are separate evidence.

### T1–T8 from the brief

| Case | Required behavior | Evidence and current result | Status |
|---|---|---|---|
| T1 Startup/sensing | Periodic sensors, units, timestamps | [Timestamped delivery](docs/results/slack-delivery-test.md); DHT intermittently times out | Observed with limits |
| T2 Calibration/states | Controlled dry/wet soil conditions | [Potentiometer conversion and three states](docs/progress.md) | Adapted; soil calibration absent |
| T3 Invalid readings | Flag missing, implausible, invalid, stale inputs | [DHT disconnect](docs/results/dht11-disconnection-test.md), [numeric checks](docs/results/sensor-validation-test.md), [stale injection](docs/results/stale-sample-test.md) | Partial; numeric rejection injection pending |
| T4 Policy | Real confirmed alert and cooldown suppression | [DRY → NORMAL → DRY](docs/results/notification-cooldown-test.md); six tests passed with screenshot evidence | Observed; queue-based cooldown limits apply |
| T5 Wi-Fi loss | Detect loss, keep monitoring, reconnect | [Device-originated disconnect](docs/results/wifi-reconnection-test.md), about 4.83-second recovery | Partial; router outage/precise sensing continuity unproven |
| T6 Service errors | Log rejection and bound retries | [Slack 503/429 injection](docs/results/slack-retry-test.md) | Partial; other channels and parser cases pending |
| T7 Four channels | Matching real recipient outputs | [Same-event screenshots and serial results](docs/results/four-channel-delivery-test.md): NORMAL, 45%, 30 C, 72% RH, 05:23:26 UTC | Passed for earlier checkpoint; new layout receipt pending |
| T8 Restart/recovery | Restart without hanging or disclosure | Saved Wi-Fi reused; [development observations](docs/progress.md) | Observed; endurance/repeated-cycle testing pending |

### Unit tests

```powershell
pio test -f test_monitoring
```

The current [Unity suite](test/test_monitoring/test_main.c) contains six cases:

1. Classification boundaries: 29%, 30%, 70%, 71%.
2. Confirmation on the third match, without repeat confirmation.
3. Reset requires three new matching readings.
4. DRY cooldown immediately before and at 15 minutes.
5. Independent DRY/WET cooldown clocks.
6. NORMAL recovery eligibility during cooldown.

The expanded run passed all six tests in 123.671 seconds, including build and upload. The [updated test record](docs/results/monitoring-unit-tests.md) includes the [six-test screenshot](docs/results/monitoring-six-tests.png), the original three-test baseline, and observations after restoring the normal application. The older baseline predates cooldown implementation.

Cooldown tests use synthetic time, not a 15-minute hardware wait. The six-case monitoring suite does not cover raw conversion, message formatting, numeric rejection, physical ADC error, sequence gaps, or overflow. Formatting now has a separate offline suite described below. Reset is exercised directly, not through a physical ADC fault.

**Tests upload a test application. Restore production firmware afterward:**

```powershell
pio run -t upload
pio device monitor
```

### Offline layout, PhST, and email tests

```powershell
python scripts/test_notification_format.py
```

This uses an installed GCC-compatible compiler and managed cJSON source. It never reads the private header, uploads firmware, or contacts a service. Pass `--cc "C:/path/to/gcc.exe"` if needed. Seventeen formatting cases passed under the default host timezone and explicit `UTC0`/`PST8PDT` settings. On Windows, three simulated full Gmail sessions verified parsed MIME alternatives, the inline PNG, 76-character Base64 limits, captured/fallback fields, and one DATA terminator; a failed-write case verified connection cleanup. These are host checks, separate from the six ESP32 monitoring tests and real recipient evidence.

### Compiler and static analysis

```powershell
pio run -t clean
pio run 2>&1 | Tee-Object -FilePath build-check.log
Select-String -Path build-check.log -Pattern 'warning:|warning!'
pio check --skip-packages
```

The clean build succeeded and warning search returned no matches. Cppcheck passed with **0 high, 0 medium, 2 low** after a shadowed timestamp was removed. The remaining `unusedFunction` reports are `app_main` (ESP-IDF entry point) and `app_tasks_start` (called from `src/main.c`). Reported scope is `src`, not verified custom-component coverage. A fresh review verified Cppcheck **2.11**; see the [analysis record](docs/results/static-analysis.md) and [captured output](docs/results/static-analysis-output.txt).

[Compiler record](docs/results/compiler-build-check.md) · [Analysis record](docs/results/static-analysis.md). `build-check.log` was kept local; the repository does not contain every raw capture.

### Fault experiments and cleanup

| Experiment | Observation | Evidence |
|---|---|---|
| DHT signal disconnected | Four timeouts, ADC monitoring continued; later DHT reads recovered | [Record](docs/results/dht11-disconnection-test.md) |
| Device Wi-Fi disconnect | Automatic IP reacquisition after one forced disconnect | [Record](docs/results/wifi-reconnection-test.md) |
| Slack injected 503 | Three attempts, roughly 2/4-second waits | [Record](docs/results/slack-retry-test.md) |
| Slack injected 429 | Injected 3-second wait respected; attempts stopped | [Record](docs/results/slack-retry-test.md) |
| Cooldown | Repeated DRY suppressed; NORMAL allowed | [Record](docs/results/notification-cooldown-test.md) |
| TLS date setting | All four services accepted requests after enabling date checks | [Record](docs/results/tls-date-validation-test.md) |
| Sensor validation regression | Three states still worked; DHT recovered next cycle after timeout | [Record](docs/results/sensor-validation-test.md) |
| Old timestamp injection | Third sample aged 11 seconds, rejected; fresh streak reconfirmed | [Record](docs/results/stale-sample-test.md) |

Temporary disconnect, retry-injection, and timestamp test code was removed after each experiment. Cleanup runs are recorded; these are not normal-operation triggers.

<a id="gallery"></a>
## <img src="docs/assets/readme/icons/ScanLine.svg" width="24" height="24" alt=""> Recipient delivery gallery

These screenshots show the earlier UTC/plain-text presentation. Real receipt of the new PhST/native layouts remains pending.

These four screenshots show the same Plant-01 event measured at **2026-10-26 05:23:26 UTC**: NORMAL, 45% simulated moisture, 30.0 C, and 72.0% RH. The [matching-event record](docs/results/four-channel-delivery-test.md) includes the serial results and screenshot comparison. Earlier DRY entries visible in Discord and Slack are separate events.

<table>
  <tr>
    <td width="50%" valign="top" align="left">
      <a href="docs/results/final-gmail.png"><img src="docs/assets/readme/evidence-gmail.png" alt="Gmail matching-event evidence; open for the full-resolution screenshot" width="100%"></a><br>
      <a href="docs/results/gmail-delivery-test.md">SMTP and inbox test record</a>
    </td>
    <td width="50%" valign="top" align="left">
      <a href="docs/results/final-telegram.png"><img src="docs/assets/readme/evidence-telegram.png" alt="Telegram matching-event evidence; open for the full-resolution screenshot" width="100%"></a><br>
      <a href="docs/results/telegram-delivery-test.md">HTTP and bot-chat test record</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="left">
      <a href="docs/results/final-discord.png"><img src="docs/assets/readme/evidence-discord.png" alt="Discord matching-event evidence; open for the full-resolution screenshot" width="100%"></a><br>
      <a href="docs/results/discord-delivery-test.md">Webhook delivery test record</a>
    </td>
    <td width="50%" valign="top" align="left">
      <a href="docs/results/final-slack.png"><img src="docs/assets/readme/evidence-slack.png" alt="Slack matching-event evidence; open for the full-resolution screenshot" width="100%"></a><br>
      <a href="docs/results/slack-delivery-test.md">Timestamped Slack test record</a>
    </td>
  </tr>
</table>

### Reproduce the demonstration

1. Wire the hardware, complete private configuration, and upload production firmware.
2. Provision Wi-Fi if needed; wait for IP acquisition and clock synchronization.
3. Hold below 30% for three samples to confirm DRY. Record the acquisition timestamp, service results, and actual received outputs.
4. Move into 30–70%, hold for three samples, and confirm NORMAL/recovery delivery.
5. Move above 70%, hold, and confirm WET delivery.
6. Return through NORMAL to DRY within 15 minutes of the first DRY, without rebooting. Verify the confirmed local state and suppressed repeated notification.
7. Show that sampling continues during network operations.
8. Capture one matching event across the four recipients and its serial log. The [recorded final event](docs/results/four-channel-delivery-test.md) demonstrates this step.

About 15 seconds at a stable setting normally provides three samples regardless of sampling phase. Fast consecutive transitions can create a delivery backlog: events carry acquisition-time values, not the newest values at send time.

**Technical report:** [read the PDF](docs/technical-report.pdf) or [edit the Markdown](docs/technical-report.md). The report includes all three authors, B186, captioned figures/tables, methods, results, and stated limitations. A short narrated video or instructor-directed live demonstration remains to be completed.

<a id="lab-requirements"></a>
## <img src="docs/assets/readme/icons/ClipboardCheck.svg" width="24" height="24" alt=""> Laboratory requirements and deliverables

Assignment source: **BCA152 Project No. 1: Smart Plant Monitoring System Using ESP32, FreeRTOS, and Internet Communication Services**, prepared by Asst. Prof. Paul Rodolf P. Castor, September 2026. This matrix covers its six tasks; it is a progress record, not a predicted grade.

| Requirement | Implementation / evidence | Gap or adaptation |
|---|---|---|
| System design and notification policy | [Overview](#overview), [policy](#policy), Git history | Generic reason labels; no periodic summaries |
| Block, wiring, task, and data-flow diagrams | [Wiring](#wiring), [architecture](#architecture) | Assembly photo and four diagram types included in the PDF |
| Board-specific GPIO map | GPIO1 ADC1 CH0; GPIO2 DHT11; 3V3/GND table | Board marking visible in assembly photo; not all pin labels are readable |
| Capacitive sensor and DHT22 | Potentiometer and DHT11 | Instructor-approved adaptation reported |
| Soil calibration and credible units | Raw ranges, simulated mapping, Celsius and % RH | Dry/wet soil endpoints absent |
| ESP-IDF, no Arduino, modular C | `framework = espidf`, CMake, custom components | No Arduino code used |
| Acquisition, processing, communication tasks | Active FreeRTOS tasks and two queues | Stack margin/overflow experiments pending |
| Queue plus another signaling mechanism | Event group and task notifications | Ownership and priorities described above |
| Connectivity recovery | Event-driven backoff and disconnect test | Router/prolonged outage coverage incomplete |
| Four Internet channels | Gmail/Telegram; Discord/Slack replacing WhatsApp/X | Substitution must remain visible to reviewer |
| Real matching delivery evidence | [Four screenshots and serial evidence for one event](docs/results/four-channel-delivery-test.md) | Verified for the adapted channel set |
| TLS, secrets, timeouts, rate limits | Certificate bundle/date checks; private config; Slack retries | Other-channel handling incomplete; at-rest secrets not hardened |
| Missing/implausible/invalid/stale data | Driver results, finite/RH/raw checks, monotonic age guard | Numeric injection and physical-fault coverage incomplete |
| Unit tests: conversion, classification, persistence, formatting | Six monitoring cases plus offline layout/MIME checks | Raw conversion tests absent; formatting covered offline; no separate hysteresis bands |
| Integration/reliability/static analysis | Linked experiments, compiler review, Cppcheck | Cppcheck 2.11 recorded; component coverage, endurance, stack/overflow work pending |
| Reproducible source and safe config | Build guide, manifests, lock file, private/example split | Platform unpinned; clean-clone build not verified in this documentation task |
| Technical report PDF | [Rendered report](docs/technical-report.pdf), [editable source](docs/technical-report.md), and [rebuild instructions](docs/report-source/README.md) | Prepared and reviewed by the builder; final team/submission review and demonstration remain |
| Demonstration | Reproduction sequence above | Video/live demonstration and final materials pending |

The original PDF assesses its channels independently. Discord is not labeled WhatsApp, nor Slack labeled X. The builder's reported permission for substitutions should accompany the submission explanation.

<a id="repository-map"></a>
## <img src="docs/assets/readme/icons/FolderTree.svg" width="24" height="24" alt=""> Repository map

Start with the [code guide](docs/code-guide.md) for a file-by-file explanation, ownership rules, error paths, and serial-log meanings. The same connections are summarized in Appendix C of the [technical report](docs/technical-report.pdf).

| Read in this order | What it does | Where its output goes |
|---|---|---|
| `src/main.c` | Starts tasks and connectivity | `app_tasks_start()` and `connectivity_start()` |
| `components/sensors/include/sensors.h` | Defines the sample shared by tasks | Acquisition, monitoring, notification snapshots |
| `components/sensors/sensors.c` | Reads GPIO1 ADC and GPIO2 DHT11; validates measurements | `sensor_task` puts samples in `reading_queue` |
| `components/monitoring/monitoring.c` | Converts, classifies, confirms, checks per-state cooldown | `monitoring_task` queues eligible transition snapshots |
| `src/app_tasks.c` | Owns application queues/tasks and a shared event snapshot | `notification_task` calls four senders sequentially |
| `components/connectivity/connectivity.c` | BLE provisioning, Wi-Fi recovery, SNTP, readiness flags | Acquisition timestamps and sender readiness queries |
| `components/notifications/notification_format.c` | Shared native layouts, PhST conversion, email HTML and fallbacks | Used by all four senders; tested without networking |
| `components/notifications/*.c` | Slack/Discord/Telegram HTTPS and Gmail SMTP | External services, then recipient applications |
| `test/test_monitoring/test_main.c` | Six monitoring logic tests | Unity results; test firmware replaces the application |

Headers declare interfaces; CMake compiles sources and exposes required components; `idf_component.yml` files declare managed packages. The [build-file guide](docs/code-guide.md#build-and-configuration-files) explains why all three are needed.

Documentation entry points: [guide](docs/README.md), [code guide](docs/code-guide.md), [grading coverage](docs/rubric-checklist.md), [test/access plan](docs/test-plan.md), and [results index](docs/results/README.md).


```text
.
├── README.md
├── platformio.ini
├── CMakeLists.txt
├── partitions.csv
├── sdkconfig.esp32-s3-devkitc-1
├── dependencies.lock
├── src/
│   ├── main.c                       # Startup only
│   ├── app_tasks.c                  # Tasks, queues, captured event data
│   ├── app_tasks.h
│   ├── CMakeLists.txt
│   └── idf_component.yml            # DHT dependency
├── components/
│   ├── sensors/                     # Acquisition and checks
│   ├── monitoring/                  # Conversion, states, cooldown
│   ├── connectivity/                # BLE, Wi-Fi, SNTP
│   └── notifications/
│       ├── notifications.c          # Slack and bounded retry policy
│       ├── discord.c
│       ├── telegram.c
│       ├── notification_format.c/.h  # Layouts, PhST, fallbacks
│       ├── assets/                  # Inline email mark and notice
│       ├── gmail.c
│       ├── config.example.h         # Placeholders, tracked
│       ├── config.local.h           # Private, ignored; create locally
│       ├── include/notifications.h
│       ├── CMakeLists.txt
│       └── idf_component.yml
├── scripts/                         # CMake refresh and offline format-test runner
├── tests/host/                      # Offline formatting/SMTP checks
├── test/test_monitoring/test_main.c
└── docs/
    ├── progress.md
    ├── results/                     # Test records and screenshots
    └── assets/readme/               # Header, logos, icons, wiring
```

Custom components expose APIs through their own `include/` directories and declare dependencies in CMake. Root `include/`, `lib/`, and `test/README` are PlatformIO scaffolding. `.pio/` and `managed_components/` are generated/downloaded content and are ignored.

The refresh script compares component CMake/manifest modification times against `build.ninja`, then touches root CMake to trigger reconfiguration. It addressed stale source lists encountered when adding sender files. Explicit `SRCS` entries are still required; future untested build changes can still need a clean rebuild.

<a id="troubleshooting"></a>
## <img src="docs/assets/readme/icons/Wrench.svg" width="24" height="24" alt=""> Troubleshooting and development findings

<details>
<summary><strong>Build passed, but old behavior remains on the board</strong></summary>

Save, upload to the correct port, reopen the monitor, and inspect boot/app information. Build alone does not flash the board. A `-dirty` suffix indicates uncommitted source at build time; it is not a boot failure or proof of the exact current checkout.

</details>

<details>
<summary><strong>DHT11 phase-B timeout</strong></summary>

Check S/VCC/minus, supply, GPIO2, common ground, and connections. Extra startup delay and input pull-up alone did not resolve the initial timeout. Presetting GPIO2 high before direction/pull-up setup was followed by successful first reads.

A direction-switching low pulse remains a hypothesis, not a scope-confirmed cause. Later runs still had intermittent timeouts, recovering on the next sample. The error is handled, not proven fixed. See [startup investigation](docs/progress.md), [disconnection evidence](docs/results/dht11-disconnection-test.md), and [regression](docs/results/sensor-validation-test.md).

</details>

<details>
<summary><strong>Undefined reference to a new sender</strong></summary>

Match declaration/definition names; keep the definition at file scope; list its `.c` in component `SRCS`; declare the application dependency. Save first. If CMake remains stale:

```powershell
pio run -t clean
pio run
```

The refresh pre-script addresses the component-configuration case observed. Do not install an unrelated library for a missing project source.

</details>

<details>
<summary><strong>connectivity.h or json component missing</strong></summary>

Consumers of `connectivity.h` must declare the `connectivity` CMake dependency. The old component name `json` failed under this environment; the project now declares managed `espressif/cjson`. Keep the checked-in manifests/lock file rather than adding an Arduino dependency.

If compilation succeeds but editor underlines persist, rebuild PlatformIO's IntelliSense index before changing includes.

</details>

<details>
<summary><strong>App too large or flash-size mismatch</strong></summary>

Physical flash was set to 16 MB while the original app slot stayed at 1 MB. The custom table supplies 4 MB. Check both the SDK flash symbol and `board_upload.flash_size`, plus `board_build.partitions`.

An earlier build used approximately 1.12 MB of that 4 MB slot; this is historical, not the current binary size.

</details>

<details>
<summary><strong>Discord trusted-root failure</strong></summary>

The recorded failure was followed by success with full-bundle/cross-signed verification support. Keep verification enabled. Check synchronized time and configuration before diagnosing the remote chain; the original chain was not independently captured.

</details>

<details>
<summary><strong>Gmail local configuration rejected</strong></summary>

The validator checks address shape and a 16-character app password. Remove display spaces, not actual password characters. Use an eligible account and an app password, not the ordinary account password. Keep values out of shared logs.

</details>

<details>
<summary><strong>No new message while samples continue</strong></summary>

Holding a state intentionally does not send repeatedly. Change ranges for three samples, check cooldown, clock/network readiness, sender errors, full-queue logs, placeholders, and the selected recipient. A failed event does not replay on reconnection.

Reboot establishes an initial state again and clears cooldown. Similar messages from separate boots do not by themselves establish retry duplication; ambiguous retries can also cause duplicates.

</details>

<details>
<summary><strong>NimBLE advertising error at provisioning cleanup</strong></summary>

One run logged advertising error `rc = 30` during cleanup after acceptance/IP acquisition. Saved-credential connection worked afterward. This teardown error was observed, not fully diagnosed or fixed.

</details>

<a id="limitations"></a>
## <img src="docs/assets/readme/icons/CircleAlert.svg" width="24" height="24" alt=""> Known limits and next work

| Area | Remaining work |
|---|---|
| Physical measurements | Soil calibration, DHT accuracy comparison/timing investigation, verified PSRAM use |
| Message completeness | Timestamp in DHT-failure branch, distinct reasons, formatting tests |
| Delivery | Durable queue/replay, per-service tracking, guaranteed eventual delivery; cooldown currently starts at enqueue |
| Freshness | Event age before each sender; queue waiting can produce old messages |
| Connectivity | Reprovision trigger, prolonged outage and endurance tests |
| API resilience | Other-channel retry/rate/error handling; Slack parser/failure coverage |
| Verification | Raw conversion, live new-layout receipt, numeric injection, stack margins, queue pressure, sequence gap, certificate rejection, custom-component analysis |
| Submission | Author review of the completed report and video/live demo |

These items remain visible so a reviewer can separate implementation from proof. Changes need their own reviewed milestones and repeat-test evidence.

<a id="history"></a>
## <img src="docs/assets/readme/icons/GitBranch.svg" width="24" height="24" alt=""> Development history

| Commit | Milestone |
|---|---|
| `6c66fee` | Initial ESP-IDF project |
| `a1ef481` | ADC acquisition and flash configuration |
| `38fdaab` | DHT11 and startup adjustment |
| `d8932b1` | Simulated moisture classification |
| `e90bb46` | Three-reading confirmation |
| `c32d6a9`, `7de0a2b` | Monitoring extraction |
| `2a18d38` | Sensor component |
| `40bfc37` | Sensor/monitoring tasks |
| `cbf60e9` | Queued notification task |
| `a6509fe` | BLE provisioning and saved Wi-Fi |
| `a78fe1e`, `ce6da8a` | Slack and acquisition timestamps |
| `88332e0` | Bounded Slack retries |
| `31e3fa0` | Discord delivery |
| `703f2a1` | Component CMake refresh |
| `6e9b5af` | Telegram delivery |
| `11a2918` | Gmail SMTP |
| `08c1c6f` | Baseline unit tests |
| `db3b173` | Per-condition cooldown and expanded tests |
| `277b9ad` | TLS date checks |
| `a393270` | Sensor-value validation |
| `1b65beb` | Monitoring freshness |
| `6d2c3f9`, `c67cb27` | Build/Cppcheck review and shadowing cleanup |

[Development record](docs/progress.md) · [Complete Git history](https://github.com/xavieryyyyyy/esp32_smart-plant-monitoring-system/commits/main). Test files describe their original test-time firmware; older statements do not override current source.

<a id="references"></a>
## <img src="docs/assets/readme/icons/Library.svg" width="24" height="24" alt=""> Dependencies, references, and credits

| Component | Resolved version | Role | Source / license |
|---|---|---|---|
| ESP-IDF | 6.1.0 | Drivers, FreeRTOS, networking, TLS, storage | [Espressif](https://github.com/espressif/esp-idf); Apache-2.0 with component notices |
| `esp-idf-lib/dht` | 1.2.0 | DHT11 driver | [Registry](https://components.espressif.com/components/esp-idf-lib/dht/versions/1.2.0); BSD-3-Clause |
| `esp-idf-lib/esp_idf_lib_helpers` | 1.4.0 | DHT dependency | [Registry](https://components.espressif.com/components/esp-idf-lib/esp_idf_lib_helpers/versions/1.4.0); retain bundled notices |
| `espressif/network_provisioning` | 1.3.2 | BLE onboarding | [Registry](https://components.espressif.com/components/espressif/network_provisioning/versions/1.3.2); Apache-2.0 |
| `espressif/json_generator` | 2.1.0 | Provisioning dependency | [Registry](https://components.espressif.com/components/espressif/json_generator/versions/2.1.0); retain bundled notices |
| `espressif/cjson` | 1.7.19~2 | API JSON | [Registry](https://components.espressif.com/components/espressif/cjson); MIT |

Manifests declare direct dependencies; the lock file records versions/hashes. The README introduces no firmware dependency. No project-wide source license is currently supplied; third-party licenses do not automatically license the builder's original code.

### Official documentation

- [ESP-IDF programming guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/)
- [ESP32-S3-DevKitC-1 hardware guide](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide.html)
- [PlatformIO ESP-IDF](https://docs.platformio.org/en/latest/frameworks/espidf.html)
- [PlatformIO unit testing](https://docs.platformio.org/en/latest/advanced/unit-testing/index.html)
- [Espressif Android provisioning app](https://github.com/espressif/esp-idf-provisioning-android)
- [Slack incoming webhooks](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks/)
- [Discord webhook API](https://docs.discord.com/developers/resources/webhook)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Google app passwords](https://support.google.com/accounts/answer/185833)

[Asset sources and licenses](docs/assets/readme/ATTRIBUTION.md) cover Inter, Lucide, and service marks. Logos identify integrations and do not imply endorsement. Recipient screenshots are from this project's tests.

---

[Back to contents](#contents) · [Development record](docs/progress.md) · [Test records](docs/results/)

### Test result snapshots

[Static analysis](docs/results/static-analysis-snapshot.png) · [Six monitoring tests on ESP32](docs/results/monitoring-six-tests.png) · [Offline unit and transport tests](docs/results/host-unit-tests-snapshot.png)

Fresh static-analysis and offline test captures are dated 13 December 2026. The six-case ESP32 image preserves the earlier hardware run. See the [results index](docs/results/README.md) for scope and full logs.
