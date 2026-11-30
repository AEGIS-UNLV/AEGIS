
<div align="center">
  <img src="assets/AEGIS%20logo.jpeg" alt="AEGIS Logo" width="220">

  <h1>AEGIS</h1>

  <p><strong>Advanced Encryption &amp; Geofencing Intelligence System</strong></p>

  <h3>Real-Time Location Tracking &amp; Intelligent Zone-Based Security</h3>

  <p><em>Your Security. Your Rules. Our Technology.</em></p>

  <p>University of Nevada, Las Vegas<br>
  Electrical &amp; Computer Engineering | Senior Design | Fall 2026</p>

  <hr>

  <img src="https://img.shields.io/badge/Bluetooth-Low_Energy-0082FC" alt="BLE">
  <img src="https://img.shields.io/badge/Hardware-ESP32-E7352C" alt="ESP32">
  <img src="https://img.shields.io/badge/Hub-Raspberry_Pi-A22846" alt="Raspberry Pi">
  <img src="https://img.shields.io/badge/Backend-Python-3776AB" alt="Python">
  <img src="https://img.shields.io/badge/Status-Working_Prototype-2E8B57" alt="Status">
</div>

<div align="center">
  <h2>Experience AEGIS</h2>
  <a href="https://aegis-unlv.github.io/AEGIS/aegis-simulator.html">
    <img src="https://img.shields.io/badge/▶_Launch-Interactive_Simulator-008F83?style=for-the-badge" alt="Launch Interactive Simulator">
  </a>
  <p>Explore badge tracking, customize zone permissions, and experience security alerts in an interactive simulated environment.</p>
  <p><em>No hardware or installation required.</em></p>
</div>

## About AEGIS

**Authorized access does not mean unrestricted movement.**

AEGIS is a customizable security monitoring system that tracks people and equipment within virtual security zones using Bluetooth Low Energy (BLE) technology.

Unlike conventional access control systems that primarily monitor entry points, AEGIS provides ongoing visibility into the movement of registered personnel and assets within a facility.

Our system is designed for small and midsized businesses with sensitive assets and controlled-access workspaces, including:

- Independent testing laboratories
- Research and development facilities
- Government contractors

> Who is moving, what is moving, and where are they allowed to go?

## AEGIS in Action

<div align="center">

<img src="assets/aegis-simulator.jpg" alt="AEGIS Multi-Badge Dashboard Simulation" width="100%">

<p><em>Multi-badge simulation demonstrating authorized, warning and restricted-zone events simultaneously.</em></p>

</div>

### Watch Our System Demonstration

[![Watch the AEGIS Demonstration](https://img.youtube.com/vi/ucgoZpOnp2o/maxresdefault.jpg)](https://youtu.be/ucgoZpOnp2o)

▶️ **[Watch the Full AEGIS Demonstration on YouTube](https://youtu.be/ucgoZpOnp2o)** | 3:06

See multi-badge tracking, physical prototype testing, real-time security alerts and customizable badge management in action.

## Project Resources

| Resource | Description |
| --- | --- |
| [Download Final Presentation (PDF)](documents/AEGIS-Final-Presentation.pdf?raw=true) | System design, prototype testing and business model |
| [Download Senior Design Poster (PDF)](documents/AEGIS-Senior-Design-Poster.pdf?raw=true) | Comprehensive project overview |
| [System Demonstration](https://youtu.be/ucgoZpOnp2o) | Video demonstration of AEGIS capabilities |

## Key Features

| Feature | Description |
| --- | --- |
| Real-Time Location Tracking | Monitors estimated badge locations across designated security zones |
| Virtual Geofencing | Establishes security boundaries without requiring physical barriers |
| Individual Zone Permissions | Customizes access permissions for personnel, visitors and equipment |
| Intelligent Security Alerts | Identifies warning and restricted-zone events |
| Live Dashboard | Displays badge locations, security status and recent activity |
| Remote Notifications | Delivers security alerts through Discord integration |
| Camera Integration | Captures images in response to critical security events |
| Badge Management | Allows administrators to add badges and modify zone permissions |

## How AEGIS Works

<div align="center">

<img src="assets/aegis-system-architecture.jpg" alt="AEGIS System Architecture" width="100%">

<p><em>AEGIS system architecture showing communication between BLE badges, ESP32 monitoring nodes, the Raspberry Pi hub, and the monitoring dashboard.</em></p>

</div>

1. **BLE Badges** transmit wireless identification signals.
2. **ESP32 Monitoring Nodes** detect signals and measure received signal strength (RSSI).
3. **Raspberry Pi Hub** processes signal measurements, estimates badge locations and evaluates zone permissions.
4. **AEGIS Dashboard** displays estimated locations and security events in real time.

## Zone Permissions & Security Levels

Each badge has its own configurable permissions, allowing different security rules within the same physical space.

| Status | Permission | Example |
| --- | --- | --- |
| 🟢 Green | Authorized | An engineer enters an approved research laboratory |
| 🟡 Yellow | Warning | Testing equipment moves outside its assigned laboratory |
| 🔴 Red | Restricted | A visiting contractor enters a confidential prototype area |

Warning events provide early awareness, while restricted-zone events trigger critical security alerts.

## Prototype Hardware

| Component | Quantity | Function |
| --- | ---: | --- |
| Adafruit Feather nRF52840 | 3 | BLE identification badges |
| ESP32 DevKit V1 | 4 | Distributed BLE monitoring nodes |
| Raspberry Pi 4 | 1 | Central processing hub |
| Camera | 1 | Security event image capture |

Custom 3D-printed enclosures house the prototype hardware.

<div align="center">

<img src="assets/aegis-prototype-hardware.jpg" alt="AEGIS Prototype Hardware and Custom 3D-Printed Enclosures" width="100%">

<p><em>Physical prototype components housed in custom 3D-printed enclosures.</em></p>

</div>

## Prototype Testing & Results

<div align="center">

<img src="assets/aegis-live-dashboard.jpg" alt="AEGIS Live Physical Prototype Dashboard" width="100%">

<p><em>Live physical prototype testing with all four ESP32 monitoring nodes online, an active equipment badge, and recorded warning and critical security events.</em></p>

</div>

The physical prototype was tested using four distributed monitoring nodes and nine virtual security zones.

Testing demonstrated:

- Communication between all four ESP32 nodes and the central hub
- BLE badge detection and zone-level location estimation
- Generation of warning and critical security alerts
- Dashboard updates and Discord notifications

AEGIS uses RSSI-based location estimation and is designed for zone-level monitoring rather than precision positioning.

## Business Model

AEGIS is designed around a proposed installation and subscription-based service model.

**Initial Installation**
- Hardware deployment
- System calibration
- Initial security zone configuration

**Monthly Subscription**
- Customizable security dashboard
- Badge and permission management
- Software updates and maintenance
- Ongoing technical support

The system is designed to accommodate additional badges, monitoring nodes and security zones as customer needs evolve.

## Meet the AEGIS Team

| Team Member | Discipline | LinkedIn |
|---|---|---|
| Madison Serrano | Computer Engineering | [View Profile](https://www.linkedin.com/in/madison-serrano-95b0b81b9/) |
| Tony Lopez | Electrical Engineering | [View Profile](https://www.linkedin.com/in/tony-l-707a19145/) |
| Patricia Marinelli | Electrical Engineering | [View Profile](https://www.linkedin.com/in/patricia-marinelli-b035a2315/) |

### Acknowledgments

**Faculty Advisor:** Dr. Grzegorz Chmaj

**Senior Design Instructors:** Hassan Adam and Dr. Ming Zhu

Department of Computer and Electrical Engineering  
University of Nevada, Las Vegas

<hr>

<div align="center">
  <img src="assets/aegis-emblem.png" alt="AEGIS Emblem" width="200">
  <p><strong>Your Security. Your Rules. Our Technology.</strong></p>
  <a href="https://www.linkedin.com/company/aegis-unlv/">
    <img src="https://img.shields.io/badge/Follow_AEGIS-LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="Follow AEGIS on LinkedIn">
  </a>
</div>
