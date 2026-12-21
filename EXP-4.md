# DIF–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
 
# Aim :
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Frequency (DIF) algorithm using MATLAB.
  
# Apparatus / Software Required :
Computer / Laptop

MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Frequency (DIF) FFT:
	The frequency components are split first
	The input signal is combined initially
	Decimation happens in the frequency domain
	Butterfly operations start with larger blocks and proceed to smaller blocks
The Radix-2 DIF FFT requires the signal length to be a power of 2:

N=2^m

Key Difference from DIT:

DIT → decimation in time, bit-reversed input
  
DIF → decimation in frequency, bit-reversed output

 Key Features of DIF-FFT:
 
Decimation is done in frequency domain

Input is in natural order

Output is in bit-reversed order

FFT computation is done in log₂N stages

Twiddle factors are applied after subtraction

#  Algorithm :
1)Start the program

2)Define a discrete-time signal with length N=2^m

3)Perform FFT using Radix-2 DIF method

4)Compute the magnitude spectrum

5)Plot the FFT output

6)Stop the program

# MATLAB CODE :
<img width="1039" height="1365" alt="exp4 code1" src="https://github.com/user-attachments/assets/cc62528a-21e4-4d8f-97c1-a2edfae4049a" />
<img width="970" height="1459" alt="exp4 code2" src="https://github.com/user-attachments/assets/e76780ec-9371-40e7-8fe7-d469e8abeb7c" />



# OUTPUT GRAPH :
<img width="1600" height="1521" alt="exp4 output" src="https://github.com/user-attachments/assets/d75f76f9-9d83-4f47-b446-8ad16f208936" />


# RESULT :
<img width="1408" height="1026" alt="exp4 res" src="https://github.com/user-attachments/assets/d84333fe-8330-4d38-81af-793e8bce7f83" />



