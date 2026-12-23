# Assignment-2
# Assignment 2: Register and Memory Operations Analyzer

## A. Project Overview

The main goal of this project is to study x86-64 processor registers, memory addressing modes, processor flags, and bitwise operations using NASM Assembly in SASM.

The program demonstrates how data is transferred between registers and memory, how different register sizes affect values, and how arithmetic and logical instructions change the processor state. All operations are implemented using x86-64 assembly instructions.

## B. Register Organization

General-purpose registers are used to store temporary data, perform calculations, and transfer information. In this program, the main registers used are RAX, RBX, RCX, and RDX.

Each 64-bit register has smaller parts. For example, RAX is a 64-bit register, EAX is its lower 32-bit part, AX is its lower 16-bit part, and AH and AL represent the higher and lower 8-bit parts of AX.

The program demonstrates this relationship by changing the value of RAX using different register sizes. First, RAX is initialized with `0x123456789ABCDEF0`. Changing AL to `0x55` changes only the lowest 8 bits. Changing AX to `0x1122` modifies the lowest 16 bits. Finally, writing `0xAABBCCDD` to EAX clears the upper 32 bits of RAX because x86-64 automatically zero-extends 32-bit register writes.

Special-purpose registers have specific functions. RIP contains the address of the next instruction to execute. RSP points to the top of the stack, while RBP can be used as a base pointer for stack frames. RFLAGS stores processor status flags. CS, DS, SS, and ES are segment registers associated with code, data, stack, and extra segments. In 64-bit mode, most traditional segment addressing functions are limited.

**SASM screenshots:** Add screenshots of register values before and after modifications.

## C. Addressing Modes

The program demonstrates several addressing modes used in x86-64 assembly.

Register addressing transfers data between registers, as shown by `mov rax, rbx`. Immediate addressing loads a constant directly into a register, for example, `mov rcx, 100`.

Direct memory addressing accesses a variable using its label. The instruction `mov rax, [numbers]` loads the first element of the array into RAX.

Register-indirect addressing uses a register containing a memory address. The instruction `lea rbx, [numbers]` loads the starting address of the array into RBX, and `mov rax, [rbx]` retrieves its first element.

Based-indexed addressing uses a base register, an index register, and a scale factor. Since each array element occupies 8 bytes, the index is multiplied by 8. For example, `[rbx + rcx*8]` accesses the element at index RCX.

Displacement addressing uses a fixed offset from the beginning of the array. The program accesses the second, third, and fifth elements using offsets of 8, 16, and 32 bytes respectively. The retrieved values are stored in separate variables.

**SASM screenshots:** Add screenshots showing memory addressing and stored array values.

## D. Processor Flags

Processor flags are stored in the RFLAGS register and provide information about the results of arithmetic operations.

The Zero Flag (ZF) is set when the result is zero. The Carry Flag (CF) indicates an unsigned carry or borrow. The Sign Flag (SF) reflects the most significant bit of the result. The Overflow Flag (OF) indicates that a signed arithmetic result is outside the representable range.

The operation `25 - 25` produces zero, so ZF is set to 1. The operation `3 - 5` produces `0xFFFE` in the 16-bit AX register. CF is set because unsigned subtraction requires a borrow, and SF is set because the most significant bit is 1.

The operation `127 + 1` produces `0x80` in AL. Since 127 is the maximum signed 8-bit integer, the result causes signed overflow. Therefore, OF and SF are set, while CF remains zero.

Expected flag values:

| Operation | Result | ZF | CF | SF | OF |
|---|---|---|---|---|---|
| 25 - 25 | 0 | 1 | 0 | 0 | 0 |
| 3 - 5 | 0xFFFE | 0 | 1 | 1 | 0 |
| 127 + 1 | 0x80 | 0 | 0 | 1 | 1 |

Unsigned carry and signed overflow are different because they represent different interpretations of the same binary data.

**SASM screenshots:** Add screenshots of RFLAGS immediately after each arithmetic operation.

## E. Bitwise Operations

The program implements four bitwise operations using the 8-bit AL register. The initial operands are `0x3C` and `0x0F`.

AND compares corresponding bits and produces 1 only when both bits are 1. OR produces 1 when at least one bit is 1. XOR produces 1 when the corresponding bits are different. NOT inverts every bit of the operand without modifying the processor flags.

The expected results are:

| Operation | Operand A | Operand B | Result |
|---|---|---|---|
| AND | 0x3C | 0x0F | 0x0C |
| OR | 0x3C | 0x0F | 0x3F |
| XOR | 0x3C | 0x0F | 0x33 |
| NOT | 0x3C | — | 0xC3 |

In binary format:

- AND: `00111100 & 00001111 = 00001100`
- OR: `00111100 | 00001111 = 00111111`
- XOR: `00111100 ^ 00001111 = 00110011`
- NOT: `~00111100 = 11000011`

All results are stored in separate memory variables for further inspection in the debugger.

**SASM screenshots:** Add screenshots showing the results of the bitwise operations.

## F. Instructions to Compile and Run

The program requires SASM with NASM and x86-64 architecture support.

Open the `register_analyzer.asm` file in SASM and select NASM as the assembler. Make sure the architecture is set to 64-bit. Build and run the program using the corresponding options in SASM.

To verify the results, use the debugger and set breakpoints after important instructions. Inspect the registers, processor flags, and memory variables during execution.

## G. Reflection

During this assignment, I learned how x86-64 registers are organized and how smaller registers are connected to larger ones. I also learned how different addressing modes allow programs to access memory and array elements.

The most challenging part was understanding the difference between signed overflow and unsigned carry, as well as how changing smaller registers affects their larger counterparts. Bitwise operations helped me understand how individual bits can be manipulated efficiently. These concepts are useful for low-level programming, debugging, and understanding processor behavior.
[Data and bss sections](docs/screenshots/code_01_data_bss.png)
![Registers and addressing code](docs/screenshots/code_02_registers_addressing.png)
![Flags and bitwise code](docs/screenshots/code_03_flags_bitwise.png)
![Debugger at program start](docs/screenshots/debug_start_02.png)
