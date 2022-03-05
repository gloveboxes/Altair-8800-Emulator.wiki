# Altair Emulator Web Terminal

The Altair web terminal is a remote terminal command prompt for the Altair Emulator. The web terminal is hosted in your web browser connects to the Altair emulator running on your computer. You can also connect to the emulator running on another computer on your network.

When you start the Altair emulator, by default the [CP/M operating system](#introduction-to-cpm) is loaded. When you press the Enter key the CP/M A> command prompt will be displayed, CP/M is ready for your first command.

The following image is of the web terminal command prompt.

![](media/web-terminal.png)

## Introduction to CP/M

For more information about CP/M, see the [CP/M Wikipedia article](https://en.wikipedia.org/wiki/CP/M?azure-portal=true).

CP/M originally stood for Control Program/Monitor. Later, CP/M became known as Control Program for Microcomputers. It was a mass-market operating system created in 1974 for Intel 8080/85-based microcomputers by Gary Kildall of Digital Research, Inc.

The first version was single-tasking on 8-bit processors with support for up to 64 kilobytes of memory. Later versions of CP/M added multiple-user variations and were migrated to 16-bit processors.

## Get started with CP/M

For more information about CP/M, see the [CP/M reference manual](http://www.cpm.z80.de/manuals/cpm22-m.pdf?azure-portal=true).

Here are some CP/M commands to get you started:

- Changing drives. The Altair emulator mounts two drives, drive A: and drive B:. To change drives, from the Altair CP/M command prompt, type the drive name, then press the Enter key.

    ```cpm
    a:
    ```

    or

    ```cpm
    b:
    ```

- Display a directory listing:

    ```cpm
    dir
    ```

- Erase a file:

    ```cpm
    era *.txt
    ```

- Copy Microsoft BASIC `mbasic.com` from drive A to drive B:

    ```cpm
    pip b:=a:mbasic.com
    ```

- List the contents of a file:

    ```cpm
    type hw.c
    ```

- Rename a file:

    ```cpm
    ren hello.c=hw.c
    ```

## How does the web terminal work

For the more technically minded, the Altair emulator connects to an MQTT broker and redirects terminal input and output messages over [MQTT](https://en.wikipedia.org/wiki/MQTT?azure-portal=true). The Web terminal connects to the same MQTT broker and listens for or sends messages to and from the Altair emulator. The concept is very similar to starting an SSH session on a remote computer system.

The web terminal is an HTML/CSS/JavaScript application built on the [MQTT](https://www.eclipse.org/paho/index.php?page=clients/js/index.php&azure-portal=true) and [Xterm](https://xtermjs.org?azure-portal=true) JavaScript libraries.

![Altair emulator architecture](media/Altair_8800_Web_Terminal.png)
