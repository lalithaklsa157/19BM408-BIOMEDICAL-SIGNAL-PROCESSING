# GENERATION OF STANDARD DISCRETE-TIME SIGNALS
# AIM:
To generate and plot standard discrete-time signals using MATLAB.
# APPARATUS REQUIRED:
•	Computer / Laptop
•	MATLAB software
# THEORY:
Discrete-time signals are signals defined only at integer values of time (n).
These signals are basic building blocks in Digital Signal Processing (DSP) and are used for system analysis, filtering, and signal modeling.
Standard discrete-time signals include:
	Unit Impulse
	Unit Step
	Ramp
	Exponential
	Sinusoidal
	Damped Sinusoidal
In MATLAB, discrete-time signals are represented using vectors and plotted using the stem() command.
 Standard Discrete-Time Signals
 
🔹 1. Unit Impulse Signal
δ(n)={■(1,&n=0@0,&n≠0)┤

🔹 2. Unit Step Signal
u(n)={■(1,&n≥0@0,&n<0)┤

🔹 3. Ramp Signal
r(n)=n⋅u(n)

🔹 4. Exponential Signal
x(n)=a^n

🔹 5. Sinusoidal Signal
x(n)=sin⁡(ωn)

🔹 6. Damped Sinusoidal Signal
x(n)=a^n sin⁡(ωn)

# ALGORITHM:
1.	Start the program
2.	Define the sample index n
3.	Generate each standard discrete-time signal
4.	Plot the signal using stem()
5.	Label the axes and title
6.	Stop the program

# MATLAB CODE:
<img width="1600" height="1117" alt="bsp exp1 code1" src="https://github.com/user-attachments/assets/d5a6185d-4176-41ca-a351-de52686ae892" />
<img width="1080" height="1477" alt="bsp exp1 code2" src="https://github.com/user-attachments/assets/054388f4-b9fd-41f7-be51-8b84b7a13ec0" />
<img width="1600" height="1456" alt="bsp exp1 code3" src="https://github.com/user-attachments/assets/2737c784-967e-4b7e-9f00-083db79723cb" />




# OUTPUT GRAPH:
<img width="1080" height="1511" alt="bsp exp1 output1" src="https://github.com/user-attachments/assets/42f40cd5-3136-4f9f-92cf-b85d3fe5e7c7" />
<img width="1008" height="1365" alt="bsp exp1 output2" src="https://github.com/user-attachments/assets/af7bfa73-3ebb-4750-8c70-51bccfb54fce" />



# Result :
Thus, standard discrete-time signals were successfully generated and plotted using MATLAB.
<img width="1600" height="1282" alt="bsp exp1 res" src="https://github.com/user-attachments/assets/aa6bc0ea-785f-4ec0-8edd-d1a403a9918f" />




