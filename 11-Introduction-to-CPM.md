# In this unit, you'll learn background information about programming the Altair emulator from CP/M.

When you start the Altair emulator, it runs CP/M by default. From CP/M, you can program the Altair emulator by using Microsoft BASIC, BD Software C, the Intel Assembler and Linker, and the Microsoft MACRO-80 Assembler.

> You can change the boot order so that the Altair emulator starts by running Altair BASIC. You set the boot order from the **Boot Config** section in the *CMakeList.txt* file and then rebuild the Docker image or native desktop Altair emulator application. Refer to [Compiling the Altair emulator](./200-Compiling-the-Altair-emulator.md)

## Introduction to CP/M

For more information about CP/M, see the [CP/M Wikipedia article](https://en.wikipedia.org/wiki/CP/M?azure-portal=true).

CP/M originally stood for Control Program/Monitor. Later, CP/M became known as Control Program for Microcomputers. It was a mass-market operating system created in 1974 for Intel 8080/85-based microcomputers by Gary Kildall of Digital Research, Inc.

The first version was single-tasking on 8-bit processors with support for up to 64 kilobytes of memory. Later versions of CP/M added multiple-user variations and were migrated to 16-bit processors.

## Programming the Altair emulator

From CP/M, you can write MBASIC (Microsoft BASIC), C, and assembler applications, you can edit with the WordStar text editor. The easiest way to edit files is using Visual Studio and copy the file to the Altair filesystem using the CP/M **copyx** command.

## Get started with CP/M

For more information about CP/M, see the [CP/M reference manual](http://www.cpm.z80.de/manuals/cpm22-m.pdf?azure-portal=true).

Here are some basic CP/M commands to get you started:

- Changing drives. The Altair emulator mounts two drives, drive A: and drive B:. To change drives, from the Altair CP/M command prompt, type the drive name, then press the Enter key.

    ```cpm
    a:

    b:
    ```

- Directory listings:

    ```cpm
    dir

    dir *.BAS

    ls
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
