Enter the following DLX assembly code in a file named test.asm:
```
addi r1,r0,4 ; Set register 1 to 4
addi r2,r0,8 ; Set register 2 to 8
add r3,r1,r2 ; Add r1 and r2, put the result in r3
trap 0       ; End program
```
Enter the DLX system and type `load test.asm`; this will cause the simulator to load the code above.

Type `run`; the code executes and the program terminates. Type `inspect r3` to see the result of the addition. Finally, type `quit` to exit the system.