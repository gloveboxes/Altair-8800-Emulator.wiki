# Start the Altair emulator

Follow the link that matches your set up. For:

* [Visual Studio Code users](#Start-for-Visual-Studio-Code-users)
* [Linux and WSL users](#Start-for-Linux-and-WSL-users)
* [Docker users](#Start-for-Docker-users)
* [Raspberry Pi users](#Start-for-Raspberry-Pi-users)

## Start for Visual Studio Code users

### Install Visual Studio Code

1. Install [Visual Studio Code](https://code.visualstudio.com&azure-portal=true).

You need to pass the IoT Central and derived device key to your application.

1. Open a Terminal command prompt.
    If you are using Windows Subsystem for Linux then open a WSL command prompt.
1. Go to the *Altair8800/AltairHL_emulator* folder
1. Run the following command to open the folder with VS Code.

    ```bash
    code .
    ```

1. Install the following Visual Studio Code extensions:
    - If using WSL, then install the [Visual Studio Code Remote-WSL extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl&azure-portal=true).
    - [Visual Studio Code CodeLLDB extension](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb)
    - [CMake Tools extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)
    - [C/C++ extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)

1. Open the .vscode/launch.json file in VS Code.
1. Update the [args] json property for the build configuration.
1. Add the following information.

    - Your DPS or IoT Central ID Scope.
    - Your device id.
    - Your derived device key.

    **"args": ["-s", "<YOUR_SCOPE_ID>", "-d", "<YOUR_DEVICE_ID>", "-k", "<YOUR_DERIVED_DEVICE_KEY>", "-n", "wlan0", "-o", "<YOUR_OPEN_WEATHER_MAP_API_KEY>"],**

1. Save the launch.json file.
1. Select the **Clang** Kit.
1. Press <kbd>F5</kbd> to compile and launch the Altair emulator.
1. Skip to the [Start the Altair Web Terminal](#Start-the-Altair-Web-Terminal) section.

## Start for Linux and WSL users

### Run the Altair emulator from the command line

1. From a Terminal window, navigate to the *Altair8800** folder you cloned to your computer.
1. Change to the AltairHL_emulator folder.
1. Run the following commands to compile the Altair project:

    ```bash
    cd AltairHL_emulator && \
    mkdir -p build && \
    cmake -B build && \
    cmake --build build --config release --target all
    ```

1. Start the Altair emulator.

    ```bash
    ./build/Altair_emulator -s "<YOUR_SCOPE_ID>" -d "<YOUR_DEVICE_ID>" -k "<YOUR_DERIVED_DEVICE_KEY>" -n "wlan0" -o "<YOUR_OPEN_WEATHER_MAP_API_KEY>"
    ```

1. You can also run the Altair emulator as a background service with the following command.

    ```bash
    nohup ./build/Altair_emulator -s "<YOUR_SCOPE_ID>" -d "<YOUR_DEVICE_ID>" -k "<YOUR_DERIVED_DEVICE_KEY>" -n "wlan0" -o "<YOUR_OPEN_WEATHER_MAP_API_KEY>" &
    ```

1. Skip to the [Start the Altair Web Terminal](#Start-the-Altair-Web-Terminal) section.

## Start for Docker users

If you followed the [Software set up](./02-Software-set-up#Altair-and-Docker-users) docs you should have already pulled or built the Altair docker image.

### Update the Altair environment file

### Create the Altair docker environment file

1. Go to the *Altair8800* folder that you cloned to your computer.
1. Using Visual Studio Code or a text edit of your choice, open the docker *altair.env* environment file.
1. Update the values with your data.

    ```text
    ID_SCOPE=REPLACE_WITH_YOUR_IOT_CENTRAL_ID_SCOPE
    DEVICE_ID=REPLACE_WITH_YOUR_DEVICE_ID
    DERIVED_KEY=REPLACE_WITH_YOUR_DERIVED_DEVICE_KEY
    OPEN_WEATHER_MAP_API_KEY=REPLACE_WITH_YOUR_OPEN_WEATHER_MAP_API_KEY
    ```

1. Save file.

### Start the Docker Altair container

#### Prebuilt pulled image

```bash
docker run -it -p 8081:8081 -p 8082:8082 --env-file altair.env --name altair8800 --rm glovebox/altair8800:latest
```

Raspberry Pi with Pi Sense HAT

```bash
docker run -it --privileged -p 8081:8081 -p 8082:8082 --env-file altair.env --name glovebox/altair8800 --rm altair8800:latest
```

#### Built from source docker image

1. Start the Altair docker image in interactive mode to test everything starts correctly.

    ```bash
    docker run -it -p 8081:8081 -p 8082:8082 --env-file altair.env --name altair8800 --rm altair8800:latest
    ```

    For example.

    ```bash
    docker run -it -p 8081:8081 -p 8082:8082 --env-file altair.env --name altair8800 --rm altair8800:latest
    ```

1. Check the Docker interactive terminal output for any error messages.

1. From a Terminal window, stop the docker image.

    ```bash
    docker stop altair8800
    ```

1. Start the Altair docker image as a background/daemon container.

    ```bash
    docker run -d -p 8081:8081 -p 8082:8082 --env-file altair.env --name altair8800  altair8800:latest
    ```

1. For Raspberry Pi Docker users with a Raspberry Pi Sense Hat

    To access the underlying hardware on a Raspberry Pi you need to run the Docker container in privileged mode.

    ```bash
    docker run -it --privileged -p 8081:8081 -p 8082:8082 --env-file altair.env --name altair8800 --rm altair8800:latest
    ```

1. Map in the CopyX folder

    ```bash
    docker run -d --restart always -v $(pwd)/CopyX:/Altair8800/AltairHL_emulator/CopyX -p 8081:8081 -p 8082:8082 --env-file altair.env --name altair8800 glovebox/altair8800:latest
    ```

1. Skip to the [Start the Altair Web Terminal](#Start-the-Altair-Web-Terminal) section.

## Start for Raspberry Pi users

### Enable Raspberry Pi Sense HAT

tbc...

### Run the Altair emulator from the command line

1. From a Terminal SSH window, navigate to the *Altair8800** folder you cloned to your computer.
1. Change to the AltairHL_emulator folder.
1. Run the following commands to compile the Altair project:

    ```bash
    cd AltairHL_emulator && \
    mkdir -p build && \
    cmake -B build && \
    cmake --build build --config release --target all
    ```

1. Start the Altair emulator.

    ```bash
    ./build/Altair_emulator -s "<YOUR_SCOPE_ID>" -d "<YOUR_DEVICE_ID>" -k "<YOUR_DERIVED_DEVICE_KEY>" -n "wlan0" -o "<YOUR_OPEN_WEATHER_MAP_API_KEY>"
    ```

1. You can also run the Altair emulator as a background service with the following command.

    ```bash
    nohup ./build/Altair_emulator -s "<YOUR_SCOPE_ID>" -d "<YOUR_DEVICE_ID>" -k "<YOUR_DERIVED_DEVICE_KEY>" -n "wlan0" -o "<YOUR_OPEN_WEATHER_MAP_API_KEY>" &
    ```

1. Skip to the [Start the Altair Web Terminal](#Start-the-Altair-Web-Terminal) section.

## Trouble shooting Raspberry Pi issues

1. Ensure strong WiFi connection
1. Disabling the WiFi power management can improve stability

    ```bash
    sudo iw wlan0 set power_save off
    ```

## Start the Altair Web Terminal

1. Open the Altair Web Terminal.

    1. Open your web browser.
    1. Navigate to http://localhost:8081/terminal.html. The Web terminal page will look similar to the following image.

    ![The image shows the Altair web terminal](media/web_terminal.png)

1. From the Altair Web Terminal, press the <kbd>Enter</kbd> key to display the CPM command prompt.
