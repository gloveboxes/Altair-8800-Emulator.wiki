# Programming the Altair using the virtual front panel

The original Altair 8800 was programmed directly on the front panel. It was a painstaking, error-prone process to load and run a program. The Altair 8800 had a series of LEDs and switches for loading apps and determining the state of the machine.

![](media/altair-8800-smithsonian-museum.png)

<!-- :::image type="content" source="../media/altair-8800-smithsonian-museum.png" alt-text="Picture of the Altair 8800." border = "false"::: -->
[Altair 8800 image attribution - Smithsonian Museum](https://commons.wikimedia.org/wiki/File:Altair_8800,_Smithsonian_Museum.jpg)

Programming the Altair emulator by using the front panel and Intel opcodes is a great way for you to understand how computers work.

## Raspberry Pi Sense HAT LED Panel

Programming the Altair emulator with the virtual front panel is best experienced running the Altair emulator on a Raspberry Pi with a Pi Sense HAT attached.

## Virtual front panel

To access the virtual front panel, you must be connected to the Altair emulator via the web terminal.

> [!NOTE]
> In the following procedure, you're directly setting memory addresses. You'll likely overwrite something important and crash the Altair emulator. If this happens, restart the Altair emulator and experiment again.

1. From the web terminal, select **Ctrl+M** to enter the CPU monitor.
1. You can enter binary strings to represent the switches on a real Altair front panel. For example, if you type **0000000011110000** and then select the **Enter** key, you set 12 switches off and 4 switches on.

   The following steps use these Altair control commands:
    * **e** = EXAMINE
    * **en** = EXAMINE NEXT
    * **d** = DEPOSIT
    * **dn** = DEPOSIT NEXT
    * **s** = SINGLE STEP
1. If you want to load the 3-byte [Intel 8080 Jmp](https://github.com/AzureSphereCloudEnabledAltair8800/Altair8800.manuals/blob/master/8080asm.pdf?azure-portal=true) at address 0x0100, use the following commands (type them and then select **Enter**):
    1. Enter **100000000** (0x0100).
    1. Enter **e** to set the CPU current instruction pointer to address 0x0100.
    1. Enter **11000011**, the Intel 8080 opcode for Jmp.
    1. Enter **d** to deposit the instruction at address 0x0000.
    1. Enter **0** to set the **low** order address for the Jmp instruction.
    1. Enter **dn** to increment the CPU instruction pointer to the next address location and deposit the high-order byte of the Jmp instruction.
    1. Enter **dn** again to increment the CPU instruction pointer to the next address location and deposit the high-order byte of the Jmp instruction.

1. To execute the instructions that you entered:
    1. Enter **100000000** (0x0100).
    1. Enter **e** to set the CPU instruction pointer to address 0x0100.
    1. Enter **s** to SINGLE STEP the CPU.
    1. Enter **s** again to SINGLE STEP the CPU. The CPU address is now s0x0000 after execution of the jump to address 0x0000.

        ```text
        Single step: Address bus: 00000000 00000000 (0x0000), Data bus 11000011 (0xc3), JMP adr          (3 byte instruction)
        ```

1. To exit the CPU monitor, select **Ctrl+M**.
