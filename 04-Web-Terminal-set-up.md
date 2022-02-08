# Altair Web Terminal set up

In this unit, you'll configure the Mosquitto MQTT broker and start the Altair Web Terminal HTTP server.

## Load the Mosquitto MQTT broker configuration

Load the Mosquitto configuration file. The configuration file defines the ports and protocols the Mosquitto MQTT broker will use.

## Windows Subsystem for Linux users

1. Open an WSL Ubuntu Terminal window.
1. Go to the *Altair8800Linux* folder that you cloned to your computer.
1. Run the following command to load the Mosquitto configuration file.

    ```bash
    sudo cp Services/altair.conf /etc/mosquitto/conf.d/altair.conf
    ```

1. Start the Mosquitto MQTT broker from a terminal window by running the following command.

    ```bash
    sudo mosquitto -c /etc/mosquitto/mosquitto.conf &
    ```

## Linux desktop and Raspberry Pi users

1. From a terminal window, go to the *Altair8800Linux* folder that you cloned to your computer.
1. Run the following command to load the Mosquitto configuration file.

    ```bash
    sudo cp Services/altair.conf /etc/mosquitto/conf.d/altair.conf
    ```

1. Restart the Mosquitto MQTT broker from a terminal window by running the following command.

    ```bash
    sudo systemctl restart mosquitto.service
    ```

## macOS users

From a terminal window, go to the *Altair8800Linux* folder that you cloned to your computer.

### macOS on Intel computers

Run the following command to load the Mosquitto configuration file.

```bash
sudo cat Services/altair.conf >> /usr/local/etc/mosquitto/mosquitto.conf
```

### macOS on Apple Silicon computers

Run the following command to load the Mosquitto configuration file.

```bash
sudo cat Services/altair.conf >> /opt/homebrew/etc/mosquitto/mosquitto.conf
```

### Start Mosquitto MQTT broker on macOS

From a Terminal window, run the following command to restart the Mosquitto MQTT broker.

```bash
brew services restart mosquitto
```

## Start the Altair Web Terminal HTTP server

On Linux, macOS, and Windows Subsystem for Linux, run the following commands:

1. From a terminal window, go to the *Altair8800Linux* folder that you cloned to your computer.
1. Run the following command to start the Altair Web Terminal HTTP server.

    ```bash
    cd Terminal && nohup python3 -m http.server 8081 &
    ```
