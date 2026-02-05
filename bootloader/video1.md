# boot loader

* resources: [OSDev](https://wiki.osdev.org/Expanded_Main_Page)

## 1. boot sequence (for BIOS)

question: what happens when you power on your pc ?

1. POST: power-on self test
power supply sends power to all components
BIOS firmware takes control and initialises cpu memory and other hardware components
post checks for hardware errors (checking memory & ensuring all essential devices are operational)

bios firmware code is copied from rom to ram (for faster execution)

2. a search for bootleader begins
bios checks the boot order setting to find the boot device
the firmware looks for the master boot record (first 512 bytes of the boot device (boot sector))
boot sector is identified by looking at the last 2 bytes which are 55(511) and AA(512)
once bootloader is located, bios loads it to memory and executes the code


## 2. real mode

is a 16bit mode in which all x86 cpus start their execution
later on they switch to protected mode (talking about it in the next video)
in real mode, memory access is handled using segmentation

we have little over 1 megabyte of adressable memory in format (segment:offset)
16bit segment address is stored in of segment registers (a starting point of a segment)
+ 4bit offset value is stored in one of the general purpose registers.

CS code segment
DS data segment
ES extra segment
SS stack segment
FS F segment
GS G segment

in total: 20 bits to power of 20 => ~ 1 megabyte

physical address = segment(base address) * 16 + offset
multiplying by 16 === shifting to the left by 4 operations (make space for offset)
=> physical address of exact location in memory you want to access

real mode is not secure at all, and when cpu runs in it, a user program can impact kernel in such way that it can completely destroy it


## setting up the project

project: bootloader that will load a 32bit kernel capable of displaying messages on the screen

tools to install:
nasm (apt install) -> compiler we are using to compile assembly code // actually it's an assembler or linker ?
qemu-system-x86 (apt install) -> a QEMU package providing full system emulation for 32-bit (i386) and 64-bit (x86_64) x86 hardware.

mkdir bootloader && cd
folders and files inside it : bin/ (binaries) + src/ (source files) + Makefile (automate compiling and cleaning the project)


## Writting bootable code

src/boot.asm
```asm
[BITS 16]             ; Set the code to 16-bit mode
[ORG 0x7c00]          ; Set the origin (starting address) to 0x7c00, typical for boot loaders
                      ; because bios will load our bootloader to this address

start:
    cli               ; clear interrupts (signals that allow cpu to change focus)
                      ; if it's executing a task and an interrupt from a keyboard (for example) is triggered
                      ; default: CPU pauses the current task, handles the interrupt and goes back and resumes its previous activity
                      ; it makes CPU not care about any interrupts (we dont want the following instructions to be interrupted in any way)
    mov ax, 0x00      ; move to the register ax the value 0
                      ; we want to set a base of all code segments to this value
    mov ds, ax
    mov es, ax
    mov ss, ax

    mov sp, 0x7c00    ; stock pointer (we want to stock there because it will grow downwards [from 0x7c00 to the zero])
                      ; the code is loaded and starts from there
    sti               ; enables interrupts back
    mov si, msg       ; Load the address of the message into source index (SI) register                       // before sti or more ?

print:
    lodsb             ; loads byte at address ds:si to AL register and increments si
                      ; loads a charater to AL register, and si will now point to the next character
    cmp al, 0
    je done
    mov ah, 0x0e      ; Set AH register to 0x0E (BIOS teletype output function)
    int 0x10          ; Call BIOS interrupt 0x10 for teletype output
    jmp print         ; unconditional jump

done:
    cli
    hlt               ; halt = stop further CPU execution

msg: db 'Hello World!', 0      ; define byte (or dw: define word)
                               ; 0 -> ends the string with a null character (terminator)

times 510 - ($ - $$) db 0      ; Fill the rest of the boot sector with zeros up to 510 bytes

dw 0xAA55                      ; Boot sector signature, required to make the disk bootable
```

1. we dont have builtin functions in assembly to print the message, but BIOS will take care of it:
    BIOS = basic input output system
    bios offers low level services called functions
    bios functions can be accessed through software interrupts in real mode
    to print characters, we are going to use the "INT 0x10" function with the register AH set to 0xe => display char
    create a loop labeled 'print'


2. we need the last bytes 511th and 512th to have the value AA55
    (because it is in little endian notation, but will be reversed when inspected in a hex editor)

3. our code is not 510 bytes longm so we need to add more characters using 'times'


## Makefile and testing

```Makefile
all:
	nasm -f bin ./src/boot.asm -o ./bin/boot.bin

clean:
	rm -f ./bin/boot.bin
```

special makefile labels ?

```sh
bless ./bin/boot.bin  # is bless a hex editor ????
qemu-system-x86_64 -hda ./bin/boot.bin # wasn't it 32 bits ???
```



=================================

How to write a bootloader from scratch
What happens during a PC boot sequence
Understanding the Power-On Self Test (POST)
How does the BIOS or UEFI work during boot
What is real mode in computing
How to write bootable code for a PC
Steps to create a simple bootloader
How does a BIOS initialize hardware components
What is the Master Boot Record (MBR)
Difference between MBR and GPT
How to load a 32-bit kernel with a bootloader
What are the first 512 bytes of a boot device
How does memory work in real mode
Writing a bootloader with a "Hello World" message
What are the last two bytes of the MBR
How does the boot order affect the boot process
What is the role of the PSU in the boot sequence
How does the BIOS/UEFI transfer control to the kernel
What is the purpose of the Power-On Self Test
Steps to load a kernel using a bootloader

============================================

Topics that will be covered in the series:

    Real Mode
    Protected Mode
    BIOS
    Global Descriptor Table
    CHS
    Loading Kernel 


==============================

next video

gdt = global descriptor table