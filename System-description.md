The program is built around modules; three modules exist:

- asm: the purpose of this module is to load assembler files written by the
  user, check them against the syntax, and produce byte-code conformant to
  the format of the DLX instructions.

- vm: this module takes as input DLX bytecode and executes it in a
  controlled environment. In effet, it it a virtual DLX processor.

- sim: this module provides a command-line user interface.