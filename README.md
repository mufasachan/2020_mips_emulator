# MIPS instructions interpreter.

> [!NOTE]
> This project is an important C project in the Master of Science SICOM at ENSE3/PHELMA. I write this note after a quick browsing of the code base. This repo is the result of few months of work from me and Mathias Montginoux. elf IO lib is courtesy of by François Cayre, see credit in the source. Some `.c` were provided, such as the IO for ELF, other were to be completed and most of them were written from scratch by me and Mathias Montginoux.

`make debug` only uses `gcc` and minimal dependencies (glibc, readlines, ncurses) as lib dev. The program is an interpreter that can be used to execute a load MIPS programs, see `include/emulMips_run_instr.h` for a list of available instructions. Note that only static allocation has been implemented on the stack e.g. with literal address only. The interpreter can do:

- `disp` for *display*, show memory address value or register value.
- `set` to fill value of based on address or register.
- `assert` checks the value of register or address.
- `load` a ELF program in memory.
- `disasm` dissemble from an ELF file to get the instruction at a specific address or range of address.
- `exit` stops the interpreter
- `debug, resume` not implemented.

also see the `test` folder to have practical documentation.
