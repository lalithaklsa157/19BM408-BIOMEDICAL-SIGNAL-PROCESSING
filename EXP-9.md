# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1455" height="1080" alt="exp9 code1" src="https://github.com/user-attachments/assets/a563cf1f-b3f9-4889-9b32-508d4ad3fec3" />
<img width="1036" height="1428" alt="exp9 code2" src="https://github.com/user-attachments/assets/1aa3978f-c90e-4d30-af96-1aa309942313" />
<img width="1470" height="1080" alt="exp9 code3" src="https://github.com/user-attachments/assets/030ee2f9-15aa-4663-8951-8f4cbde22d17" />



# OUTPUT GRAPH :
<img width="1315" height="1080" alt="exp9 output" src="https://github.com/user-attachments/assets/3f495d5a-c1fa-4acb-846c-6a96dca7e8e3" />


# RESULT :
<img width="1383" height="956" alt="exp9 res" src="https://github.com/user-attachments/assets/31d7812b-2160-4c5a-a7d1-e363f6d2bd3a" />


