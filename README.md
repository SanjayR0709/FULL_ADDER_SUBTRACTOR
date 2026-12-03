# FULL_ADDER_SUBTRACTOR

Implementation-of-Full-Adder-and-Full-subtractor-circuit

**AIM:**

To design a Full Adder and Full Subtractor circuit and verify its truth table in Quartus using Verilog programming.

**Equipments Required:**

Hardware – PCs, Cyclone II , USB flasher

Software – Quartus prime

**Full Adder and Full Subtractor**

**Full Adder**

Full adder is a digital circuit used to calculate the sum of three binary bits. It consists of three inputs and two outputs. Two of the input variables, denoted by A and B, represent the two significant bits to be added. The third input, Cin, represents the carry from the previous lower significant position. Two outputs are necessary because the arithmetic sum of three binary digits ranges in value from 0 to 3, and binary 2 or 3 needs two digits. The two outputs are sum and carry.

Sum =A’B’Cin + A’BCin’ + ABCin + AB’Cin’ = A ⊕ B ⊕ Cin 

Carry = AB + ACin + BCin

![image](https://github.com/naavaneetha/FULL_ADDER_SUBTRACTOR/assets/154305477/0f30ba51-5ffb-4198-845f-18e054f675e7)

**Figure -1 FULL ADDER**

**Full Subtractor**

A full subtractor is a combinational circuit that performs subtraction involving three bits, namely minuend, subtrahend, and borrow-in . It accepts three inputs: minuend, subtrahend and a borrow bit and it produces two outputs: difference and borrow.

![image](https://github.com/naavaneetha/FULL_ADDER_SUBTRACTOR/assets/154305477/02b24f51-ab51-4304-9ad6-7b81ffc1ead5)

Diff = A ⊕ B ⊕ Bin 

Borrow out = A'Bin + A'B + BBin

**Truthtable**
FULL ADDER:

<img width="695" height="415" alt="image" src="https://github.com/user-attachments/assets/c5eaf793-1c1d-4a40-a5ed-f05c15b2c85b" />
FULL SUBTRACTOR:
<img width="715" height="431" alt="image" src="https://github.com/user-attachments/assets/e8bdbb4e-1eb7-4ccd-8a67-9bcda4e08232" />

**Procedure**
Type the program in Quartus software
Compile and run the program
Generate the RTL schematic and save the logic diagram
Create nodes for inputs and outputs to generate the timing diagram
For different inputs combinations generate the timing diagram

**Program:**

/* Program to design a half subtractor and full subtractor circuit and verify its truth table in quartus using Verilog programming. 
Developed by: SANJAY R
RegisterNumber:26009894
*/
FULL ADDER:

module fa(a,b,cin,sum,carry); input a,b,cin; output sum,carry; assign sum=( (a ^ b)^cin); assign carry= ( (a & b)| ( cin &(a ^ b ))); endmodule

FULL SUBTRACTOR:

module fs(a,b,bin,difference,borrow); input a,b,bin; output difference,borrow; assign difference= ( (a ^ b)^bin); assign borrow= ( ( a & b)| ( bin & ((a ^ b )))); endmodule

**RTL Schematic**
FULL ADDER:
<img width="1262" height="599" alt="image" src="https://github.com/user-attachments/assets/9761d365-955b-4de2-85bf-cc3b7e78060a" />

FULL SUBTRACTOR:
<img width="1273" height="604" alt="image" src="https://github.com/user-attachments/assets/a4e17639-41b6-4b8b-b14f-0bf35bad872d" />

**Output Timing Waveform**
FULL ADDER:
<img width="1919" height="1008" alt="image" src="https://github.com/user-attachments/assets/9c0fa3e2-5f3a-481c-b804-5020113218c1" />
FULL SUBTRACTOR:
<img width="1919" height="1010" alt="image" src="https://github.com/user-attachments/assets/686ae78c-aab9-4b68-aed7-6b5e42248f2e" />

**Result:**

Thus the Full Adder and Full Subtractor circuits are designed and the truth tables is verified using Quartus software.



