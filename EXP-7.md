# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="1599" height="644" alt="exp7 code1" src="https://github.com/user-attachments/assets/39cbe1a2-66fa-4d96-a8c1-7f338fa15582" />
<img width="1080" height="1379" alt="exp7 code2" src="https://github.com/user-attachments/assets/9d168d2f-3a08-4590-9637-6c51ca4aa71a" />



# OUTPUT GRAPH :
<img width="1369" height="1080" alt="exp7 output" src="https://github.com/user-attachments/assets/496f6db3-1e35-4060-a61c-87ccccfc2f62" />


# RESULT :
<img width="1588" height="859" alt="exp7 res" src="https://github.com/user-attachments/assets/d42f85ea-df54-4c41-8cf4-6f51fda498cd" />


