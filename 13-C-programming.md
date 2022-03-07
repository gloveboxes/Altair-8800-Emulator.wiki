# In this exercise, you'll learn how to start programming with BD Software C

The following text is an exert from the [BDS C wikipedia](https://en.wikipedia.org/wiki/BDS_C) article.

*BDS C (or the BD Software C Compiler) is a compiler for a sizeable subset of the C programming language, that ran on and generated code for the Intel 8080 and Zilog Z80 processors. It was the first C compiler for CP/M.[1] It was written by Leor Zolman[2] and first released in 1979 when he was 20 years old. "BDS" stands for "Brain Damage Software."[citation needed]*

*BDS C was popular and influential among CP/M users and developers. It ran much faster than other Z80-hosted compilers. It was possible to run BDS C on single-floppy machines with as little as 30K of RAM in comparison to most other commercial compilers which required many passes and the writing of intermediate files to disk.*

## BDS C User's Guide

Refer to the [BDS C User's Guide](https://github.com/AzureSphereCloudEnabledAltair8800/Altair8800.manuals/blob/master/BDS_C_Compiler.pdf) for more about the language and it's implementation.

## Compile C applications

The CP/M disk image includes a simple *HW.C* (Hello, world) application. Like the COUNT.BAS application, the *HW.C* application uses Intel 8080 input and output port instructions. BDS C language has support for Intel 8080 CPU input and output ports instructions. The *HW.C* application sets a sleep period using output port 30, and then waits on input port 30 for the delay period to expire. For more information on about Intel 8080 IO port mappings, refer to [Intel 8080 input and output ports](https://github.com/gloveboxes/Altair8800.Emulator.UN-X/wiki#intel-8080-input-and-output-ports).

Follow these steps to edit, compile, and link the *HW.C* file:

1. List the *hw.c* file

    ```cpm
    type hw.c
    ```

    ```c
    main()
    {
      unsigned c, l;

      printf("Hello from the Altair 8800 emulator running on the Azure Sphere\n");

      for (l = 0; l < 65535; l++){
        for (c = 0; c < 65535; c++){

          outp(30,1);      /* Enable delay for 1 second */
          while(inp(30));  /* Wait for delay to expire */

          printf("l:%u, c:%u\n", l, c);
        }
      }
    }
    ```

1. Edit the *hw.c* file

    The following steps use the Word-Master text editor to edit a file. Refer to [Get started with the Word-Master text editor](#get-started-with-the-Word-Master-text-editor) for more information on using Word-Master. It is recommended to edit files with Visual Studio Code and the copy the file to the Altair filesystem using the CP/M copyx command.

    1. Edit the *hw.c* file with Word-Master:

        ```bash
        wm hw.c
        ```

    1. Switch the web terminal to character input mode by selecting **Ctrl+L**.

    1. Make your changes to the *hw.c* file.

    1. Save your updates to the *hw.c* file:

        1. Select the **Esc** key.
        1. Select **E** to exit. Your file changes are saved to disk.

    1. Switch the web terminal to line input mode by selecting **Ctrl+L**.

1. Compile the *hw.c* file:

    ```bash
    cc hw
    ```

1. Link the *hw* application:

    ```bash
    clink hw
    ```

1. Run the *hw* application:

    ```bash
    hw
    ```

1. Stop the *hw* application by selecting **Ctrl+C**.

## The CopyX C application

The COPYX.C application was initially written using the Word-Master text editor. When it was running sufficiently well, the application was further refined using Visual Studio Code, and then CopyX was used to copy the update COPYX.C file back to the Altair emulator filesystem.

Like the the HW.C application, the CopyX application uses Intel 8080 IO Port instructions to copy a file from your computers filesystem to the Altair's filesystem. The Intel 8080 output port 33 is used to set the file name to be copied, input port 33 is used to copy the file, byte by byte, to the Altair filesystem.

```c
#include <stdio.h>

FILE *fp_output;

main(argc, argv) char **argv;
{
    if (argc != 2) {
        printf("Usage: copyx filename\n");
        exit();
    }

    int filename_len;
    filename_len = strlen(argv[1]);

    /* Filename length max 8 + . + 3 char extension FILENAME.TXT */
    if (filename_len > 12) {
        printf("Invalid filename. Too long!\n");
        exit();
    }

    if ((fp_output = fopen(argv[1], "w")) == NULL) {
        printf("Failed to open %s\n", argv[1]);
        exit();
    }

    /* Sets the filename to be copied with i8080 port 33 */
    set_filename(argv[1], filename_len);

    /* copies file byte stream from i8080 port 33 */
    copy_file();

    fclose(fp_output);
}

/* Sets the filename to be copied with i8080 port 33 */
int set_filename(filename, len)
char *filename; int len;
{
    int c;
    for (c = 0; c < len; c++) {
        outp(33, filename[c]);
    }
    outp(33, 0);
}

/* copies file byte stream from i8080 port 33 */
void copy_file()
{
    char ch;
    while ((ch = inp(33)) != 0) {
        fputc(ch, fp_output);
    }
}
```

## Get started with the Word-Master text editor

It is recommended to use Visual Studio Code and the CP/M **copyx** program to edit files then copy to the Altair filesystem. But for real retrocomputing diehards, the CP/M disk image includes the Word-Master text editor. To use Word-Master, you must switch the web terminal to character input mode. In character input mode, the web terminal sends each character that you type as an MQTT message to the Altair emulator.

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
