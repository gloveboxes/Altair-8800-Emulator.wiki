# Altair BASIC programming

Altair BASIC was the first high-level programing language for the Altair 8800. For more information about Altair BASIC, see the [Altair BASIC reference manual](https://github.com/AzureSphereCloudEnabledAltair8800/Altair8800.manuals/blob/master/MITS_Altair8800Basic4.1Reference_April1977.pdf).

By default Altair emulator boots CP/M. CP/M is more flexible and you can save files. Warning, you can't save files from Altair BASIC.

## Boot Altair BASIC

To load Altair BASIC, follow these instructions.

1. From the web terminal, select **Ctrl+M** to enter the CPU monitor.
1. Type **ab**, followed by <kbd>Enter</kbd> to boot Altair BASIC.
1. You will be prompted for the following information:

    * **MEMORY SIZE?**: Select the Enter key to accept the default.
    * **TERMINAL  WIDTH?**: Select the Enter key to accept the default.
    * **WANT SIN-COS-TAN-ATN?**: Enter `Y` or `N`.

    Altair BASIC responds with the amount of memory and version information.

## Write and run a Altair BASIC app

1. From the web terminal, enter the following code to create an Altair BASIC application:

   ```basic
   10 for i = 1 to 1000
   20 print i
   30 next i
   ```

1. Run the program by entering the following command:

   ```basic
   run
   ```

   Your program counts to 1,000.

## Learn useful commands

As you work with Altair BASIC, you'll likely use these commands often:

* `list`
* `new`
* `load`

Also remember that you can use the **Ctrl+C** keyboard shortcut to stop a program.

## Load and run an application

There are several preloaded Altair BASIC applications:

* *STARTREK.BAS*
* *TICTACTOE.BAS*
* *SIMPLE.BAS*
* *LOOPY.BAS*
* *COUNT.BAS*

To load and run one of them:

1. Enter `loadx` followed by the application name in quotation marks. For example, for the Tic-Tac-Toe application, enter the following command:

   ```basic
   loadx "TICTACTOE.BAS"
   ```

1. Run the application by using the following command:

   ```text
   run
   ```

1. The application starts, and you're prompted to go first:

   ```basic
   *** WELCOME TO TIC-TAC-TOE ***
   > YOU ARE X's <
   DO YOU WANT TO GO FIRST?
   ```
