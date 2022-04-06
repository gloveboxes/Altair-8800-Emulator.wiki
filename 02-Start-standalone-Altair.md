# Running the Altair emulator

The easiest way to run the Altair 8800 emulator is with Docker. You need to install Docker on your Linux, macOS, Windows, or Raspberry Pi computer.

If you prefer, you can compile the Altair code from the source code and run it as a native application on your computer. For more information, refer to [Compiling the Altair emulator](./200-Compiling-the-Altair-emulator.md).

## Install Docker

Install Docker on your computer.

- [Install Docker Desktop on Windows](https://docs.docker.com/desktop/windows/install/)
- [Install Docker Desktop on Mac](https://docs.docker.com/desktop/mac/install/)

- Install Docker on Linux and Raspberry Pi

    Docker has a [script](https://docs.docker.com/engine/install/debian/) to install Docker on Debian, Ubuntu, and Raspberry Pi OS. Run this script using the following command.

    ```bash
     curl -fsSL https://get.docker.com -o get-docker.sh && sudo sh get-docker.sh
    ```

    Review the [Manage Docker as a non-root user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) document.

    1. Grant the current user Docker rights

        ```bash
        sudo usermod -aG docker $USER
        ```

    1. Reboot the system.

## Start the Altair emulator Docker container

The Docker Altair image runs on 64 bit Linux, macOS, Windows, and Raspberry Pi OS. Better still, if you have a Raspberry Pi and a Pi Sense HAT the Altair 8800 front panel address and data bus LEDs will be displayed on the Pi Sense HAT 8x8 LED panel. The address and data bus LEDs give you a visual indication of the state of the Intel 8080 CPU.

## Create a CopyX folder

The Altair emulator includes the [MicroPro Word-Master](https://wiki.polaire.nl/lib/exe/fetch.php?media=micropro_wordmaster.pdf) text editor for editing documents and source code. Word-Master was advanced for its day, but by today's standards, not the most user-friendly. It's easier to edit files including Assembly, C, and BASIC code on your computer using [Visual Studio Code](https://code.visualstudio.com/), and then copy the file to the Altair filesystem using the CP/M CopyX program. For more information about the CopyX app, refer to [Copying files to the Altair emulator](#copying-files-to-the-altair-emulator).

Create a CopyX folder on the computer you plan to run the Altair emulator Docker image. From a command prompt, run the following command.

```bash
mkdir -p ~/CopyX
```

## Start the Altair Docker image

There are two Altair Docker images. The first is for general use on 64-bit [Linux, macOS, Windows and Raspberry Pi operating systems](#general-linux-macos-windows-and-raspberry-pi-users). The second image is for a Raspberry Pi running [Raspberry Pi OS with a Pi Sense HAT](#raspberry-pi-with-pi-sense-hat-users). Be sure to run the Docker image that matches your system.

### General Linux, macOS, Windows, and Raspberry Pi users

Run the following command to start the Altair emulator. This will map the CopyX folder into the Altair 8800 emulator container and map the ports for the web terminal. Replace the Australia/Sydney time zone with your local time zone.

```bash
docker run -e TZ=Australia/Sydney -d -v ~/CopyX:/Altair8800/AltairHL_emulator/CopyX -p 8081:8081 -p 8082:8082 --name altair8800 --rm glovebox/altair8800:latest
```

### Disable Raspberry Pi WiFi power management

If you are running the Altair emulator on a Raspberry Pi it is recommended to disable WiFi Power management to improve network stability.

```bash
sudo iwconfig wlan0 power off
```

To disable power management on reboot, refer to [preventing the WiFi module from going to sleep](https://www.heelpbook.net/2021/raspberry-pi-4-preventing-wifi-module-to-go-to-sleep-mode/).

### Raspberry Pi with Pi Sense HAT users

If you have a Raspberry Pi with a Pi Sense HAT, run the following commands.  These commands will:

- enable I2C hardware access,
- map the CopyX folder into the Altair 8800 emulator container,
- map the ports for the web terminal,
- and enables Docker privileged mode required to access the Raspberry Pi Sense HAT.

From the command prompt, run the following command to enable I2C support for the Pi Sense HAT.

```bash
sudo raspi-config nonint do_i2c 0
```

From the command prompt, run the following command to download and run the Docker image with Pi Sense HAT support. Replace the Australia/Sydney time zone with your local time zone.

```bash
docker run -e TZ=Australia/Sydney -d --privileged -v ~/CopyX:/Altair8800/AltairHL_emulator/CopyX -p 8081:8081 -p 8082:8082 --name altair8800 --rm glovebox/altair8800-pisense:latest
```

## Open the Web Terminal

Open the Web Terminal to access the Altair emulator. Follow these steps.

1. Familiarize yourself with the [Web Terminal](./01-introduction-to-the-Web-Terminal) and the CP/M operating system.
1. From your web browser open the following link [localhost:8081/terminal.html](http://localhost:8081/terminal.html). Note, if you are running the Altair emulator on a remote device such as a Raspberry Pi, then open the web terminal specifying the device hostname in the URL, eg [raspberrypi:8081/terminal.html](http://raspberrypi:8081/terminal.html)
1. Press the Enter key and you will be greeted by the CP/M command prompt.

    ![The image shows the web terminal](./media/web_terminal.png)

## Stop the Altair emulator Docker container

Use the following command to stop the Altair emulator Docker container.

```bash
docker stop altair8800
```

## Restart the Altair emulator Docker container

Use the following command to start the Altair emulator Docker container that you previously stopped.

```bash
docker start altair8800
```

## Delete the Altair emulator Docker container

First, stop the Altair emulator Docker container, then delete the Altair emulator container.

**WARNING** Deleting the Altair emulator Docker container will also delete any data and programs you have stored on the Altair.

Use the following command to delete the Altair Docker container.

```bash
docker container rm altair8800
```

## Copying files to the Altair emulator

1. Create a file in the ~/CopyX folder and save the file. The filename **MUST** be all **CAPITAL LETTERS**. The Altair CP/M filesystem uses all CAPITAL LETTERS for filenames. If you don't name the file with capital letters the file will not be found or copied to the Altair filesystem. The CP/M filesystem limits filenames to eight characters, followed by a three-character extension, for example, FILENAME.TXT.

1. From the Altair web terminal command prompt run the following CP/M command.

    ```cpm
    a:copyx YOUR_FILE_NAME
    ```
