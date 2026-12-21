# DESIGN OF DIGITAL BUTTERWORTH LOW PASS FILTER USING BILINEAR TRANSFORMATION
# Aim:

To design a digital Butterworth low pass filter using the bilinear transformation method in MATLAB satisfying the given constraints:

0.707≤∣H(ω)∣≤1.0;0≤ω≤0.2π

∣H(ω)∣≤0.08;0.4π≤ω≤π

Assume sampling period T=1second.

# APPARATUS REQUIRED :
MATLAB software
Computer system

Given Specifications

Passband edge frequency:

ω_p=0.2π

Stopband edge frequency:

ω_s=0.4π

Passband ripple:

A_p=-20〖log⁡〗_10 (0.707)=3" dB"

Stopband attenuation:

A_s=-20〖log⁡〗_10 (0.08)≈21.94" dB"

Sampling period:

T=1" second"

# THEORY :
The Butterworth filter is a maximally flat magnitude filter with no ripples in the passband and stopband.
The bilinear transformation converts an analog filter into a digital filter using the relation:

s=2/T  (1-z^(-1))/(1+z^(-1) )

Frequency pre-warping is done to compensate for frequency distortion introduced by bilinear transformation.
The steps involved are:

1)Prewarp digital frequencies to analog frequencies.  

2)Design analog Butterworth filter.
  
3)Convert analog filter into digital filter using bilinear transformation.
  
4)Plot magnitude and phase response.

# ALGORITHM :

1.	Specify passband and stopband edge frequencies.
2.	Convert digital frequencies to analog frequencies using pre-warping.
3.	Compute filter order and cutoff frequency using Butterworth approximation.
4.	Design analog Butterworth low pass filter.
5.	Convert analog filter into digital filter using bilinear transformation.
6.	Plot frequency response using freqz.
7.	Verify whether the filter satisfies the given constraints.

# MATLAB CODE :
<img width="1213" height="1600" alt="exp5 code1" src="https://github.com/user-attachments/assets/082144a7-ad85-435c-810d-fc8461203c63" />
<img width="1600" height="1291" alt="exp5 code2" src="https://github.com/user-attachments/assets/c5d94011-2995-4884-bb9f-d29ecf992adb" />



# OUTPUT GRAPH :
<img width="1600" height="1062" alt="exp5 output1" src="https://github.com/user-attachments/assets/8ebd5683-f058-45f5-8bec-d0d0d1d7b235" />
<img width="1600" height="1536" alt="exp5 output2" src="https://github.com/user-attachments/assets/72ab9872-3007-4c1c-ab8d-dc51f1b7856c" />



# RESULT:
<img width="1434" height="200" alt="exp5 res" src="https://github.com/user-attachments/assets/344c86d6-17b8-4985-8b9f-da4756f18d06" />




