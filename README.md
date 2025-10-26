Expriment:

6.Write an assembly language program in 8051 to generate a 100 ms delay using Timer 1 in Mode 2 and toggle Port 2.5 continuously.

 Aim:

To write an 8051 Assembly Language Program to generate a 100 ms delay using Timer 1 in Mode 2 (8-bit auto-reload) and continuously toggle Port 2.5.


 Algorithm:

1. Start the program.

2. Load Timer 1 Mode 2 into the TMOD register (TMOD = 20H).

   Mode 2 = 8-bit auto-reload mode.

3. Load the initial value into TH1 and TL1 registers (here both = 00H).

4. Clear TF1 (Timer 1 overflow flag).

5. Start Timer 1 by setting the TR1 bit.

6. Use registers (R4, R5) to count the number of overflows.

   One overflow = 256 µs (for 12 MHz clock).

   Count 391 overflows → ≈ 100 ms delay.

7. When overflow count = 391:

   Toggle bit P2.5 (using CPL P2.5).

   Reset counters and repeat.

8. Continue infinitely to toggle P2.5 every 100 ms.

Program:

```
ORG 0000H          
MOV TMOD, #20H     
MOV TH1, #0A0H     
SETB P2.5        

MAIN_LOOP:
    ACALL DELAY    
    CPL P2.5      
    SJMP MAIN_LOOP 

DELAY:           
    MOV R7, #100  
DELAY_LOOP:
    SETB TR1   
WAIT_TF1:
      JNB TF1, WAIT_TF1 
    CLR TR1        
    CLR TF1      
    DJNZ R7, DELAY_LOOP 
    RET
END
```

Output:

<img width="723" height="300" alt="Screenshot 2025-10-26 182737sa23" src="https://github.com/user-attachments/assets/431c43fa-8265-4752-8642-dc315977dda8" />

<img width="758" height="300" alt="Screenshot 2025-10-26 182807sa22" src="https://github.com/user-attachments/assets/50802c36-0f4a-4eed-830e-5bc957687087" />

Result:

The program was executed successfully.
The P2.5 pin of Port 2 toggled every 100 ms continuously.

In the Keil simulator,
P2.5 changed between 0 and 1,
Port 2 value changed between 0xFF and 0xDF.

The 100 ms delay using Timer 1 Mode 2 worked correctly.

---
