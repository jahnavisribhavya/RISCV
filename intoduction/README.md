# Introduction to RISC-V

## 1. Overview

RISC-V is an open-standard Instruction Set Architecture (ISA) based on the Reduced Instruction Set Computer (RISC) design approach. It defines the instructions that a processor understands and executes.

A RISC-V-based system brings together software and hardware. Software provides instructions and services, while the processor hardware executes the machine-level instructions.

## 2. Software and Hardware

A computer system can be understood through three main layers:

- **Application software** – programs used by people to perform specific tasks.
- **System software** – software that manages the computer and supports application programs.
- **Hardware** – the physical components that execute instructions.

## 3. Application Software

Application software, or apps, helps users perform particular tasks. Examples shown in the illustration include:

- Mozilla Firefox
- Adobe Acrobat Reader
- Microsoft Word
- Microsoft PowerPoint
- Microsoft Excel

VirtualBox is also shown as an application used to run virtual machines.


<img width="1920" height="1080" alt="Screenshot 2026-12-16 095851" src="https://github.com/user-attachments/assets/c3857554-06ac-4c95-a4f6-370615677cd9" />


## 4. System Software

System software acts as an interface between application software and computer hardware. The illustration shows operating systems such as macOS, Windows, and Linux, along with compiler and assembler tools.

### 4.1 Operating System (OS)

The operating system manages system resources and provides services that applications use.

### 4.2 Compiler

A compiler translates a program written in a programming language into a lower-level representation that can be processed further for execution.

### 4.3 Assembler

An assembler converts assembly-language instructions into machine code.

<img width="1920" height="1080" alt="Screenshot 2026-12-16 095930" src="https://github.com/user-attachments/assets/5053cd3f-1505-477e-8d7d-2a7289e2c9a9" />


## 5. Operating System Responsibilities

The operating system performs important low-level system functions. The diagram highlights these responsibilities:

- Handling input/output (I/O) operations
- Allocating memory
- Providing low-level system functions

<img width="1920" height="1080" alt="Screenshot 2026-12-16 100024" src="https://github.com/user-attachments/assets/67b12490-5fee-401c-b3a2-362460a221ec" />



## 6. RISC-V Architecture and Implementation

The RISC-V architecture defines the instruction set used by a RISC-V processor. A program written in C can be compiled into RISC-V machine instructions, which the processor then executes.

The first illustration connects three important views of a RISC-V system:

### 6.1 C Program and Disassembly

The example uses a C source file (`swap.c`) and displays its disassembly. Disassembly shows the machine instructions generated for the program in a human-readable assembly format.

### 6.2 Processor Implementation

The `picorv32` CPU core is shown as an implementation of a RISC-V processor. Its RTL describes the digital logic that performs instruction execution and related processor operations.

### 6.3 Physical Layout

The layout image represents the physical-design view of the processor after implementation using a hardware-design flow. It shows placed and routed standard cells and interconnections.

<img width="1920" height="1080" alt="Screenshot 2026-12-16 100059" src="https://github.com/user-attachments/assets/9b52d6af-eb89-4ee5-b111-9754d8215dd2" />


## 7. Summary

- RISC-V is an open-standard processor instruction set architecture.
- Application software provides user-oriented functionality.
- System software, including the operating system, compiler, and assembler, supports program execution and hardware management.
- The processor hardware executes machine instructions.
- A RISC-V design can be studied at the software level, RTL implementation level, and physical-layout level.

*JAHNAVI SRI BHAVYA*
