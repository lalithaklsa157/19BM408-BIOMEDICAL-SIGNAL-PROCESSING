# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="1594" height="842" alt="exp8 code1" src="https://github.com/user-attachments/assets/63e8726a-0484-4dcc-a7dc-8c3b080c5c2a" />
<img width="1080" height="1450" alt="exp8 code2" src="https://github.com/user-attachments/assets/e0aa74d7-3190-4659-992f-05055426306a" />
<img width="1600" height="1423" alt="exp8 code3" src="https://github.com/user-attachments/assets/5c4cc9f8-63bf-4b57-ae1c-44e5a907c91b" />




# OUTPUT GRAPH :
<img width="1599" height="1533" alt="exp8 output" src="https://github.com/user-attachments/assets/fe3fc475-ed64-432a-87be-54f44eeea971" />


# RESULT :
<img width="1600" height="698" alt="exp8 res" src="https://github.com/user-attachments/assets/8994c9dc-88e2-48bd-b97e-197a99acced9" />



