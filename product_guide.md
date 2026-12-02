
---
> **Application:** `ModbusMQTTGatewayG3` v0.1.19  
> **Firmware:** `ModbusMQTTGatewayG3` v1.0.1  
> **Platform:** Tibbo TPP2W(G3)

<br>

---

## Bookmarks

- [1. Overview](#1-overview)
- [2. Hardware](#2-hardware)
- [3. Network configuration and services](#3-network-configuration-and-services)
- [4. Modbus MQTT Gateway Console](#4-device-console)
  - [4.1 Home](#41-home)
  - [4.2 Settings](#42-settings)
    - [4.2.1 General](#421-general)
    - [4.2.2 Network](#422-network)
    - [4.2.3 Modbus](#423-modbus)
    - [4.2.4 MQTT](#424-mqtt)
    - [4.2.5 Wi-Fi](#425-wi-fi)
    - [4.2.6 Cellular](#426-cellular)
  - [4.3 Database](#43-database)
    - [4.3.1 DEVICES](#431-devices)
    - [4.3.2 REGISTER_VALUE](#432-register_value)
    - [4.3.3 Column Reference](#column-reference)
  - [4.4 Log](#44-log)
    - [4.4.1 LOG](#441-log)
      - [4.4.1.1 Reboot-code](#4411-reboot-code)
    - [4.4.2 MODBUS_VALUES_LOG](#442-modbus_values_log)
    - [4.4.3 MQTT_OUTBOX](#443-mqtt_outbox)
  - [4.5 System](#45-system)
    - [4.5.1 Commands](#451-commands)
    - [4.5.2 Time](#452-time)
    - [4.5.3 Logging](#453-logging)
- [5. Deployment Example](#5-deployment-example)
  - [5.1 Connect the Modbus RTU devices](#51-connect-the-modbus-rtu-devices)
  - [5.2 Connect the network and power](#52-connect-the-network-and-power)
  - [5.3 EMQX MQTT Broker](#53-emqx-mqtt-broker)
    - [5.3.1 Sign up](#531-sign-up)
    - [5.3.2 Continue after the 404 page](#532-continue-after-the-404-page)
    - [5.3.3 Start a free account](#533-start-a-free-account)
    - [5.3.4 Create a project](#534-create-a-project)
    - [5.3.5 Create an EMQX Broker](#535-create-an-emqx-broker)
    - [5.3.6 Choose Plan](#536-choose-plan)
    - [5.3.7 Open running deployment](#537-open-running-deployment)
    - [5.3.8 Skip the setup wizard](#538-skip-the-setup-wizard)
    - [5.3.9 Deployment Details](#539-deployment-details)
    - [5.3.10 Configure authentication](#5310-configure-authentication)
    - [5.3.11 Configure authorization](#5311-configure-authorization)
  - [5.4 Modbus MQTT Gateway Console Config](#54-modbus-mqtt-gateway-console-config)
    - [5.4.1 Settings](#541-settings)
      - [5.4.1.1 General](#5411-general)
      - [5.4.1.2 Network](#5412-network)
      - [5.4.1.3 Modbus](#5413-modbus)
      - [5.4.1.4 MQTT](#5414-mqtt)
    - [5.4.2 Database](#542-database)
      - [5.4.2.1 `DEVICES`](#5421-devices)
      - [5.4.2.2 System > Reboot Device](#5422-system-reboot-device)
      - [5.4.2.3 `REGISTER_VALUE`](#5423-register-value)
  - [5.5 EMQX MQTT Client](#55-emqx-mqtt-client)
    - [5.5.1 Confirm Instance Is Running](#551-confirm-instance-is-running)
    - [5.5.2 Provide connection details](#552-provide-connection-details)
    - [5.5.3 Connect MQTT Client](#553-connect-mqtt-client)
    - [5.5.4 Subscribe MQTT Client](#554-subscribe-mqtt-client)
- [6. Commissioning checklist](#6-commissioning-checklist)
- [7. Troubleshooting](#7-troubleshooting)

<br><br>

---

<a id="1-overview"></a>
## 1. Overview [↑](#bookmarks "Back to Bookmarks")

The Modbus MQTT Gateway connects Modbus equipment, such as meters, sensors,
and controllers, to an MQTT broker. It periodically polls configured Modbus
points and publishes their values so MQTT clients can monitor or record them.

The user configures the Modbus points, polling and publishing intervals, and
MQTT connection. Published values use a topic formed from the configured base
topic and the register name. The application definition includes Ethernet,
Wi-Fi, and cellular variants; the supplied generated firmware is the Ethernet
build.

![Modbus MQTT Gateway overview: Modbus RTU field devices connect to the Modbus Gateway, which publishes to an MQTT broker for client applications](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/modbus_mqtt_gateway_overview.png)

<br><br>

---

<a id="2-hardware"></a>
## 2. Hardware [↑](#bookmarks "Back to Bookmarks")

| Item | Detail |
| --- | --- |
| Controller | Tibbo TPP2W(G3) Tibbo Project PCB |
| Enclosure | TPB2, DIN-rail mounting kit, vibration-proof kit |
| Network | On-board 10/100 Base-T Ethernet with RJ45 |
| Wi-Fi (Optional) | Requires the Wi-Fi module |
| Cellular (Optional) | Requires the cellular modem module and antenna |
| Field interface | Tibbit #45 RS-485 interface for Modbus RTU, installed in socket 9 |
| Field connector | Tibbit #21 (4-terminal block), installed in socket 2 |
| Power | Tibbit #10 power supply module in socket 11 |
| Auxiliary module | Tibbit #18 in socket 12 |
| Power adapter | APR-P0008 adapter |
| Storage | 1 MB AT45DB081E dataflash, LittleFS file system |
| Status LEDs | On-board red/green LEDs used for the setup-error indication |
| MD button | On-board setup (MD) button. Hold for 5 s and release to reset all settings to their defaults |
| RST button | On-board restart (RST) button |

<br><br>

---

<a id="3-network-configuration-and-services"></a>
## 3. Network configuration and services [↑](#bookmarks "Back to Bookmarks")

| Item | Setting |
| --- | --- |
| Ethernet | static IP/netmask/default gateway, or DHCP  |
| Wi-Fi (optional) | Station mode; DHCP or static IP/netmask/default gateway; configure the SSID, security type, and password |
| Cellular (optional) | Configure the carrier's Access Point Name (APN) and SIM Card Pin in the Cellular settings |
| Time sync | SNTP against 216.239.35.0 (time.google.com), applied with the configured time zone |
| `Modbus MQTT Gateway Console` | HTTP, port 80, 3 concurrent connections |

<br>

> **Ethernet:**
> - Out of the box, Ethernet DHCP is **disabled** and the device uses the
>   **default** static IP address `192.168.1.40`. This placeholder makes the
>   device reachable on first power-up; change it to match your network.
> - When Ethernet DHCP is enabled, use the address assigned by your DHCP server
>   instead.

> **Wi-Fi:**
> - Wi-Fi is enabled in **Station** mode with DHCP enabled, but is not
>   configured to join a network until you enter its SSID and password.

> **Cellular:**
> - For optional cellular, enter the carrier's APN and the SIM Card Pin in the
>   Cellular settings.
> - Cellular connectivity requires an installed modem, an active SIM, and
>   compatible coverage.


> **NOTE:** A **network connection** is required for communication between the device
> and its configured SNTP servers and MQTT broker.


<br><br>

---

<a id="4-device-console"></a>
## 4. Modbus MQTT Gateway Console [↑](#bookmarks "Back to Bookmarks")

The **Modbus MQTT Gateway Console** is the Modbus Gateway's browser-based
interface for viewing data and configuring the device. To open it, enter
`http://<device-ip>` in your web browser.

<br>

<a id="41-home"></a>
### 4.1 Home [↑](#bookmarks "Back to Bookmarks")

The **Home** page gives you an overview of the Modbus Gateway.

> **NOTE:**
> - Click **Refresh** to update the information.
> - Click **Change** to adjust the device time settings if needed.

<br>

![Modbus MQTT Gateway Console Home page](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_home.png)

<br>

<a id="42-settings"></a>
### 4.2 Settings [↑](#bookmarks "Back to Bookmarks")

The **Settings** page groups configuration options into tabs for the network,
Modbus polling, and MQTT connection.

> **Reminder:**
> - Restart the device after changing a setting.
> - The new value takes effect after restart.

<a id="421-general"></a>
#### 4.2.1 General [↑](#bookmarks "Back to Bookmarks")

Start with the **General** tab to configure the `Web Admin Password` and
`Device Time Zone`.

> **NOTE:** When you log in, use `Web Admin Username = admin`.

<br>

![Modbus MQTT Gateway Console Settings, General tab](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_settings_general.png)


<a id="422-network"></a>
#### 4.2.2 Network [↑](#bookmarks "Back to Bookmarks")

For Ethernet, the **Network** tab gives you two options: use DHCP, or enter a
static IP address, netmask, and default gateway.

> **NOTE:**
> - DHCP may assign a different IP address and interrupt your connection to the console.
> - If you want the device to remain reachable at a known address, use a **static** IP address.

<br>

![Modbus MQTT Gateway Console Settings, Network tab](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_settings_network.png)

<a id="423-modbus"></a>
#### 4.2.3 Modbus [↑](#bookmarks "Back to Bookmarks")

In the **Modbus** tab, you can configure Tibbit 05’s baud rate, parity, data
bits, and poll interval.

> **NOTE:** Make sure the baud rate matches your Modbus device; otherwise,
> the Modbus Gateway cannot poll its data.

<br>

![Modbus MQTT Gateway Console Settings, Modbus tab](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_settings_modbus.png)

<a id="424-mqtt"></a>
#### 4.2.4 MQTT [↑](#bookmarks "Back to Bookmarks")

Configure the Modbus Gateway’s connection to the MQTT broker in the **MQTT** tab.

> **NOTE:**
> - `MQTT TLS Certificate File Path` is for the certificate provided by the MQTT broker.
> - `MQTT Client Certificate File Path` is for the Modbus Gateway's client
>   certificate.

<br>

![Modbus MQTT Gateway Console Settings, MQTT tab](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_settings_mqtt.png)

<a id="425-wi-fi"></a>
#### 4.2.5 Wi-Fi [↑](#bookmarks "Back to Bookmarks")

Wi-Fi is optional on the Modbus Gateway. To connect to a wireless
network, enter its SSID, security type, and password.

> **NOTE:**
> DHCP can be used, or a static IP address, netmask, and default gateway can be configured.

<br>

![Modbus MQTT Gateway Console Settings, Wi-Fi tab](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_settings_wifi.png)

<a id="426-cellular"></a>
#### 4.2.6 Cellular [↑](#bookmarks "Back to Bookmarks")

Cellular is also optional on the Modbus Gateway. To enable PPP access,
enter your carrier’s `Access Point Name` and the `SIM Card Pin` for your SIM.

> **NOTE:** If your SIM card does not require a PIN, leave `SIM Card Pin` at
> its default value: `?`.

<br>

![Modbus MQTT Gateway Console Settings, Cellular tab](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_settings_cellular.png)

<br>

<a id="43-database"></a>
### 4.3 Database [↑](#bookmarks "Back to Bookmarks")

For each Modbus value you want the Modbus Gateway to monitor and publish, add
an entry to the `DEVICES` tab.

<a id="431-devices"></a>
#### 4.3.1 DEVICES [↑](#bookmarks "Back to Bookmarks")

The `DEVICES` tab contains the Modbus device and register mappings the Modbus
Gateway uses to poll values.

![Modbus MQTT Gateway Console Database, DEVICES tab](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_database_devices.png)

<a id="432-register_value"></a>
#### 4.3.2 REGISTER_VALUE [↑](#bookmarks "Back to Bookmarks")

The `REGISTER_VALUE` tab shows the latest value read for each configured
register.

![Modbus MQTT Gateway Console Database, REGISTER_VALUE tab](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_database_register_value.png)

<a id="column-reference"></a>
#### 4.3.3 Column Reference [↑](#bookmarks "Back to Bookmarks")

| Column | Used by table | Meaning |
| --- | --- | --- |
| `Device ID` | `DEVICES` | Modbus address of the field device. |
| `Address` | `DEVICES` | Modbus register address to read. |
| `Function Code` | `DEVICES` | Modbus function used to access the register. |
| `Multiplier` | `DEVICES` | Scale factor applied to the value read from the register. |
| `Name (String)` | `DEVICES`, `REGISTER_VALUE` | Name used to identify the mapped Modbus value. |
| `VALUE` | `REGISTER_VALUE` | Latest value read from the mapped register. |

<br>

> **NOTE:** Enter each `Address` as shown in the connected Modbus
> device's register map. An incorrect address may prevent a valid polling
> result.

<br>

<a id="44-log"></a>
### 4.4 Log [↑](#bookmarks "Back to Bookmarks")

Use the **Log** page to review device reboot records, Modbus polling history,
and MQTT outbox information.

<a id="441-log"></a>
#### 4.4.1 LOG [↑](#bookmarks "Back to Bookmarks")

Check the `LOG` tab for the timestamp and `Reboot-code` associated with each
device boot or reboot.

![Modbus MQTT Gateway Console Log, LOG tab](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_log_log.png)


<a id="4411-reboot-code"></a>
##### 4.4.1.1 Reboot-code [↑](#bookmarks "Back to Bookmarks")

Find each code's reason and description in the table below.

| Reboot-code | Reason | Description |
| --- | --- | --- |
| `0` | `BOOT_REBOOT_NONE` | No reboot reason is recorded. |
| `1` | `BOOT_REBOOT_HARDWARE` | Hardware or external reset. This is informational. |
| `2` | `BOOT_REBOOT_FATAL` | The device restarted after `k_sys_fatal_error_handler` was invoked. |
| `3` | `BOOT_REBOOT_FORMAT` | The device restarted during file-system reformat recovery. |
| `4` | `BOOT_REBOOT_WATCHDOG` | The watchdog timer expired. |
| `5` | `BOOT_REBOOT_WATCHDOG_WQ_HIGH` | The watchdog timer expired while the high-priority work queue was active. |
| `6` | `BOOT_REBOOT_WATCHDOG_WQ_MID` | The watchdog timer expired while the medium-priority work queue was active. |
| `7` | `BOOT_REBOOT_WATCHDOG_WQ_LOW` | The watchdog timer expired while the low-priority work queue was active. |
| `8` | `BOOT_REBOOT_COMMAND` | A reboot was requested by a UDP command, the Modbus MQTT Gateway Console, or the cloud. |
| `9` | `BOOT_REBOOT_FW_UPDATE` | The device restarted while updating firmware from the Modbus MQTT Gateway Console or cloud. |


<a id="442-modbus_values_log"></a>
#### 4.4.2 MODBUS_VALUES_LOG [↑](#bookmarks "Back to Bookmarks")

Use this table to review the Modbus values the Modbus Gateway has successfully
polled, along with each value’s register name and timestamp.

![Modbus MQTT Gateway Console Log, MODBUS_VALUES_LOG tab](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_log_modbus_value_log.png)

<a id="443-mqtt_outbox"></a>
#### 4.4.3 MQTT_OUTBOX [↑](#bookmarks "Back to Bookmarks")

The `MQTT_OUTBOX` tab is designed to track outgoing messages that use **broker delivery confirmation** (QoS **1** or **2**). 
It shows when each message was recorded, where it was sent, and details used to track delivery.

> **NOTE:**
> - This tab does not show whether the Modbus Gateway is connected to the
>   broker or whether a message was received.
> - The current firmware sends Modbus values at QoS 0, so they do not appear in this table.

<br>

![Modbus MQTT Gateway Console Log, MQTT_OUTBOX tab](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_log_mqtt_outbox.png)

<br>

<a id="45-system"></a>
### 4.5 System [↑](#bookmarks "Back to Bookmarks")

<a id="451-commands"></a>
#### 4.5.1 Commands [↑](#bookmarks "Back to Bookmarks")

Let's take a look at the **Commands** tab first. It provides controls to
restart the device or initialize its stored settings:
- **Reboot Device:** Restarts the Modbus Gateway and applies the stored settings.
- **Initialize Settings:** Restores the application settings to their default
  values. **A reboot is required.**

<br>

> **MD-button:**
>
> You can also restore the default settings using the on-board **MD button**:
>
> - Press and hold the button for at least **5 seconds**, then release it.
> - Releasing the button *before* 5 seconds have elapsed has **no effect**.

> **NOTE:** Restart the device after initializing settings or using the MD
> button so that the restored settings take effect.

<br>

![Modbus MQTT Gateway Console System, Commands tab](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_system_commands.png)

<a id="452-time"></a>
#### 4.5.2 Time [↑](#bookmarks "Back to Bookmarks")

The **Time** tab shows the device time, time zone, daylight-saving status,
and last SNTP synchronization time.

The following controls are available:

- **Change:** Sets the device time manually.
- **Set to This Computer's Time:** Sets the device time from the computer
  running the Device Console.
- **Sync with SNTP Server:** Synchronizes the device time with the configured
  SNTP server.

> **NOTE:** If Sync with SNTP Server does not succeed, check the device’s network connection and make sure it has internet access.

<br>

![Modbus MQTT Gateway Console System, Time tab](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_system_time.png)

<a id="453-logging"></a>
#### 4.5.3 Logging [↑](#bookmarks "Back to Bookmarks")

In the **Logging** tab, choose one of five log levels to control how much
information each module records while the device is running:

- **Off:** No log messages are recorded.
- **Error:** Only error messages are recorded.
- **Warning:** Warning and error messages are recorded.
- **Info:** Informational, warning, and error messages are recorded.
- **Debug:** All messages, including detailed debugging information, are recorded.

> **NOTE:**
> - Use **Filter modules** to find a module.
> - To set a level for **ALL** modules, choose one from the drop-down next to **All modules**, then select **Apply**.
> - To set a level for **ONE** module, use the drop-down in that module's row.
> - Log levels**reset** when the device reboots.

<br>

![Modbus MQTT Gateway Console System, Logging tab](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_system_logging.png)


<br><br>

---

<a id="5-deployment-example"></a>
## 5. Deployment Example [↑](#bookmarks "Back to Bookmarks")

In this deployment example, we are going to configure the Modbus Gateway, map
Modbus registers, connect to an EMQX broker, and check the published values.

<br>

<a id="51-connect-the-modbus-rtu-devices"></a>
### 5.1 Connect the Modbus RTU devices [↑](#bookmarks "Back to Bookmarks")

We’ll start by connecting the Tibbo Modbus BP#02, an ambient temperature and relative humidity sensor.
It’s used as an example; you can connect another compatible Modbus device instead.

> **IMPORTANT:** Before replacing a Modbus sensor or changing its wiring,
> disconnect power from the device. Reconnect power only after the new sensor
> and all wiring have been connected correctly.

Connect the BP#02 to the TPP2W(G2) as shown below. Connect each wire to the
terminal with the matching label: `VCC` to `VCC`, `GND` to `GND`, `Tx` to
`Tx`, and `Rx` to `Rx`. When using a different Modbus device, follow its
documentation for the required power and communication connections.

> **TIP:** More Tibbo RS-485 Modbus sensor models are available [here](https://tibbo.com/store/rs485-modbus-sensors.html).

<br>

![Modbus wiring for the Tibbo Project Platform 2 WG2](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/tpp2wg2_modbus_rev2.png)

<br>

<a id="52-connect-the-network-and-power"></a>
### 5.2 Connect the network and power [↑](#bookmarks "Back to Bookmarks")

Plug an Ethernet cable into the device’s RJ45 port and connect it to your local network.
Then attach the supplied power adapter.
The device starts automatically; allow up to 20 seconds for it to boot and become ready.

![Ethernet and power connections for the Tibbo Project Platform 2 WG2](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/tpp2wg2_ethernet_power_rev2.png)

<br>

<a id="53-emqx-mqtt-broker"></a>
### 5.3 EMQX MQTT Broker [↑](#bookmarks "Back to Bookmarks")

This section shows how to create and configure an EMQX Cloud Serverless
deployment for the Modbus Gateway. The next section sets up EMQX's built-in
MQTT Client. Configure the Modbus Gateway in Section 5.5 before connecting the
client.

<a id="531-sign-up"></a>
#### 5.3.1 Sign up [↑](#bookmarks "Back to Bookmarks")

Create an EMQX Cloud account at [EMQX Sign-Up](https://accounts.emqx.com/signup?continue=https://www.emqx.com/cn/cloud).

![EMQX sign-up page](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_sign_up_example.png)

<a id="532-continue-after-the-404-page"></a>
#### 5.3.2 Continue after the 404 page [↑](#bookmarks "Back to Bookmarks")

After signing up, you may be redirected to a page displaying a `404` error.
This is expected. Click the **EMQX Cloud** icon to continue.

> **NOTE:** The temporary `404` page does not indicate that account creation failed.

<br>

![EMQX 404 error page](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_404_error_example.png)

<a id="533-start-a-free-account"></a>
#### 5.3.3 Start a free account [↑](#bookmarks "Back to Bookmarks")

Click **Start Free**.

![EMQX Start Free button](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_start_free_example.png)

<a id="534-create-a-project"></a>
#### 5.3.4 Create a project [↑](#bookmarks "Back to Bookmarks")

Create a new project with these values:

- **Project Name:** Tibbo_MQTT_Modbus_Gateway_Project
- **Note:** This project is created for testing purposes

![Create a new EMQX project](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_create_new_project_example.png)

<a id="535-create-an-emqx-broker"></a>
#### 5.3.5 Create an EMQX Broker [↑](#bookmarks "Back to Bookmarks")

In Project Overview, click `+ New` to create a new EMQX Broker.

![Create a new EMQX Broker](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_create_new_emqx_broker_example.png)

<a id="536-choose-plan"></a>
#### 5.3.6 Choose Plan [↑](#bookmarks "Back to Bookmarks")

On the next page, configure the deployment:

- **Deployment type:** Select **Serverless**.
- **Region:** Choose your region, for example, **Asia-Pacific**.
- **Deployment Name:** Enter `Tibbo_MQTT_Modbus_Gateway_Deployment`.
- Leave all other settings at their default values.

> **NOTE:** Serverless includes a free monthly quota and does not require a
> credit card as long as the monthly spend limit remains `0`. If the free quota
> is exceeded, the broker is stopped until the next quota period.

<br>

![Select the Serverless deployment type](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_serverless_plan_example.png)

<a id="537-open-running-deployment"></a>
#### 5.3.7 Open running deployment [↑](#bookmarks "Back to Bookmarks")

Confirm that the Serverless deployment status is **Running**. Click the `Deployment card` to open it (as marked in the screenshot).

> **NOTE:** Do not click **New Deployment** when a suitable Serverless broker is
> already running. That button creates a separate broker.

<br>

![Open the running EMQX deployment](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_open_running_deployment_example.png)

<a id="538-skip-the-setup-wizard"></a>
#### 5.3.8 Skip the setup wizard [↑](#bookmarks "Back to Bookmarks")

If the EMQX Broker Quick Start wizard appears, click **Skip Setup**.

![Skip the EMQX Broker Quick Start wizard](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_skip_setup_example.png)

<a id="539-deployment-details"></a>
#### 5.3.9 Deployment Details [↑](#bookmarks "Back to Bookmarks")

Open **Deployment Overview** and write down the MQTT connection details:

- **Address:** `bcfe6744.ala.asia-southeast1.emqxsl.com`
- **Port:** `8883`

Download the **CA Certificate** (`emqxsl-ca.crt`) to a local folder, for
example:

```text
C:\Users\<username>\Downloads\EMQX
```

> **REMINDER:** A running deployment can be stopped by clicking the **STOP** button.

<br>

![EMQX deployment overview](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_deployment_overview_example.png)

<a id="5310-configure-authentication"></a>
#### 5.3.10 Configure authentication [↑](#bookmarks "Back to Bookmarks")

To allow the Modbus Gateway to connect to EMQX, we’ll configure authentication
and authorization.

First, open `Authentication` → `Default Authentication`, then click `Add`.

![EMQX authentication page](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_authentication_example.png)

Enter a username, for example `tibbo_user`, and a strong, unique password.

![EMQX username and password fields](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_authentication_username_password_example.png)

<a id="5311-configure-authorization"></a>
#### 5.3.11 Configure authorization [↑](#bookmarks "Back to Bookmarks")

Next, open `Authorization` → `Default Authorization` → `Client ID`, then click
**Add**.

![EMQX authorization page](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_authorization_example.png)

Enter a desired **Client ID**, for example:

```text
Tibbo_MQTT_Modbus_Gateway_ClientID
```

![EMQX Client ID field](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_authorization_client_id_example.png)

Under **Permissions**, click **Add** and enter:

- **Topic:** `tibbo/modbus/sensors/#`
- **Action:** `Publish`
- **Permission:** `Allow`

![EMQX authorization permissions](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_authorization_permissions_topic_example.png)

<br>

> **NOTE:**
> - Choose a unique Client ID for each Modbus Gateway connected to this EMQX
>   deployment.
> - The `#` wildcard matches all subtopics under this prefix. Use it in the
>   authorization rule, but leave it out of the topic prefix configured on the
>   Modbus Gateway.
> - This deployment uses Blacklist mode by default. The rule is valid, but
>   clients without an Authorization rule are still allowed. Switch to
>   Whitelist mode only after separate Publish and Subscribe rules have been
>   created for every client.


<br><br>

<a id="54-modbus-mqtt-gateway-console-config"></a>
### 5.4 Modbus MQTT Gateway Console Config [↑](#bookmarks "Back to Bookmarks")

Configure the Modbus Gateway for this deployment. This includes its network
connection, Modbus communication settings, and register mappings for the data
to publish to EMQX.

<a id="541-settings"></a>
#### 5.4.1 Settings [↑](#bookmarks "Back to Bookmarks")

<a id="5411-general"></a>
##### 5.4.1.1 General [↑](#bookmarks "Back to Bookmarks")

Set `Device Time Zone` as described in [Section 4.2.1](#421-general)
to match your location so log timestamps show your local time.

<a id="5412-network"></a>
##### 5.4.1.2 Network [↑](#bookmarks "Back to Bookmarks")

Configure the Modbus Gateway's network to use DHCP or a static IP address.
Internet access is required to connect to the **EMQX MQTT Broker**.

For this example, we’ll use a static IP address.

> **NOTE:** A static IP address is recommended over DHCP because it keeps the Modbus Gateway's IP address consistent.

<br>

![Modbus MQTT Gateway Console Settings, Network tab showing example Ethernet network settings](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_settings_network_example.png)

<a id="5413-modbus"></a>
##### 5.4.1.3 Modbus [↑](#bookmarks "Back to Bookmarks")

Review the current Modbus configuration as described in
[Section 4.2.3](#423-modbus) and make changes if needed.

> **NOTE:** Make sure the `Baud rate` matches the connected Modbus sensor. If
> it does not, the Modbus Gateway cannot poll data from the sensor.

<a id="5414-mqtt"></a>
##### 5.4.1.4 MQTT [↑](#bookmarks "Back to Bookmarks")

Configure the MQTT settings to connect the Modbus Gateway to the EMQX MQTT Broker.

Use the broker details from [Section 5.3.9](#539-deployment-details),
the credentials from [Section 5.3.10](#5310-configure-authentication), and the
authorization topic from [Section 5.3.11](#5311-configure-authorization).

> **NOTE:**
> - Set `MQTT TLS` to **Enabled** and set `MQTT TLS Certificate File Path` to
>   the path of the CA certificate uploaded to the Modbus Gateway.
> - Do not append the `#` wildcard to `MQTT Publish Topic Prefix`. Use `#` only
>   in the EMQX authorization rule in [Section 5.3.11](#5311-configure-authorization).

<br>

![Modbus MQTT Gateway Console Settings, MQTT tab showing example broker settings](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_settings_mqtt_example.png)

<a id="542-database"></a>
#### 5.4.2 Database [↑](#bookmarks "Back to Bookmarks")

<a id="5421-devices"></a>
##### 5.4.2.1 `DEVICES` [↑](#bookmarks "Back to Bookmarks")

Add an entry to the `DEVICES` tab for each Modbus register address whose value
you want the Modbus Gateway to publish to the EMQX MQTT Broker.

> **NOTE:**
> - Except for `Name`, enter `Device ID`, `Address`, `Function Code`, and
>   `Multiplier` as specified in the field device's Modbus register map or
>   datasheet.
> - The `DEVICES` table supports up to **30** mappings.

<br>

![Modbus MQTT Gateway Console Database page, DEVICES tab showing example mappings](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_database_devices_example.png)

<a id="5422-system-reboot-device"></a>
##### 5.4.2.2 System > Reboot Device [↑](#bookmarks "Back to Bookmarks")

To apply the new configuration, open the `System` page and click the
`Reboot Device` button. Allow up to 20 seconds for the device to fully boot
and become ready for use.

![Modbus MQTT Gateway Console System page, Commands tab showing Reboot Device](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_system_reboot_device.png)

<a id="5423-register-value"></a>
##### 5.4.2.3 `REGISTER_VALUE` [↑](#bookmarks "Back to Bookmarks")

Go back to the `Database` page and open the `REGISTER_VALUE` tab. Check that it
contains the expected values polled by the Modbus Gateway.

> **NOTE:**
> - If no data appears, wait 5 seconds, then click `Refresh` a few times.
> - If data is still missing after refreshing, repeat this step a couple of times.

<br>

![Modbus MQTT Gateway Console Database page, REGISTER_VALUE tab showing polled values](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/mqtt_modbus_gateway_database_register_value_example.png)

<a id="55-emqx-mqtt-client"></a>
### 5.5 EMQX MQTT Client [↑](#bookmarks "Back to Bookmarks")

Use EMQX's built-in MQTT Client to view the Modbus data published by the
Modbus Gateway.


<a id="551-confirm-instance-is-running"></a>
#### 5.5.1 Confirm Instance Is Running [↑](#bookmarks "Back to Bookmarks")

Return to the [EMQX deployment console](https://cloud-intl.emqx.com/console/deployments/bcfe6744/overview).

In `Deployment Overview`, confirm that the deployment `Instance Status` is **Running**.

> **NOTE:** If `Status` is **Stopped**, click `Start` next to `Settings` to start the deployment.

<br>

![EMQX deployment overview showing the deployment instance as Running](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_deployment_overview_running_example.png)

<a id="552-provide-connection-details"></a>
#### 5.5.2 Provide connection details [↑](#bookmarks "Back to Bookmarks")

Navigate to `Diagnostics` → `MQTT Client` and select **Connect with Added
Authentication**. Enter these details:

- **Username** and **Password:** Use the credentials created in [Section
  5.3.10](#5310-configure-authentication).
- **Topic:** Enter `tibbo/modbus/sensors/#`, matching the topic in the
  authorization rule from [Section 5.3.11](#5311-configure-authorization).
- **QoS:** Select **QoS 0**. The Modbus Gateway publishes messages at QoS 0.

> **NOTE:**
> - The Modbus Gateway supports QoS 0 only (QoS 1 and QoS 2 are NOT supported yet).
> - The `#` wildcard subscribes to all subtopics under
>   `tibbo/modbus/sensors/`.

<br>

![EMQX Diagnostics page, MQTT Client with authentication, topic, and QoS fields](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_MQTT_client.png)

<a id="553-connect-mqtt-client"></a>
#### 5.5.3 Connect MQTT Client [↑](#bookmarks "Back to Bookmarks")

Click **Connect**.

![EMQX MQTT Client connection settings with gray annotations](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_MQTT_client_connect.png)

<a id="554-subscribe-mqtt-client"></a>
#### 5.5.4 Subscribe MQTT Client [↑](#bookmarks "Back to Bookmarks")

After the client connects, click **Subscribe** to receive Modbus data published
by the Modbus Gateway.

> **NOTE:** Messages may take up to the sum of the configured `Modbus Poll Interval` (see [Section 5.4.1.3](#5413-modbus)) and `MQTT Publish Interval` (see [Section 5.4.1.4](#5414-mqtt)) to appear in the MQTT client.  
> For **example**, if both intervals are set to `5 seconds`, the first messages may take up to `10 seconds` to arrive.

<br>

![EMQX MQTT Client showing the Subscribe button](https://raw.githubusercontent.com/imcase/Im_mqtt_modbus_gateway/refs/heads/main/assets/EMQX_MQTT_client_subscribe.png)

<br> <br>

<a id="6-commissioning-checklist"></a>
## 6. Commissioning checklist [↑](#bookmarks "Back to Bookmarks")

1. Connect the Tibbo Modbus Sensor BP#02 to the Modbus Gateway and check the
   RS-485 wiring as described in [Section 5.1](#51-connect-the-modbus-rtu-devices).
2. Connect Ethernet and power, then allow up to 20 seconds for the Modbus
   Gateway to boot as described in [Section 5.2](#52-connect-the-network-and-power).
3. Create or confirm the EMQX Serverless deployment, record its address, port,
   and CA certificate, and configure authentication and authorization in
   [Section 5.3](#53-emqx-mqtt-broker).
4. Open the Modbus MQTT Gateway Console at the Modbus Gateway's current IP
   address.
5. In **Settings**, set the `Device Time Zone` if needed and configure the
   network to use DHCP or a static IP address. Confirm that the Modbus Gateway
   has internet access.
6. Check that the Modbus communication settings, including the baud rate,
   match the connected sensor.
7. In **Settings > MQTT**, verify the EMQX broker details, enable TLS, use port
   `8883`, set the CA certificate path, and leave `#` out of
   `MQTT Publish Topic Prefix`.
8. In **Database > DEVICES**, add a mapping for each Modbus register value to
   publish. Confirm the entries match the sensor's register map.
9. Open **System > Reboot Device** and restart the Modbus Gateway to apply the
   configuration. Allow up to 20 seconds for it to boot.
10. Open **Database > REGISTER_VALUE** and confirm that the expected values
    have been polled. If no data appears, wait 5 seconds and click `Refresh` a
    few times.
11. In the EMQX deployment overview, confirm that `Instance Status` is
    **Running**.
12. Configure the EMQX MQTT Client to subscribe to `tibbo/modbus/sensors/#`
    at **QoS 0** as described in [Section 5.5](#55-emqx-mqtt-client). Confirm
    that it receives data from the Modbus Gateway.

<br><br>

---

<a id="7-troubleshooting"></a>
## 7. Troubleshooting [↑](#bookmarks "Back to Bookmarks")

| Symptom | Checks |
| --- | --- |
| Cannot open the Modbus MQTT Gateway Console | &nbsp;&nbsp;• Confirm the Modbus Gateway IP address on the LCD or DHCP server, verify network reachability, and use HTTP port `80`. See [Section 4.2.2](#422-network). |
| No Ethernet address is assigned | &nbsp;&nbsp;• Check the Ethernet cable, switch port, and DHCP server. If DHCP is disabled, verify the static IP address, netmask, and gateway. See [Section 4.2.2](#422-network). |
| No values appear in `REGISTER_VALUE` | &nbsp;&nbsp;• Check sensor power and RS-485 wiring. See [Section 4.2.3](#423-modbus).<br>&nbsp;&nbsp;• Make sure the baud rate and other Modbus settings match the sensor. See [Section 4.2.3](#423-modbus).<br>&nbsp;&nbsp;• Check that the register mapping matches the sensor. See [Section 4.3.1](#431-devices).<br>&nbsp;&nbsp;• Restart the Modbus Gateway, wait for a poll, then refresh `REGISTER_VALUE`. See [Section 5.4.2.3](#5423-register-value). |
| `REGISTER_VALUE` shows an unexpected value | &nbsp;&nbsp;• Check `Address`, `Function Code`, and `Multiplier` against the sensor's register map. See [Section 5.4.2.1](#5421-devices). |
| Modbus values are not published to EMQX | &nbsp;&nbsp;• Confirm the Modbus Gateway has internet access. See [Section 4.2.2](#422-network).<br>&nbsp;&nbsp;• Confirm the EMQX deployment is **Running** and check its broker address and port. See [Section 5.3.9](#539-deployment-details).<br>&nbsp;&nbsp;• Check the TLS setting and CA certificate path. See [Section 5.4.1.4](#5414-mqtt).<br>&nbsp;&nbsp;• Make sure `MQTT Publish Topic Prefix` matches the authorization rule and does not include `#`. See [Section 5.3.11](#5311-configure-authorization). |
| EMQX rejects the Modbus Gateway's connection | &nbsp;&nbsp;• Check the username and password against **Default Authentication**. See [Section 5.3.10](#5310-configure-authentication).<br>&nbsp;&nbsp;• Make sure the Client ID has a matching authorization rule. See [Section 5.3.11](#5311-configure-authorization). |
| EMQX MQTT Client cannot connect | &nbsp;&nbsp;• Confirm the deployment is **Running**. See [Section 5.5.1](#551-confirm-instance-is-running).<br>&nbsp;&nbsp;• Select **Connect with Added Authentication** and enter the configured credentials. See [Section 5.5.3](#553-connect-mqtt-client). |
| EMQX MQTT Client connects but shows no values | &nbsp;&nbsp;• Subscribe to `tibbo/modbus/sensors/#` at **QoS 0**. See [Section 5.5.4](#554-subscribe-mqtt-client).<br>&nbsp;&nbsp;• Check that the publish topic prefix matches the subscription. See [Section 5.4.1.4](#5414-mqtt).<br>&nbsp;&nbsp;• Confirm `REGISTER_VALUE` contains data. See [Section 5.4.2.3](#5423-register-value). |
| `MQTT_OUTBOX` is empty | &nbsp;&nbsp;• This is expected at QoS 0; `MQTT_OUTBOX` tracks QoS 1 and 2 messages. See [Section 4.4.3](#443-mqtt_outbox).<br>&nbsp;&nbsp;• Check published values with the EMQX MQTT Client. See [Section 5.5](#55-emqx-mqtt-client). |
| Log timestamps do not match local time | &nbsp;&nbsp;• Set `Device Time Zone`. See [Section 4.2.1](#421-general).<br>&nbsp;&nbsp;• Check network access and SNTP synchronization. See [Section 4.5.2](#452-time). |
| Settings do not take effect after editing | &nbsp;&nbsp;• Restart the Modbus Gateway under **System > Reboot Device** and allow up to 20 seconds for it to boot. See [Section 5.4.2.2](#5422-system-reboot-device). |

