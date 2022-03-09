# Restart CP/M or Altair Basic

There are two reasons why you might want to restart the Altair operating system.

1. It's possible that you will *crash* the Altair operating system if hack or corrupt memory addresses in RAM. You might corrupt memory programming in Assembly or with the virtual front panel.
1. You may also want to boot Altair BASIC and try the original BASIC that Bill Gates and Paul Allan wrote.

You'll be glad to know it's very easy to clear the Altair memory and reload the operating system.

## Boot CP/M

1. From the web terminal, select **Ctrl+M** to enter the CPU monitor.
1. Type **cpm**, followed by <kbd>Enter</kbd> to boot CP/M.

## Boot Altair BASIC

By default the Altair emulator loads CP/M on startup. To load Altair BASIC, follow these instructions.

1. From the web terminal, select **Ctrl+M** to enter the CPU monitor.
1. Type **ab**, followed by <kbd>Enter</kbd> to boot Altair BASIC.
1. You will be prompted for the following information:

    * **MEMORY SIZE?**: Select the Enter key to accept the default.
    * **TERMINAL  WIDTH?**: Select the Enter key to accept the default.
    * **WANT SIN-COS-TAN-ATN?**: Enter `Y` or `N`.

    Altair BASIC responds with the amount of memory and version information.

For more information about Altair BASIC, see the [Altair BASIC reference manual](https://github.com/AzureSphereCloudEnabledAltair8800/Altair8800.manuals/blob/master/MITS_Altair8800Basic4.1Reference_April1977.pdf).

