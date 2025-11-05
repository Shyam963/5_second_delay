# Generate a 5 second delay using 8051 (Keil)

## Aim
To Write an assembly language program in 8051 to generate a 5 second delay using Timer 0 in Mode 1 and toggle Port 2.7 continuously.

## APPARATUS REQUIRED
- 8051 Microcontroller Trainer Kit (or simulator such as Keil µVision, Proteus, or 8051 IDE).
- LED (connected to Port 2.7).
- 10kΩ Resistor (current limiting resistor) .
- Connecting wires and breadboard (for hardware setup).
- Computer with IDE/Assembler for program development and simulation

### ALGORITHM
STEP1 :Initialize Port 2 as output by writing 00H to it.

STEP2 :Configure Timer 0 in Mode 1 (16-bit timer mode) by loading the TMOD register with 01H.

STEP3 :Load TH0 and TL0 registers with suitable values to generate a delay of approximately 50 ms (since 5 s is too long for a single timer overflow, we will repeat the 50 ms delay 100 times).

STEP4 :Clear TF0 (Timer 0 overflow flag) and start Timer 0 (SETB TR0).Wait until TF0 = 1 (polling).

STEP5 :Stop Timer 0 (CLR TR0) and clear TF0 (CLR TF0).

STEP6 :Repeat the delay loop 100 times to achieve approximately 5 seconds total delay.

STEP7 :Toggle Port 2.7 using CPL P2.7.Go back to step 3 and repeat the process indefinitely.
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
<img width="1918" height="1055" alt="image" src="https://github.com/user-attachments/assets/fe66aae5-84e4-4596-aa12-579f7cb2840a" />
<img width="1913" height="1007" alt="image" src="https://github.com/user-attachments/assets/efb931e4-74a7-4194-a4d5-ec193057ab29" />




### Result
The 8051 assembly program was successfully built and executed using the Keil $\mu$Vision simulator. The program correctly configured Timer 0 in Mode 1 to generate the required 5-second (5000ms) delay.


