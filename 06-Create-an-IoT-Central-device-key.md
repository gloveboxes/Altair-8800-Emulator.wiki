# Azure IoT Hub and IoT Central configuration

Connect the Altair emulator to IoT Central.

## Install the Azure CLI tools

Follow the [How to install the Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli) guide.

The IoT extension for the Azure CLI provides the compute-device-key command for generating derived device keys. This command can be used from Windows-based, Linux systems, and macOS systems from PowerShell or a Bash shell with the [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli) tools installed.

## Create an IoT Central application

Follow the [Create an IoT Central application](https://docs.microsoft.com/en-us/azure/iot-central/core/howto-create-iot-central-application) guide.

## Create an IoT Central enrollment group

1. Select **Administration** from the sidebar menu.
1. Select **Device connection**.
1. Select **+New** to create a new enrollment group.
1. Name your group **altair-emulator**.
1. Select **Shared access signature** attestation type.
1. Select **Save**
1. While on this page, copy the **ID scope** of your Azure IoT Central application somewhere safe. You will need the *ID scope** when you start the Altair emulator.

## Create a device key

1. Open a Terminal window on your computer and run the [compute-device-key](https://docs.microsoft.com/en-us/cli/azure/iot/central/device?view=azure-cli-latest#az-iot-central-device-compute-device-key) command to generate a device derived key. Notes.
    - You will likely be prompted to insrall the azure-iot extension. Select **Y**, and press <kbd>Enter</kbd>..
    - The primary key is the primary key generated your newly created enrollment group.
    - The device id name is any arbitary/sensible name.

    ```bash
    az iot central device compute-device-key --pk {primaryKey} --device-id {deviceid}
    ```

1. Cope the **Device ID**, and the **Derived key** somewhere safe as you will need this data when you start the Altair emulator.
