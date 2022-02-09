# Run the Altair emulator

## Docker

```bash build the Altair8800 image
docker build --pull --rm -f "Docker/dockerfile" -t altair8800:latest "Docker"
```

### Run the Docker Altair8800 container

```bash
docker run -d  -p 8081:8081 -p 8080:8080 --name altair8800  altair8800:latest
```

## Open Web Terminal

You will connect to the Altair emulator using the Web Terminal.

1. Open your web brower
1. Navigate to http://localhost:8081/app.html

## Run the Altair emulator from Visual Studio Code

### Install Visual Studio Code

1. Install [Visual Studio Code](https://code.visualstudio.com&azure-portal=true).

You need to pass the IoT Central and derived device key to your application.

1. Open a Terminal command prompt.
    If you are using Windows Subsystem for Linux then open a WSL command prompt.
1. Go to the *Altair8800Linux/AltairHL_emulator* folder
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

    **"args": ["-s", "<YOUR_SCOPE_ID>", "-d", "<YOUR_DEVICE_ID>", "-k", "<YOUR_DERIVED_DEVICE_KEY>"],**

1. Save the launch.json file.
1. Select the **Clang** Kit.
1. Press <kbd>F5</kbd> to compile and launch the Altair emulator.

## Run the Altair emulator from the command line

### Build the Altair 8800 emulator

Test that you can build the Altair 8800 project.

1. From a terminal window, go to the *Altair8800* folder that you cloned to your computer.
1. Run the following commands to compile the Altair project:

    ```bash
    cd AltairHL_emulator && \
    mkdir -p build && \
    cmake -B build && \
    cmake --build build --config release --target all
    ```

1. Check the build completion message to confirm a successful build. The build completion message will be similar to `[100%] Built target serializer`. If the build process fails, check that you installed all the required packages.

### Start the Altair emulator from the command line

```bash
./build/Altair_emulator -s "<YOUR_SCOPE_ID>" -d "<YOUR_DEVICE_ID>" -k "<YOUR_DERIVED_DEVICE_KEY>" -o "<YOUR_OPEN_WEATHER_MAP_API_KEY>"
```

You can also run the Altair emulator as a background with the following command.

```bash
nohup ./build/Altair_emulator -s "<YOUR_SCOPE_ID>" -d "<YOUR_DEVICE_ID>" -k "<YOUR_DERIVED_DEVICE_KEY>" -o "<YOUR_OPEN_WEATHER_MAP_API_KEY>" &
```

## Start exploring the Altair emulator

1. Switch back to your web browser and you will see the Altair emulator has started.

    ![](media/web_terminal.png)
