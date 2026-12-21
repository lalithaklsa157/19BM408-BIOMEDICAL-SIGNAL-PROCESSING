# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.

# MATLAB CODE :
<img width="1051" height="1368" alt="exp12 code1" src="https://github.com/user-attachments/assets/75a6c423-8664-4f07-a152-137c0f38f8ae" />
<img width="1080" height="1361" alt="exp12 code2" src="https://github.com/user-attachments/assets/e4efd48c-4474-4317-978c-47f695cb4629" />



# OUTPUT GRAPH :
<img width="1600" height="1475" alt="exp12 output" src="https://github.com/user-attachments/assets/d7ba2c49-8f2c-433e-9ec7-3e21ebab6dc7" />


# RESULT :
<img width="1548" height="1080" alt="exp12 res" src="https://github.com/user-attachments/assets/d208d809-0bed-462d-97d5-fb0093896c7a" />



