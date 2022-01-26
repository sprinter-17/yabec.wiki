# YABEC (yet another Ben Eater computer)

This repository contains all the code associated with my Ben Eater inspired 8 bit breadboard computer YABEC. The design roughly follows Ben's videos on YouTube with a fairly significant number of changes and enhancements listed below. My completely arbitrary goal was to have a computer sophisticated enough to run a program that can generate all single byte prime numbers relatively efficiently.

The main ways that this computer differs from Ben's are:
* Memory addresses are 8 bits rather than 4; commands that require an address (or immediate value) are 2 bytes long
* There are 2 addressable memory pages: program memory and store memory (roughly ROM and RAM). Progam memory is only writable when the computer is in programming mode.
* The microinstructions are 8 bit control words that are decoded into many control signals so that only 1 EEPROM is required
* The ALU includes many additional operations: and, nand, or, nor, not, shift left and right, rotate left and right
* It has 3 flags: zero, negative and carry
* There are conditional skip to next command microinstructions that support complex branch operations
* It has a stack pointer, allowing subroutine call, return, push and pop commands
* The bus includes channels for reset and clock to simplify distribution of those signals
* There is an integrated Arduino for programming, unit testing and debugging. The Arduino can request the computer enter programming mode when the reset button is pressed. In programming mode the arduino controls the clock, can access the bus and can send instructions directly to the decode logic. It also has pins connected to flag registers and other modules for unit testing
* It uses a compiler (written in Java) that can convert a simplified assembler syntax into machine code

Some of the highlights of how these items are implemented are described below.

## Coding levels

YABEC includes 4 levels of program decomposition

1. Programs are written in a simple assembly language inside the YABEC programmer. At this level statements are in a form such as `ld a, [b]`
2. The compiler converts the program into a series of words which consist of a command followed by an optional byte of data (representing a value or address). The programmer uploads these words via the integrated Arduino. At this level the words are in the form `LDAI`.
3. When the program is running, the commands are decoded by an EEPROM into between 3 and 8 microinstructions. These microinstructions are 1 byte values that encode the controls required by the various modules. A microinstruction may encode 'transfer program counter to memory address register'
4. The microinstructions are decoded by hardware into control signals that are sent to the computer modules. Control signals might be 'enable A, load B'.

## Assembler

The Assembler syntax is pretty simple and roughly based on common standards. Here is an example of a program to show Fibonacci numbers:

    ; A simple program to display all 1 byte Fibonacci numbers
    ; Register A contains the current number and PREV contains the previous

    PREV=0
        ; set the current and previous number to 1
        ld a, #1
        st PREV, a

    loop:
        ; display the current value
        outu a

        ; retrieve the previous value ready for addition
        ld b, PREV

        ; store the current value in PREV for next loop
        st PREV, a

        ; add current and previous values
        add

        ; continue until the add operation overflows
        brcc loop

        halt

Some supported features include:
* Decimal (#) and Binary (%) constants
* Indirect memory addressing using []. For example, `ld a, [b]` compiles to the `LDAI` command
* Symbol definition (uppercase names)
* Labels (lowercase names)
* Accessing symbol values (#) for array access

The language grammar is in ANTLR and can be viewed in the _YABEC Programmer_ code. 

## Commands

The following machine code commands are supported (+ indicates requires a value in following byte):

* **NOP** - No operation
* **HALT** - Halt the clock and stop the program
* **LDAB** - Load A with the value in B
* **LDBA** - Load B with the value in A
* **LDAV+** - Load A with a constant value
* **LDBV+** - Load B with a constant value
* **LDAD+** - Load A from a fixed storage address
* **LDBD+** - Load B from a fixed storage address
* **LDAI** - Load A from the storage address in B
* **LDBI** - Load B from the storage address in A
* **STAD+** - Store A in a fixed memory address
* **STBD+** - Store B in a fixed memory address
* **STAI** - Store A in the storage address in B
* **STBI** - Store B in the storage address in A
* **PUSHA** - Push A onto the stack
* **PUSHB** - Push B onto the stack
* **POPA** - Pop A off the stack
* **POPB** - Pop B off the stack
* **ADD** - Set A to A + B
* **SUB** - Set A to A - B
* **AND** - Set A to A & B
* **NAND** - Set A to ~(A & B)
* **OR** - Set A to A | B
* **NOR** - Set A to ~(A | B)
* **ROR** - Rotate A 1 place right
* **SHR** - Shift A 1 place right
* **ROL** - Rotate A 1 place left
* **SHL** - Shift A 1 place left
* **NOT** - Set A to ~A
* **TST** - Set the Z and N flags based on A
* **CMP** - Set the Z, C and N flags based on A - B
* **JMP+** - Jump unconditionally
* **BREQ+** - Jump if the Z flag is set
* **BRNE+** - Jump if the Z flag is clear
* **BRGT+** - Jump if the Z and N flags are both clear
* **BRGE+** - Jump if the N flag is clear
* **BRLT+** - Jump if the N flag is set
* **BRLE+** - Jump if the Z or N flags are set
* **BRCS+** - Jump if the C flag is set
* **BRCC+** - Jump if the C flag is clear
* **CALL+** - Jump to a subroutine
* **RET** - Return from a subroutine
* **OUTC** - Clear the output display
* **OUTAS** - Display A as a signed value
* **OUTBS** - Display B as a signed value
* **OUTAU** - Display A as an unsigned value
* **OUTBU** - Display B as an unsigned value

## Microinstructions

Just as in Ben's design, each command is decoded into a series of microinstructions using an EEPROM. However in this design, each microinstruction is not stored as direct control signals. Instead it is a single byte instruction which is decoded in hardware into control signals. This allows a single EEPROM to handle a large number of control signals. However it also resulted in quite a few compromises to allow an instruction scheme that is easy to decode using demultiplexers.

In order to limit the number of options that needed to be included in the instructions there are several controls that are automated rather than being explicitly defined as in Ben's design. For example, when the Program Counter is instructed to output its value to the bus it sets a D flip flop that automatically increments it on the next clock pulse. This avoids the need to have an explicit instruction to increment the program counter (as well as saving a clock cycle).

The instructions are divided into a 2 bit category and 6 bit options as follows:

### Control instructions (00)

These are instructions that control a single module of the computer without any data transfer.

* Decrement stack pointer (000010)
* Increment stack pointer (000001)
* Disable output (000100)
* Enable unsigned output (001000)
* Enable signed output (001100)
* Halt clock (010000)

### Transfer instructions (01)

These instructions involve transferring values from one module to another. The 6 bit options are divided into 3 bit sections to define the source and destinations of the transfer:

The source is defined with the first 3 bits:

* From A (000)
* From B (100)
* From Program Counter (010)
* From Program Memory (110)
* From Storage Memory (001)
* From Input (011)
* From Stack Pointer (101)

The destination is defined with the second 3 bits:

* To A (000)
* To B (100)
* To Memory Address (110)
* To Storage Memory (001)
* To Instruction Register (101)
* To Output (010)
* To Program Counter (011)

There is room for an additional source and destination if the computer is enhanced.

### ALU instructions (10)

These instructions control the operations performed by the ALU. The options are divided into 3 sections: a 4 bit value that defines the operation to perform; a 1 bit value that allows the result to be inverted; a 1 bit value that determines whether the result is transferred to the A register (to support commands that only update the flags).

* Add (1100)
* Subtract (1101)
* And (0100)
* Or (0010)
* Rotate Right (1110)
* Shift Right (1111)
* Rotate Left (0110)
* Shift Left (0111)
* Test (1010)

The 1 bit invert option supports commands such as NAND (10010011)

### Skip instructions (11)

These instructions define conditions under which the instruction counter should be reset ready for the next command. This allows branch operations to be implemented. For example, BRGT (branch if greater than) uses an instruction to skip if Z or N flag is set followed by a jump instruction.

The 6 bits following the 11 define which flags are included in the skip condition and whether they should be set or clear. The 6 bits are organised in 2 3 bit sections in the order ZNC with the first section defining if the flag should be considered and the second section defining if the flag should be set or clear.

For example, the instruction 11101100 means skip the following instructions if the Z flag is set and the C flag is clear. The N flag is ignored in this example.

Commands that require 2 alternatives to be tested (e.g BRLE) are implemented with 2 instructions which cause a skip under each of the alternative conditions.

