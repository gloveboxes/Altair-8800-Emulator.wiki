# In this unit, you'll install the software required for Azure Sphere development.

The following list outlines the steps you'll need to complete. Be sure to follow the steps for your computer operating system.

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

1. From your desktop computer, start an SSH session to your Raspberry Pi.
1. From the SSH session, run the following command to install the required packages

    ```bash
    sudo apt-get install -y libuv1.dev cmake build-essential gdb curl libcurl4-openssl-dev libssl-dev uuid-dev ca-certificates git mosquitto libi2c-dev clang
    ```

### Raspberry Pi Sense HAT support

If you are building the Altair project on a Raspberry Pi with a PI Sense HAT then you need to enable I2C support.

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

## Install optional software packages

The following packages are optional, but recommended if you wish to explore the Altair 8800 emulator source code.

1. Install [Visual Studio Code](https://code.visualstudio.com&azure-portal=true).
1. Install the [Visual Studio Code Remote-WSL extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl&azure-portal=true).
1. Install the [Visual Studio Code CodeLLDB extension](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb)

### Clone the repository

For Windows users, you must clone the project into the WSL2 filesystem. Not the Windows filesystem.

Use the following commands to clone the Altair8800Linux GitHub repo to your computer.

1. Clone the repo

    ```bash
    git clone https://github.com/gloveboxes/Altair8800Linux.git
    ```

1. Git initialize the repo submodules

    ```bash
    cd Altair8800Linux && git submodule update --init --recursive
    ```

### Build the Altair 8800 emulator

Test that you can build the Altair 8800 project.

1. From a terminal window, go to the *Altair8800Linux* folder that you cloned to your computer.
1. Run the following commands to compile the Altair project:

    ```bash
    cd AltairHL_emulator && \
    mkdir -p build && \
    cmake -B build && \
    cmake --build build --config release --target all
    ```

1. Check the build completion message to confirm a successful build. The build completion message will be similar to `[100%] Built target serializer`. If the build process fails, check that you installed all the required packages.

1. Close the command prompt.
