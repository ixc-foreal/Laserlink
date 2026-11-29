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

- Two ESP32 development boards
- A laser transmitter module/circuit
- An optical receiver or light-sensor module
- USB connections from each ESP32 to its computer
- Appropriate wiring and power supplies

Use compatible firmware on both ESP32 boards. The desktop applications alone do not perform the optical decoding; that work is handled by the receiver hardware and firmware.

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

Prebuilt Windows applications are intended to be distributed through the repository's **GitHub Releases** page when a release is published.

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

## Basic usage

1. Connect the sender ESP32 to the sender computer over USB.
2. Connect the receiver ESP32 to the receiver computer over USB.
3. Open the LASERLINK Sender and LASERLINK Receiver applications.
4. Select the correct serial port in each application and connect.
5. Align the optical transmitter with the receiver sensor.
6. Select the supported data type and send from the sender application.
7. Check the receiver preview and save the received content.

The sender and receiver must use compatible firmware and matching serial/transmission settings. Follow the firmware configuration used by your hardware build.

## Repository files

| File | Purpose |
| --- | --- |
| `laser_sender.py` | Sender desktop application |
| `laser_receiver.py` | Receiver desktop application |
| `laserlink.ico` | Application icon |
| `requirements.txt` | Python dependencies |

## Releases

Downloadable Windows builds will be published on the [GitHub Releases page](https://github.com/ixc-foreal/Laserlink/releases). Check the release notes for the included features and version-specific requirements.

## Safety

Never point a laser toward a person's or animal's eyes, vehicles, aircraft, or reflective surfaces. Use an appropriate low-power module, keep the beam directed toward the receiver, and follow the laser module's safety documentation. Also verify the receiver module's output voltage before connecting it to an ESP32 GPIO; ESP32 GPIO pins are not 5 V tolerant.

---

Built with curiosity, code, and a little bit of light.
