# Altair emulator web terminal

The Altair web terminal is a remote terminal command prompt for the Altair emulator. The web terminal is hosted in your web browser and connects to the Altair emulator running on your computer.

To connect to the Altair emulator, enter the IP address or hostname of the computer or device running the Altair emulator. If you are running the Altair emulator on your local computer then connect to *localhost*. Then select **Connect**.

![The following image is of the web terminal command prompt](media/web_terminal.png)

When connected, the [CP/M](#introduction-to-cpm) operating system is started. When you press the Enter key, the CP/M **A>** command prompt will be displayed, CP/M is ready for your first command. For information on rebooting CP/M or loading Altair Basic, refer to [rebooting the Altair](10-Rebooting-the-Altair).

![The following image is of the web terminal command prompt](media/web_terminal_connected.png)

## Introduction to CP/M

For more information about CP/M, see the [CP/M Wikipedia article](https://en.wikipedia.org/wiki/CP/M?azure-portal=true) and [CP/M Frequently Asked Questions](http://www.gaby.de/faq.htm).

CP/M originally stood for Control Program/Monitor. Later, CP/M became known as Control Program for Microcomputers. It was a mass-market operating system created in 1974 for Intel 8080/85-based microcomputers by Gary Kildall of Digital Research, Inc.

The first version was single-tasking on 8-bit processors with support for up to 64 kilobytes of memory. Later versions of CP/M added multiple-user variations and were migrated to 16-bit processors.

## Digital Research CP/M Operating System Manual

You will find a wealth of information about CP/M, including compilers, assemblers, debuggers and more in the [Digital Research CP/M Operating System Manual](http://www.gaby.de/cpm/manuals/archive/cpm22htm/)

## Programming the Altair emulator

From CP/M, you can program the Altair emulator using Microsoft BASIC, BD Software C, the Intel Assembler and Linker, and the Microsoft MACRO-80 Assembler.

## Get started with CP/M

For more information about CP/M, see the [CP/M reference manual](http://www.cpm.z80.de/manuals/cpm22-m.pdf?azure-portal=true).

Here are some CP/M commands to get you started:

- Changing drives. The Altair emulator mounts two drives, drive A: and drive B:. To change drives, from the Altair CP/M command prompt in the Web Terminal, type the drive name, then press the Enter key.

    ```cpm
    a:

    b:
    ```

- Display a directory listing.

    ```cpm
    dir

    dir *.BAS

    ls
    ```

- Erase a file.

    ```cpm
    era *.txt
    ```

- Copy Microsoft BASIC `mbasic.com` from drive A to drive B.

    ```cpm
    pip b:=a:mbasic.com
    ```

- List the contents of a file.

    ```cpm
    type hw.c
    ```

- Rename a file.

    ```cpm
    ren hello.c=hw.c
    ```
