# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :
<img width="1034" height="1416" alt="bsp exp2 code1" src="https://github.com/user-attachments/assets/e67ff504-197c-4dd3-b56c-922dd822f591" />
<img width="1600" height="1478" alt="bsp exp2 code2" src="https://github.com/user-attachments/assets/6294b0dc-10fb-4e4e-80a5-b02e6cbcb5be" />



# OUTPUT GRAPH :
<img width="899" height="1292" alt="bsp exp2 output1" src="https://github.com/user-attachments/assets/93ae2807-4ba1-4546-82d9-2aadc5f4a352" />
<img width="939" height="1336" alt="bsp exp2 output2" src="https://github.com/user-attachments/assets/b194b1ac-4b77-4d71-96a6-9590d03f5678" />



# Result :
<img width="1466" height="492" alt="bsp exp2 res" src="https://github.com/user-attachments/assets/edc776da-7121-4ed5-b995-61a2cdb28a7c" />






