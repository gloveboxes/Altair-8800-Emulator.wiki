# Edit files

The Altair emulator includes the [MicroPro Word-Master](https://wiki.polaire.nl/lib/exe/fetch.php?media=micropro_wordmaster.pdf) text editor for editing documents and source code. Word-Master was advanced for its day, but by today's standards, not the most user-friendly. It's easier to edit files including Assembly, C, and BASIC code on your computer using [Visual Studio Code](https://code.visualstudio.com/), and then copy the file to the Altair filesystem using the CP/M CopyX program. For more information about the CopyX app, refer to [Copying files to the Altair emulator](#copying-files-to-the-altair-emulator).


## Copying files to the Altair emulator

1. Create a file in the ~/CopyX folder and save the file. The filename **MUST** be all **CAPITAL LETTERS**. The Altair CP/M filesystem uses all CAPITAL LETTERS for filenames. If you don't name the file with capital letters the file will not be found or copied to the Altair filesystem. The CP/M filesystem limits filenames to eight characters, followed by a three-character extension, for example, FILENAME.TXT.

1. From the Altair web terminal command prompt run the following CP/M command.

    ```cpm
    a:copyx YOUR_FILE_NAME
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

## The CopyX application

The COPYX.C application was initially written using the Word-Master text editor. When it was working sufficiently well, the application was further refined using Visual Studio Code. CopyX was used to copy the update COPYX.C file back to the Altair emulator filesystem where it was compiled, linked, and tested.

Like the HW.C application, the CopyX application uses Intel 8080 IO Port instructions to copy a file from the filesystem of your computer to the Altair's filesystem. The Intel 8080 output port 33 is used to set the filename to be copied, input port 33 is used to copy the file, byte by byte, to the Altair filesystem.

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
