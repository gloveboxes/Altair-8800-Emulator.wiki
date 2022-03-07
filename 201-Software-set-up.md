# In this unit, you'll install the software required for the Altair emulator

The following list outlines the steps you'll need to complete. Be sure to follow the steps for your computer operating system.

There are two approaches, you can install the bits you require directly on your computer, or you can install using docker. Take the approach that works best for you.

For Docker users go to the [Docker section](#Altair-and-Docker-users), otherwise follow the steps for your operating system.

1. Install Visual Studio Code.
1. Install the required libraries.
1. Install and configure Mosquitto MQTT broker.
1. Clone the Altair Emulator repository.
1. Build the Altair emulator project.

## Windows 10 and 11 users

Complete the following steps:

1. If you have not done so already, then install Windows Subsystem for Linux [(WSL2)](https://docs.microsoft.com/windows/wsl/install) and Ubuntu 20.04.
1. Optional, but recommended, install the [Windows Terminal](https://docs.microsoft.com/windows/terminal/install)

## Install the required packages

The Altair project requires the following packages:

1. [libuv](http://docs.libuv.org/en/v1.x/design.html) event loop library.
1. SSL Development.
1. [OSSP uuid](http://www.ossp.org/pkg/lib/uuid/)
1. [Mosquitto](https://mosquitto.org/) MQTT broker.
1. C compiler and debugging tools.

## Windows Subsystem for Linux users

Follow these steps to install the required packages.

1. Open an WSL Ubuntu Terminal window.
1. Run the following command to install the required packages

    ```bash
    sudo apt-get install -y libuv1.dev cmake build-essential gdb curl libcurl4-openssl-dev libssl-dev uuid-dev ca-certificates git mosquitto libi2c-dev clang
    ```

## Linux desktop users

Follow these steps to install the required packages.

1. Open a Terminal window.
1. Run the following command to install the required packages

    ```bash
    sudo apt-get install -y libuv1.dev cmake build-essential gdb curl libcurl4-openssl-dev libssl-dev uuid-dev ca-certificates git mosquitto libi2c-dev clang
    ```

### macOS users

1. Install Xcode command line tools

    ```bash
    xcode-select --install
    ```

    <!-- https://osxdaily.com/2014/02/12/install-command-line-tools-mac-os-x/ -->

1. Install [Homebrew](https://brew.sh/)

    ```bash
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```

1. Open a Terminal window.
1. Run the following command to install the required packages.

    ```bash
    brew install mosquitto libuv openssl ossp-uuid
    ```

## Raspberry Pi users

### Install Raspberry Pi OS

The easiest way to install Raspberry Pi OS is to use the latest version of the [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

1. Check which version of Raspberry Pi OS your Raspberry Pi is [compatible](https://www.raspberrypi.com/software/operating-systems/) with.
1. If compatible, then install Raspberry Pi OS 64 bit **no desktop** to maximize memory for the Altair emulator build process.
1. Learn how to use the [Raspberry Pi Imager](https://youtu.be/ntaXWS8Lk34).
1. Select the Raspberry Pi Imager Settings icon to configure the operating system installation, wifi settings and more.

### Connect to your Raspberry Pi

1. From your desktop computer, start an SSH session to your Raspberry Pi.
1. From the SSH session, run the following command to install the required packages

    ```bash
    sudo apt-get install -y libuv1.dev cmake build-essential gdb curl libcurl4-openssl-dev libssl-dev uuid-dev ca-certificates git mosquitto libi2c-dev clang
    ```

### Raspberry Pi Sense HAT support

If you are building the Altair project on a Raspberry Pi with a [Raspberry Pi PI Sense HAT](https://www.raspberrypi.com/products/sense-hat/) then you need to enable the I2C bus.

1. Open a Terminal window
1. Run the following command to start the Raspberry Pi config utility.

    ```bash
    sudo raspi-config
    ```

1. Select **Interface options**
1. Select **I2C**
1. Select **Yes**
1. Press <kbd>ENTER</kbd>
1. Press <kbd>ENTER</kbd>
1. Select **Finish**
1. Press <kbd>ENTER</kbd>

Note. Later, you will learn how to control the brightness of the Pi Sense HAT LED Panel from Azure IoT Central.

### Clone the Altair emulator repository

For Windows users, you must clone the project into the WSL2 filesystem. Not the Windows filesystem.

Run the following commands to clone the Altair8800 emulator repo to your computer.

1. Clone the repo

    ```bash
    git clone https://github.com/gloveboxes/Altair8800.Emulator.UN-X.git Altair8800
    ```

1. Initialize the repo submodules

    ```bash
    cd Altair8800 && git submodule update --init --recursive
    ```

### Build the Altair 8800 emulator

Test that you can build the Altair 8800 project.

1. From a terminal window, go to the *Altair8800* folder that you cloned to your computer.
1. Run the following commands to compile the Altair project:

    ```bash
    cd AltairHL_emulator && \
    mkdir -p build && \
    cmake -B build && \
    cmake --build build --config release --target all && \
    cd ..
    ```

1. Check the build completion message to confirm a successful build. The build completion message will be similar to `[100%] Built target serializer`. If the build process fails, check that you installed all the required packages.

1. Close the command prompt.

## Altair and Docker users

Ensure you have Docker installed on your computer or device. For more information on installing docker then review the [Install Docker Engine](https://docs.docker.com/engine/install/) documentation.

### Docker convenience scripts

Docker have [convenience scripts](https://docs.docker.com/engine/install/debian/) for install Docker on Debian/Ubuntu/Raspberry Pi OS.

```bash
 curl -fsSL https://get.docker.com -o get-docker.sh && sudo sh get-docker.sh
 ```

### Manage Docker as a non-root user

Review the [Manage Docker as a non-root user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) document.

1. Grant the current user Docker rights

    ```bash
    sudo usermod -aG docker $USER
    ```

1. Reboot the system.

### Build the Altair 8800 docker image

You can use a prebuilt Altair 8800 docker image. Run the following command to pull the prebuilt Docker image.

#### For AMD64 or ARM64 platforms

```bash
docker pull glovebox/altair8800
```

#### For Raspberry Pi ARM64 with Pi Sense HAT

```bash
docker pull glovebox/altair8800-pisense
```

### Build Docker image from source

From a Terminal window, run the following commands.

Install the git client

```bash
sudo apt install git
```

1. Clone the repo

    ```bash
    git clone https://github.com/gloveboxes/Altair8800.Emulator.UN-X.git Altair8800
    ```

1. Go to the Altair repo folder on your computer.

    ```bash
    cd Altair8800
    ```

1. Raspberry Pi users. Run the following command if you have a Pi Sense Hat attached to your Raspberry Pi.

   ```bash
   sed -i 's/#<REMOVE_THIS_COMMENT_TO_ENABLE_PI_SENSE_HAT>//g' Docker/dockerfile
   ```

1. Build the docker image

    ```bash
    docker build --pull --rm -f "Docker/dockerfile" -t altair8800:latest "Docker"
    ```
