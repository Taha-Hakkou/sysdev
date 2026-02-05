# video 2

implement global descriptor table
+ switch to 32 bit protected mode

* system programming and malware: [Discord](https://discord.com/channels/1270141028497887385)

## Global Descriptor Table

data structure that defines characteristics of various memory segments

can be graphically represented like:

| adress             | content     |
|--------------------|-------------|
| GDTR offset + 0    | NULL        |
| GDTR offset + 8    | entry 1     |

each row has an adress + offset
GDTR = register that holds address to the beginning of gdt
each entry describes a segment in form of segment descriptor structure
first entry is always null
segment descriptor is 8 bits long, and contains essential information about the segment

Note: clear = 0, set = 1

base = linear address where the segment begins
limit = maximum addressable unit (size of the segment)
access = anther structure
    P = present bit (if segment is present in memory)
    DPL = descriptor privelegel level (indicates the cpu privelege level of the segment)
        0 = kernel privelege (highest) -> 3 = user application (lowest)
    S = scriptor type bit (0 = system segment | 1 = either code or data segment)
    E = executable bit (0 = data segment | 1 = code segment -> code can be executed from it)
    S & E => tells us which type of segment we are dealing with
    DC:
        direction bit if data segment [grows 0:up | 1: down]
        conforming bit if code segment [0: can only be executed from the ring set in dpl | 1: executed from equal or lower privelege level]
    RW: (readable/writable bit)
        readable if code segment (0: read access for segment not allowed | 1: allowed)
        writable bit if data segment (clear: write access not allowed | set: allowed)
    A = accessed bit (when cpu accesses a segment, it sets this bit to 1 -> to record that the segment has been accessed)
flags = another structure
    G = state of granularity (tells how limit should be interpreted)
        clear: limit is interpreted in one byte unit
        set: the unit is set for kilobytes (allows to address much larger address space)
    ...

check osdev for more info



## Implementing GDT

???


## Switching to Protected Mode

protected mode = main operating mode for modern 32 bits intel processors
allows access to up to 4gb of addressable memory (great increase compared to 1mega in real mode)
enables operating systems to introduce various protection mechanisms
    (example: privelege levels through a system known as rings => 0: kernel - 1-2: device drivers - 3: apps)