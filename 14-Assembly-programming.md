# In this exercise, you'll learn how to start programming with the Intel 8080 Assembler

The following text is an exert from the [Assembly language](https://en.wikipedia.org/wiki/Assembly_language) article.

*In computer programming, assembly language (or assembler language), sometimes abbreviated asm, is any low-level programming language in which there is a very strong correspondence between the instructions in the language and the architecture's machine code instructions. Assembly language usually has one statement per machine instruction (1:1), but constants, comments, assembler directives, symbolic labels of, e.g., memory locations, registers, and macros are generally also supported.*

## Intel 8080 Assembly Language Programming Manual

For more information, refer to:

- [Intel 8080 Assembly Language Programming Manual](https://github.com/AzureSphereCloudEnabledAltair8800/Altair8800.manuals/blob/master/8080asm.pdf)
- [CP/M Assembler](http://www.gaby.de/cpm/manuals/archive/cpm22htm/ch3.htm)
- [CP/M Dynamic Debugging Tool](http://www.gaby.de/cpm/manuals/archive/cpm22htm/ch4.htm)
- [CP/M 2 System Interface](http://www.gaby.de/cpm/manuals/archive/cpm22htm/ch5.htm)

## Assemble assembly applications

The CP/M disk image includes two demo assembly applications, **DEMO.ASM** and **SLEEP.ASM**. Follow these steps to edit, assemble, and load the demo file:

### The DEMO.ASM example

1. List the *DEMO.ASM* file

    ```cpm
    type sleep.asm
    ```

    ```asm
            ORG     0100H           ; CP/M base of TPA (transient program area)
            OUT     30
            MVI     C,09H           ; Print string function
            LXI     D,MESSAGE       ; Point
            CALL    0005H           ; Call bdos
            RET                     ; To cp/m
    MESSAGE:DB      0DH,0AH,'Hello, World!',0DH,0AH,'$'
            END
    ```

1. Assemble the *DEMO.ASM* file:

    ```cpm
    asm demo
    ```

1. Load and link the assembled code:

    ```cpm
    load demo
    ```

1. Run the demo application:

    ```cpm
    demo
    ```

## Edit the *DEMO.ASM* file with Word-Master

The following steps use the Word-Master text editor to edit a file. Refer to [Get started with the Word-Master text editor](#get-started-with-the-Word-Master-text-editor) for more information on using Word-Master. It's recommended to edit files with Visual Studio Code and then copy the file to the Altair filesystem using the CP/M copyx command.

1. Edit the *DEMO.ASM* file with Word-Master:

    ```cpm
    wm demo.asm
    ```

1. Switch the web terminal to character input mode by selecting **Ctrl+L**.

1. Edit the *demo.asm* file. For example, change *Hello, World!* text to your name.

1. Save your updates to the *demo.asm* file:

    1. Select the **Esc** key.
    1. Select **E** to exit. Your file changes are saved to disk.

1. Switch the web terminal to line input mode by selecting **Ctrl+L**.
1. Then assemble, load, and run the updated demo.asm application.

### The SLEEP.ASM example

The SLEEP.ASM example uses Intel 8080 input and output port instructions. The *SLEEP.ASM* application sets a sleep period of 2 seconds using output port 30, waits on input port 30 for the delay period to expire, and then publishes weather data to Azure IoT Central. For more information about Intel 8080 IO port mappings, refer to [Intel 8080 input and output ports](https://github.com/gloveboxes/Altair8800.Emulator.UN-X/wiki#intel-8080-input-and-output-ports).

1. List the *SLEEP.ASM* file

    ```cpm
    type sleep.asm
    ```

    ```asm
          ORG 0100H   ;CP/M base of TPA (transient program area)
          MVI C,09H   ;Print string function
          LXI D,MSG   ;Point to waiting message
          CALL 0005H  ;Call bdos
          MVI A,2     ;Move 2 to the accumulator to set a 2 second delay
          OUT 30      ;Start timer
    LOOP: IN 30       ;Get delay timer state into the accumulator
          CPI 00H     ;If accumulator equal to 0 then timer has expired
          JZ BACK     ;Jump on zero
          JMP LOOP
    BACK: MVI C,09H   ;Print string function
          LXI D,PUB   ;Point to publish message
          CALL 0005H  ;Call bdos
          MVI A,0H    ;Move zero to the accumulator
          OUT 32      ;Publish to Azure IoT Central
          MVI C,09H   ;Print string function
          LXI D,FINI  ;Point to Finished message
          CALL 0005H  ;Call Bdos
          RET
    MSG:  DB 'Sleeping 2 seconds$'
    FINI: DB 0DH,0AH,'Finished$'
    PUB:  DB 0DH,0AH,'Publishing to Azure IoT Central$' 
          END
    ```

1. Assemble the *SLEEP.ASM* file:

    ```bash
    asm sleep
    ```

1. Load and link the assembled code:

    ```bash
    load sleep
    ```

1. Run the demo application:

    ```bash
    sleep
    ```

## Get started with the Word-Master text editor

It is recommended to use Visual Studio Code and the CP/M **copyx** program to edit files then copy them to the Altair filesystem. But for real retrocomputing diehards, the CP/M disk image includes the Word-Master text editor. To use Word-Master, you must switch the web terminal to character input mode.

To switch between line input mode and character input mode, select **Ctrl+L**. When you're finished with Word-Master, switch back to line input mode. Line input mode is a more efficient way for the web terminal to communicate with the Altair emulator.

![Screenshot of Altair running the Word-Master text editor.](media/word-master-character-mode.png)

For more information, view the [Word-Master user's guide](https://github.com/AzureSphereCloudEnabledAltair8800/Altair8800.manuals/blob/master/Word-Master_Manual.pdf?azure-portal=true).

The following table lists the Ctrl characters that Word-Master uses. This list is sourced from the [Experiencing the Altair 8800](https://glasstty.com/?p=1235) blog.

```text
VIDEO MODE SUMMARY

^O   INSERTION ON/OFF           RUB  DELETE CHR LEFT
^S   CURSOR LEFT CHAR           ^G   DELETE CHR RIGHT
^D   CURSOR RIGHT CHAR          ^\   DELETE WORD LEFT
^A   CURSOR LEFT WORD           ^T   DELETE WORD RIGHT
^F   CURSOR RIGHT WORD          ^U   DELETE LINE LEFT
^Q   CURSOR RIGHT TAB           ^K   DELETE LINE RIGHT
^E   CURSOR UP LINE             ^Y   DELETE WHOLE LINE
^X   CURSOR DOWN LINE           ^I   PUT TAB IN FILE
^^   CURSOR TOP/BOT SCREEN      ^N   PUT CRLF IN FILE
^B   CURSOR RIGHT/LEFT LINE     ^@   DO NEXT CHR 4X
^W   FILE DOWN 1 LINE           ^P   NEXT CHR IN FILE
^Z   FILE UP 1 LINE             ^V   NEXT CHR(S) TO VIDEO
^R   FILE DOWN SCREEN           ESC  EXIT VIDEO MODE
^C   FILE UP SCREEN             ^J   DISPLAY THIS

```

In character input mode, the following keyboard mappings will improve your editing experience:

```text
Keyboard key            Word-Master Ctrl Sequence
----------------------------------------------
Insert                  ^O   INSERTION ON/OFF
Delete                  ^G   DELETE CHR RIGHT
Cursor Left             ^S   CURSOR LEFT CHAR
Cursor Right            ^D   CURSOR RIGHT CHAR
Cursor Up               ^E   CURSOR UP LINE
Cursor Down             ^X   CURSOR DOWN LINE
```
