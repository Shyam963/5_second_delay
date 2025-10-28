# Generate a 5 second delay using 8051 (Keil)

## Aim
To Write an assembly language program in 8051 to generate a 5 second delay using Timer 0 in Mode 1 and toggle Port 2.7 continuously.

## APPARATUS REQUIRED
- Personal computer with Keil software

### Program
```
        ORG     0000H
        SJMP    MAIN

MAIN:
        MOV     TMOD, #01H

MAIN_LOOP:
        CPL     P2.7
        ACALL   DELAY_5S
        SJMP    MAIN_LOOP

DELAY_5S:
        MOV     R0, #100

AGAIN:
        MOV     TH0, #4CH
        MOV     TL0, #00H
        SETB    TR0

HERE:
        JNB     TF0, HERE

        CLR     TR0
        CLR     TF0
        DJNZ    R0, AGAIN
        RET

        END
```

### Output
<img width="1897" height="840" alt="image" src="https://github.com/user-attachments/assets/733fcabc-bd2d-4049-abba-f790cd1ac1ad" />


### Result
The 8051 assembly program was successfully built and executed using the Keil $\mu$Vision simulator. The program correctly configured Timer 0 in Mode 1 to generate the required 5-second (5000ms) delay.


