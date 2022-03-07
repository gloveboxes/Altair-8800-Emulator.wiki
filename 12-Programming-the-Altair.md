# In this exercise, you'll learn how to start programming the Altair emulator

## Connect to the web terminal

1. Switch back to the web terminal in your web browser.
1. The Altair emulator might have started running before you connected to the web terminal. If so, press the <kbd>Enter</kbd> key and the CP/M `>` prompt will appear in the web terminal.

## Get started with Microsoft BASIC-80

For more information on Microsoft BASIC, see the [Microsoft BASIC-80 reference manual](https://github.com/AzureSphereCloudEnabledAltair8800/Altair8800.manuals/blob/master/Microsoft_BASIC-80.pdf?azure-portal=true).

Microsoft BASIC-80 is included on drive A.

1. To start Microsoft BASIC, from the CP/M command prompt, enter:

    ```bash
    mbasic B:TEST.BAS
    ```

    - After Microsoft BASIC starts, it opens or creates a file called *TEST.BAS* on drive B.
    - Name all files using **CAPITAL LETTERS**.

1. Enter your first program:

    ```basic
    10 for i = 1 to 1000
    20 print i
    30 next i
    ```

1. Run your program

    ```basic
    run
    ```

1. Stop the program by selecting **Ctrl+C**.

1. Save your program to disk:

    ```basic
    save "B:TEST.BAS"
    ```

1. Load your program from disk:

    ```basic
    load "B:TEST.BAS"
    ```

1. Quit BASIC:

    ```basic
    system
    ```

You can learn more about BASIC from the following BASIC applications included with the Altair emulator:

- **WEATHER.BAS** reads weather and pollution data from Open Weather Map and Air Visual, adds random [jitter](https://en.wikipedia.org/wiki/Jitter) to the temperature data at random intervals. The jittered temperature is used for anomaly detection. The weather and pollution data is then streamed to Azure IoT Central at regular intervals.
- **JSON.BAS** reads weather and pollution data and then publishes JSON data to Azure IoT Central.
- **COUNT.BAS** demonstrates how to using the Intel 8080 IO Port 30 to sleep or delay an application for a specific period.
- **DISKRW.BAS** is a test application that opens and repeatedly reads and writes a text file.
- **STARTREK.BAS** is a game.
- **TICTAK.BAS:** A simple game of naughts and crosses.
- **LOOPY.BAS** is a test application that generates a lot of messages.

## Use Intel 8080 input and output ports

The BASIC language has support for Intel 8080 CPU input and output ports instructions. The COUNT.BAS application sets a sleep period using output port 30, and then waits on input port 30 for the delay period to expire.

The following BASIC program is a listing of *COUNT.BAS*:

```basic
100 SLEEP% = 1
200 FOR I = 0 TO 999
300 FOR J = 0 TO 999999!
400 PRINT "Loop: ";I;" Counter: ";J
500 GOSUB 900
600 NEXT J
700 NEXT I
800 END

900 REM SLEEP SUBROUTINE
1000 OUT 30, SLEEP%
1100 WAIT 30, 1, 1
1200 RETURN
```



### Run the IOT.BAS application

1. To start Microsoft BASIC, from the CP/M command prompt, enter:

    ```cpm
    mbasic A:IOT.BAS
    ```

    After Microsoft BASIC starts, it opens the *IOT.BAS* application.

1. Run the application:

    ```basic
    run
    ```

When you run this application, temperature and pressure data is published to Azure IoT Central. You can view the data in the Azure IoT Central web portal, under the **Environment** tab for your device.

> [!div class="mx-imgBorder"]
> ![Screenshot that shows an I o T Central chart.](media/iot-central-environment-chart.png)

### Extend the IOT.BAS app

Make the *IOT.BAS* application read the temperature and pressure every five seconds. When the temperature and pressure are read, the data is sent to Azure IoT Central and plotted on the **Environment** chart.

1. To pause the app for approximately 5 seconds, add a loop:

   ```basic
   250 FOR J = 0 TO 30000: NEXT J
   ```

1. Save your changes by using the BASIC `save` command:

   ```basic
   save "B:IOT.BAS"
   ```

## Get started with the Word-Master text editor

The CP/M disk image includes the Word-Master text editor. To use Word-Master, you must switch the web terminal to character input mode. In character input mode, the web terminal sends each character that you type as an MQTT message to the Altair emulator.

To switch between line input mode and character input mode, select **Ctrl+L**. When you're finished with Word-Master, switch back to line input mode. Web terminal communications over MQTT in line input mode are more efficient.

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

## Compile assembler applications

The CP/M disk image includes a demo assembler application. Follow these steps to edit, assemble, and load the demo file:

1. Copy the demo app (*demo.asm*) to drive B by using the `pip` command:

    ```bash
    pip b:=a:demo.asm
    ```

1. Edit the *demo.asm* file with Word-Master. From the CP/M command prompt, enter:

    ```bash
    a:wm b:demo.asm
    ```

1. Switch the web terminal to character input mode by selecting **Ctrl+L**.

1. Make your changes to the *demo.asm* file.

1. Save your updates to the *demo.asm* file:

    1. Select the **Esc** key.
    1. Select **E** to exit. Your file changes are saved to disk.

1. Switch the web terminal to line input mode by selecting **Ctrl+L**.

1. Assemble the *demo.asm* file:

    ```bash
    a:asm b:demo
    ```

1. Load and link the assembled code:

    ```bash
    a:load b:demo
    ```

1. Run the demo application:

    ```bash
    b:demo
    ```

## Compile C applications

The CP/M disk image includes a simple C application. Follow these steps to edit, compile, and link the *hw.c* (helloworld) file:

1. Copy the *hw.c* source code to read/write drive B by using the `pip` command:

    ```bash
    pip b:=a:hw.c
    ```

1. Edit the *hw.c* file with Word-Master:

    ```bash
    a:wm b:hw.c
    ```

1. Switch the web terminal to character input mode by selecting **Ctrl+L**.

1. Make your changes to the *hw.c* file.

1. Save your updates to the *hw.c* file:

    1. Select the **Esc** key.
    1. Select **E** to exit. Your file changes are saved to disk. 

1. Switch the web terminal to line input mode by selecting **Ctrl+L**.

1. Compile the *hw.c* file:

    ```bash
    a:cc hw
    ```

1. Link the *hw* application:

    ```bash
    a:clink hw
    ```

1. Run the *hw* application:

    ```bash
    b:hw
    ```

1. Stop the *hw* application from running by selecting **Ctrl+C**.
