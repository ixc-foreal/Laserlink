# LASERLINK

### ESP32-based optical data transmission using a laser

LASERLINK is an experimental free-space optical communication project. It sends data between two computers through an optical link using a laser transmitter, an optical receiver, and two ESP32 boards. The computers communicate with their respective ESP32 boards over USB serial; the data link between the two sides is optical.

## Features

- Send typed text between the sender and receiver applications
- Transfer image files
- Transfer GIF animations
- Separate Windows desktop applications for sending and receiving
- USB serial communication between each desktop application and its ESP32
- Packet-based transfer and reconstruction for supported media
- CRC32 integrity checking for image transfers
- Serial-port selection and connection status in the desktop applications
- Visual feedback and incoming-media preview in the receiver application

LASERLINK is an experimental prototype. Actual performance depends on the optical components, alignment, ambient light, firmware configuration, and transmission settings. It is not a replacement for a production networking or communication system.

## System architecture

The system has two sides:

1. **Sender:** Sender desktop app → USB serial → Sender ESP32 → laser transmitter
2. **Receiver:** Optical receiver/sensor → Receiver ESP32 → USB serial → Receiver desktop app

The sender and receiver computers do not need a direct network connection to exchange data. The optical path carries the transmission between the hardware endpoints.

## Hardware

The prototype uses:

| Quantity | Component |
| ---: | --- |
| 2 | ESP32 development boards |
| 1 | 5 V DC, 650 nm laser module |
| 1 | Optical receiver module |
| 2 | Breadboards |
| 1 | 2N2222A transistor |
| 1 | 10 kΩ resistor |
| As required | Jumper wires |
| 2 | PCs (one sender computer and one receiver computer) |
| 2 | USB data cables, one for each ESP32 |

**Prototype power note:** Although the laser module is labelled/rated for 5 V, the described prototype wiring connected its positive terminal to the ESP32 3.3 V pin during testing. This records the tested arrangement; it does not establish that 3.3 V is the manufacturer's recommended operating voltage or that every 5 V laser module will operate safely or reliably that way. Check the exact module datasheet and supply requirements before reproducing the circuit. Do not exceed the module's rated voltage or current.

Use compatible firmware on both ESP32 boards. The desktop applications alone do not perform the optical decoding; that work is handled by the receiver hardware and firmware.

## ESP32 firmware and wiring

Both ESP32 boards must be programmed with firmware compatible with the LASERLINK desktop applications and with each other.

The following connections document the working prototype wiring described for this build. The breadboard row numbers refer to the positions used in that prototype; use the same physical layout when reproducing it.

### Receiver wiring

The optical receiver module connects to the receiver ESP32 as follows:

| ESP32 / breadboard connection | Receiver module pin |
| --- | --- |
| ESP32 3.3V power rail | VCC |
| ESP32 GND ground rail | GND |
| ESP32 GPIO4 (through the breadboard signal row) | OUT |

The receiver module has two onboard 10 kΩ resistors. No additional external resistor is used in this working setup.

### Transmitter wiring

The transmitter uses an ESP32, a 2N2222A transistor, a 10 kΩ resistor, and a laser module. With the flat face of the transistor facing you, the prototype connections were recorded as:

| Breadboard row | Connection |
| ---: | --- |
| 10 | ESP32 GND and the transistor's first pin |
| 11 | Transistor's middle pin and one end of the 10 kΩ resistor |
| 12 | Transistor's last pin and the laser's negative (−) terminal |
| 15 | ESP32 GPIO5 (D5) and the other end of the 10 kΩ resistor |
| 20 | ESP32 3.3V and the laser's positive (+) terminal |

In this arrangement, GPIO5 drives the transistor through the 10 kΩ resistor, while the transistor switches the laser's negative connection.

**Transistor pinout warning:** The table records the physical pin positions used in this prototype, not a universal 2N2222A pinout. Pin arrangements can differ between transistor manufacturers and package variants. Before wiring or powering the circuit, identify the emitter, base, and collector from the datasheet for the exact transistor part being used. Do not assume that the first, middle, and last pins have the same functions on every 2N2222A.

### Firmware and flashing

The firmware source files and flashing instructions are not currently included in this repository. Use firmware compatible with the LASERLINK desktop applications and with each other. When firmware files are added, the flashing guide should identify the required board type, USB port, upload settings, and any required libraries.

Confirm the correct board, module voltage, and transistor pinout before powering the circuit. ESP32 GPIO pins are not 5 V tolerant.

## USB-to-serial driver (Windows)

Each computer must be able to recognize its connected ESP32 as a serial (COM) port. Windows may install the required USB-to-serial driver automatically. If the board does not appear as a COM port, install the driver that matches the USB-to-UART chip on that ESP32 development board.

Common USB-to-UART chips and their official Windows driver pages:

- **CP210x / CP2102:** [Silicon Labs CP210x USB-to-UART VCP drivers](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers)
- **CH340 / CH341:** [WCH CH340/CH341 Windows driver](https://www.wch-ic.com/downloads/CH341SER_EXE.html)

To identify the chip in Windows:

1. Connect the ESP32 board to the computer using a USB data cable.
2. Open Device Manager.
3. Check **Ports (COM & LPT)** and **Other devices**.
4. Look for a device name such as **Silicon Labs CP210x USB to UART Bridge** or **USB-SERIAL CH340**.
5. Install the matching driver from the official manufacturer page if Windows has not installed it already.
6. Reconnect the board and check that it appears under **Ports (COM & LPT)** with a COM number.

Repeat this for both computers/ESP32 boards. Select the COM port shown by Windows in the corresponding LASERLINK application. The exact driver depends on the USB-to-UART chip fitted to the board; do not install a driver based only on the ESP32 processor name.

## Run from source

Clone the repository:

```bash
git clone https://github.com/ixc-foreal/Laserlink.git
cd Laserlink
```

Install the Python dependencies:

```bash
python -m pip install -r requirements.txt
```

Launch the sender:

```bash
python laser_sender.py
```

Launch the receiver on the other computer:

```bash
python laser_receiver.py
```

Keep `laserlink.ico` alongside the applications when running from source if you want the custom window icon.

## Windows executable builds

Prebuilt Windows applications are available through the repository's [GitHub Releases](https://github.com/ixc-foreal/Laserlink/releases) page.

To build the applications from source, install PyInstaller and the project dependencies:

```bash
py -m pip install -r requirements.txt
py -m pip install pyinstaller
```

Build the sender:

```bash
py -m PyInstaller --clean --noconfirm --onefile --windowed --icon=laserlink.ico --add-data "laserlink.ico;." --name=LASERLINK-Sender laser_sender.py
```

Build the receiver:

```bash
py -m PyInstaller --clean --noconfirm --onefile --windowed --icon=laserlink.ico --add-data "laserlink.ico;." --name=LASERLINK-Receiver laser_receiver.py
```

The executables are created in the `dist` directory.

### First-time setup on Windows

1. Download the sender and receiver executables from the [GitHub Releases](https://github.com/ixc-foreal/Laserlink/releases) page.
2. Connect each ESP32 board to its respective computer using a USB data cable.
3. Install the matching USB-to-serial driver if Windows does not recognize the board as a COM port.
4. Confirm that both ESP32 boards have compatible firmware installed.
5. Open the sender and receiver applications, select the correct COM ports, and connect.
6. Align the optical transmitter with the receiver sensor before starting a transfer.

The desktop applications are packaged as Windows executables, so Python is not required to run those builds. The USB-to-serial driver and compatible ESP32 firmware are still required. A clean installation test on a separate Windows PC has not yet been documented for this release; compatibility on every Windows configuration is not guaranteed.

## Basic usage

1. Connect the sender ESP32 to the sender computer over USB.
2. Connect the receiver ESP32 to the receiver computer over USB.
3. Open the LASERLINK Sender and LASERLINK Receiver applications.
4. Select the correct serial port in each application and connect.
5. Align the optical transmitter with the receiver sensor.
6. Select the supported data type and send from the sender application.
7. Check the receiver preview and save the received content.

The sender and receiver must use compatible firmware and matching serial/transmission settings. Follow the firmware configuration used by your hardware build.

## Troubleshooting

### ESP32 does not appear as a COM port

- Confirm that the USB cable supports data; charge-only cables cannot provide a serial connection.
- Try another USB port and reconnect the board.
- Open Windows Device Manager and check **Ports (COM & LPT)** and **Other devices**.
- Identify the USB-to-UART chip and install its matching driver using the links in the driver section above.
- Disconnect and reconnect the board, then check whether a COM port appears.

### The application cannot connect to the selected COM port

- Confirm that the selected COM number matches the ESP32 in Device Manager.
- Close other programs or serial monitors that may already be using that COM port.
- Reconnect the ESP32 and restart the application if the port has changed.
- Check that the board is powered and that its USB data connection is stable.

### No data is received or a transfer fails

- Confirm that both ESP32 boards are powered and running compatible firmware.
- Check that the sender and receiver applications are connected to the correct COM ports.
- Verify that the optical transmitter is aimed toward the receiver sensor and that the optical path is not obstructed.
- Check the wiring and power connections against the diagram for your exact hardware revision.
- Reduce strong ambient light interference and realign the transmitter and receiver.
- Confirm that both sides use matching firmware and serial/transmission settings.
- Try a small text transfer first to check the link before attempting larger media files.

If the issue continues, record the application version, ESP32 board type, USB-to-UART chip, COM port, and any error message when reporting the problem.

## Repository files

| File | Purpose |
| --- | --- |
| `laser_sender.py` | Sender desktop application |
| `laser_receiver.py` | Receiver desktop application |
| `laserlink.ico` | Application icon |
| `requirements.txt` | Python dependencies |

## Releases

Downloadable Windows builds are available on the [GitHub Releases page](https://github.com/ixc-foreal/Laserlink/releases). Check the release notes for the included features and version-specific requirements.

## Safety

Never point a laser toward a person's or animal's eyes, vehicles, aircraft, or reflective surfaces. Use an appropriate low-power module, keep the beam directed toward the receiver, and follow the laser module's safety documentation. Also verify the receiver module's output voltage before connecting it to an ESP32 GPIO; ESP32 GPIO pins are not 5 V tolerant.

---

Built with curiosity, code, and a little bit of light.
