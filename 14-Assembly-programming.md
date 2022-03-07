# In this exercise, you'll learn how to start programming with Intel 8080 Assembler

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

