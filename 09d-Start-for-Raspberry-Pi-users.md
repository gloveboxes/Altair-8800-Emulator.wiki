# Start for Raspberry Pi users

## Enable Raspbrry Pi Sense HAT

## Run the Altair emulator from the command line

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
