# Altair Emulator Web Terminal

The Altair emulator connects to an MQTT broker and redirects standard input and output messages over [MQTT](https://en.wikipedia.org/wiki/MQTT?azure-portal=true). The Web terminal application connects to the MQTT broker and listens for messages from the Altair emulator.

The web terminal is an HTML/CSS/JavaScript application built on the [MQTT](https://www.eclipse.org/paho/index.php?page=clients/js/index.php&azure-portal=true) and [Xterm](https://xtermjs.org?azure-portal=true) JavaScript libraries.

![Altair emulator architecture](media/Altair_8800_Web_Terminal.png)

The following list outlines the steps that you'll follow in the next exercise to deploy your own private (and free) MQTT broker:

1. Configure the Mosquitto MQTT broker.
1. Start the Mosquitto broker with the new configuration.
1. Start the Web Terminal HTTP server.
 