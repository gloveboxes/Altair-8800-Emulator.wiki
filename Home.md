# Welcome to the cloud-enabled Altair 8800 emulator wiki

Welcome to the Altair 8800 emulator repo. If you're interested in [retrocomputing](https://en.wikipedia.org/wiki/Retrocomputing), software development, computer fundamentals, and cloud services you've arrived at the right repo.

The Altair 8800 kick-started the personal computer revolution. You can learn more about the Altair on the [Altair 8800 Wikipedia page](https://en.wikipedia.org/wiki/Altair_8800?azure-portal=true).

The Altair 8800 emulator runs on [POSIX](https://en.wikipedia.org/wiki/POSIX) compatible operating systems including Raspberry Pi OS, Desktop Linux, [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install), and macOS on Apple Silicon and Intel.

The project introduces computer fundamentals and software development with a climate sustainability theme. The Altair project can run standalone and is a fantastic safe way to explore machine-level programming, Intel 8080 Assembly programming, along with C and BASIC development. All the source code is provided under an MIT License, and contributions are very welcome.

Optionally, the project integrates free weather and pollution cloud services from [Open Weather Map](http://openweathermap.org), along with [Azure IoT Central](https://azure.microsoft.com/en-au/services/iot-central/), and [Azure Anomaly Detection Cognitive Service](https://azure.microsoft.com/services/cognitive-services/anomaly-detector/).

What will you learn about:

- Safe low-level machine and assembly programming.
- Software development in BASIC and C.
- Programming the Altair 8800 emulator with the virtual front panel.
- How to extend the Intel 8080 input/output ports to integrate with cloud services.
- Weather and pollution cloud services
- Azure services, including IoT, Stream Analytics, Anomaly detection.

<!-- ![](media/altair_with_azure_data_ai.png) -->

This project is based on the [Azure Sphere Cloud-Enabled Altair 8800](https://github.com/AzureSphereCloudEnabledAltair8800).

## Skills required

1. If you are planning on running the Altair emulator on a Raspberry Pi it is assumed you can:
    - Create a Raspberry Pi boot disk and start your Raspberry Pi.
    - Start an SSH session from your desktop computer to the Raspberry Pi.
1. You have some basic software development knowledge.

## Documentation

Navigate the wiki sidebar documentation starting with the [Introduction to the Web Terminal](./01-introduction-to-the-Web-Terminal) page.

## Raspberry Pi with a Pi Sense HAT

The Altair emulator runs on a Raspberry Pi. If you pair a [Pi Sense HAT](https://www.raspberrypi.com/products/sense-hat/) with a  Raspberry Pi, the Altair front panel address bus and data bus are displayed on the Pi Sense HAT 8x8 LED panel.

| Raspberry Pi Sense HAT  | Altair front panel  |
|--|--|
| <img src=./media/raspberry_pi_sense_hat_map.png> |  <img src=./media/raspberry_pi_sense_hat.gif> |

## Altair history

![The image shows the Altair 8800](media/altair-8800-smithsonian-museum.png)

[Altair 8800 image attribution - Smithsonian Museum](https://commons.wikimedia.org/wiki/File:Altair_8800,_Smithsonian_Museum.jpg)

The Altair 8800 was built on the [Intel 8080](https://en.wikipedia.org/wiki/Intel_8080?azure-portal=true) CPU, the second 8-bit microprocessor manufactured by Intel in 1974. By today's standards, it's a simple CPU design, perfect for learning computing fundamentals because of its small instruction set.

The original Altair 8800 was programmed by setting switches on the front panel. It was a painstaking, error-prone process to load and run a program. The Altair 8800 had a series of LEDs and switches that you used to load apps and determine the state of the Altair.

You could save and load applications from a paper tape reader connected to the Altair 8800. As the Altair 8800 grew in popularity, more options became available. You could attach a keyboard, a computer monitor, and finally disk drives, a more reliable way to save and load applications.

## Altair 8800 emulator architecture

![The following diagram summarizes the Altair emulator architecture.](media/Altair_8800_Application_Architecture.png)

Starting from the bottom left and moving up and then to the right.

- **POSIX Compatible OS:**. The Altair 8800 emulator runs on [POSIX](https://en.wikipedia.org/wiki/POSIX) compatible operating systems, including Linux, macOS, [Windows WSL 2](https://docs.microsoft.com/windows/wsl), and Raspberry Pi OS.
- **WebSocket & Azure IoT C:** These communication libraries connect the Altair emulator to the web terminal and cloud services. The Altair terminal IO messages are routed over [WebSockets](https://en.wikipedia.org/wiki/WebSocket), and the Azure IoT C SDK connects the Altair to Azure IoT Central.
- **libuv library:** The Altair coordinates activities on the main thread using the [uvlib](http://docs.libuv.org/en/v1.x/index.html) library event loop services.
- **EdgeDevX:** This library simplifies access to Azure IoT services, provides event-timer services, along with several useful utilities.
- **Terminal IO & Cloud Services:** The Intel 8080 CPU provides 256 input ports and 256 output ports. The Intel 8080 ports were used to integrate peripherals such as disk drives, printers, and modems. However, for the Altair emulator, these ports are used to integrate communications and cloud services. Terminal input and output ports are routed over WebSockets, other ports are used for timing services, access to weather and pollution data, plus Azure IoT services.
- **Intel 8080 emulator:** This is an open-source software implementation of the Intel 8080 CPU. The Intel 8080 emulator executes Intel 8080 applications including the CP/M operating system, compilers, apps, and games.
- **CPU Monitor:** The CPU monitor implements the virtual Altair front panel, along with memory disassembler, tracer, and Altair emulator reset.
- **CP/M:** CP/M originally stood for Control Program/Monitor. Later, CP/M became known as Control Program for Microcomputers. It was a mass-market operating system created in 1974 for Intel 8080/85-based microcomputers by Gary Kildall of Digital Research, Inc.
- **Programming languages:** Included on the main disk image are the Microsoft BASIC interpreter, the BDS C compiler, and the Intel and Microsoft assemblers and linkers.
- **Altair BASIC:** By default the Altair emulator boots CP/M, but it is easy to boot the original Altair BASIC program written by Bill Gates and Paul Allan. Altair BASIC was Microsoft's first product. At the time, Altair BASIC was a huge step forward because it allowed people to write programs using a high-level programming language.
- **Altair Web Terminal:** Provides a web browser-hosted Altair terminal. The web terminal is built using the Xterm library. Xterm.js provides a web browser-hosted terminal, WebSockets integrates Xterm with the Altair emulator.
- **Open Weather Map**: Open Weather Map provides planet-scale weather and pollution data services. Open Weather Map provides free access to weather and pollution data by geographic location.
- **Azure IoT Central:** [Azure IoT Central](https://azure.microsoft.com/services/iot-central?azure-portal=true) is a customizable cloud-based Internet of Things (IoT) application platform. You can chart data, analyze data, create rules, export data, and more.

## Intel 8080 input and output ports

The Intel 8080 CPU can address up to 256 input ports and 256 output ports; allowing for virtually unlimited system expansion. Access to the ports is via the IN and OUT [Intel 8080 CPU instructions](https://github.com/AzureSphereCloudEnabledAltair8800/Altair8800.manuals/blob/master/98-153B_Intel_8080_Microcomputer_Systems_Users_Manual_197509.pdf).

## Example of i8080 IO ports used to integrate peripherals

![The image shows an example of Intel 8080 IO port usage](media/i8080_ports.png)

## Extended Altair emulator software-enabled ports

The Altair emulator uses Intel 8080 IO ports to provide application time services, true random numbers, and access to cloud services. The Intel 8080 software-enabled IO ports are defined in the *io_ports.c* file.

### Output ports

| Port | Description |
|------|-------------|
| 30   | Set timer period |
| 31   | Publish JSON to IoT Hub/Central (Max 256 characters) (Note 3) |
| 32   | Publish weather and pollution data to IoT Hub/Central (Note 3) |

### Input ports

| Port | Description |
|------|-------------|
| 30   | Query timer status. Enabled or expired (true or false) |
| 41   | Returns the current system tick count |
| 42   | Returns the current [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) date and time |
| 43   | Returns the current local date and time |
| 44   | Returns random number seeds between -32000 and 32000 |
| 45   | Returns temperature (Note 1)
| 46   | Returns pressure (Note 1)
| 47   | Returns relative humidity (Note 1)
| 48   | Returns observation (Note 1)
| 49   | Returns latitude (Note 2)
| 50   | Returns longitude (Note 2)
| 53   | Returns wind speed (Note 1)
| 54   | Returns wind direction (Note 1)
| 55   | Returns country name (Note 2)
| 57   | Returns city name (Note 2)
| 60   | Returns air quality index (Note 1)
| 61   | Returns carbon monoxide level (Note 1)
| 62   | Returns nitrogen monoxide level (Note 1)
| 63   | Returns nitrogen dioxide level (Note 1)
| 64   | Returns ozone level (Note 1)
| 65   | Returns sulphur dioxide level (Note 1)
| 66   | Returns ammonia level (Note 1)
| 67   | Returns particulate matter 2.5 level (Note 1)
| 68   | Returns particulate matter 1.0 level (Note 1)

**Notes.**

1. Requires an Open Weather Map API Key, and an active internet connection.
1. Requires an active internet connection to call the https://get.geojs.io/v1/ip/geo.json web service.
1. Requires an active internet connection and a free or paid tier or Azure IoT Central.

## Using Intel 8080 Input Output ports

The following code snippets use the Intel 8080 IO ports. The code samples included on the CP/M boot disk expand on these snippets.

### Assembler access to Intel 8080 IO Ports

The following assembly code demonstrates the use of the Intel 8080 IO port 30 timer. This is a snippet of the sleep.asm sample included on drive A: of the Altair emulator.

```asm
      ORG 0100H   ;CP/M base of TPA (transient program area)
      MVI A,2     ;Move 2 to the accumulator to set a 2 second delay
      OUT 30      ;Start timer
LOOP: IN 30       ;Get delay timer state into the accumulator
      CPI 00H     ;If accumulator equal to 0 then timer has expired
      JZ BACK     ;Jump on zero
      JMP LOOP
BACK: RET
```

### BSD C access to Intel 8080 IO Ports

The following C code demonstrates the use of the Intel 8080 IO port 30 timer. This is a snippet of the hw.c sample included on drive A: of the Altair emulator.

```c
outp(30,1);      /* Enable delay for 1 second */
while(inp(30));  /* Wait for delay to expire */
```

### BASIC access to Intel 8080 IO Ports

The following BASIC code demonstrates the use of the Intel 8080 IO port 30 timer. This is a snippet of the COUNT.BAS sample included on drive A: of the Altair emulator.

```basic
900 REM This sleep subroutine sleeps or delays for 1 second
1000 OUT 30, 1
1100 WAIT 30, 1, 1
1200 RETURN
```
