# In this exercise, you'll learn how to start programming with C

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


## Get started with the Word-Master text editor

It is recommended to use Visual Studio Code and the CP/M **copyx** program to edit files, but for the real retrocomputing diehards, the CP/M disk image includes the Word-Master text editor. To use Word-Master, you must switch the web terminal to character input mode. In character input mode, the web terminal sends each character that you type as an MQTT message to the Altair emulator.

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