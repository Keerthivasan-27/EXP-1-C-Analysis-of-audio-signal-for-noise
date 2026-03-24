# EXP-1-C-Analysis-of-audio-signal-for-noise
# Analysis-of-audio-signal-for-noise
# AIM
 To alysis-of-audio-signal-for-noise.
 # apparatus Required
 Google Colab
 # program
 ```
# Step 1: Upload audio file
from google.colab import files
uploaded = files.upload()
filename = list(uploaded.keys())[0]
print("File uploaded:", filename)

# Step 2: Import libraries
import numpy as np
import matplotlib.pyplot as plt
from scipy.io import wavfile
from scipy.signal import butter, lfilter, spectrogram
from IPython.display import Audio

# Step 3: Read audio (works for WAV)
fs, x = wavfile.read(filename)

# Convert to mono if stereo
if len(x.shape) == 2:
    x = x.mean(axis=1)

# Normalize
x = x / np.max(np.abs(x))

print("Sampling Rate:", fs)
print("Duration:", len(x)/fs, "seconds")

# Step 4: Time-domain plot
t = np.arange(len(x)) / fs
plt.figure(figsize=(10,4))
plt.plot(t, x)
plt.title("Time Domain Signal (Noisy Audio)")
plt.xlabel("Time (seconds)")
plt.ylabel("Amplitude")
plt.grid()
plt.show()

# Step 5: FFT (Frequency Analysis)
N = len(x)
X = np.fft.fft(x)
freqs = np.fft.fftfreq(N, 1/fs)
half_N = N // 2

plt.figure(figsize=(10,4))
plt.plot(freqs[:half_N], np.abs(X[:half_N]))
plt.title("Frequency Spectrum (Noisy Audio)")
plt.xlabel("Frequency (Hz)")
plt.ylabel("Magnitude")
plt.grid()
plt.show()

# Step 6: Spectrogram (Noise Visualization)
f, t_spec, Sxx = spectrogram(x, fs)
plt.figure(figsize=(10,5))
plt.pcolormesh(t_spec, f, 10*np.log10(Sxx+1e-10), shading='gouraud')
plt.title("Spectrogram (Noisy Audio)")
plt.ylabel("Frequency (Hz)")
plt.xlabel("Time (seconds)")
plt.colorbar(label="Intensity (dB)")
plt.show()

# Step 7: Basic Noise Filtering (Low-pass Butterworth filter)
def butter_lowpass(cutoff, fs, order=5):
    nyq = 0.5 * fs
    normal_cutoff = cutoff / nyq
    b, a = butter(order, normal_cutoff, btype='low', analog=False)
    return b, a

def lowpass_filter(data, cutoff, fs, order=5):
    b, a = butter_lowpass(cutoff, fs, order=order)
    y = lfilter(b, a, data)
    return y

cutoff_freq = 3000  # Hz, adjust as needed
x_filtered = lowpass_filter(x, cutoff_freq, fs)

# Step 8: Compare original vs filtered
plt.figure(figsize=(10,4))
plt.plot(t, x, label="Original (Noisy)", alpha=0.6)
plt.plot(t, x_filtered, label="Filtered", alpha=0.8)
plt.legend()
plt.title("Noise Reduction Comparison")
plt.xlabel("Time (seconds)")
plt.ylabel("Amplitude")
plt.grid()
plt.show()

# Step 9: FFT of filtered signal
Xf = np.fft.fft(x_filtered)
plt.figure(figsize=(10,4))
plt.plot(freqs[:half_N], np.abs(Xf[:half_N]))
plt.title("Frequency Spectrum (Filtered)")
plt.xlabel("Frequency (Hz)")
plt.ylabel("Magnitude")
plt.grid()
plt.show()

# Step 10: Spectrogram of filtered signal
f_f, t_f, Sxx_f = spectrogram(x_filtered, fs)
plt.figure(figsize=(10,5))
plt.pcolormesh(t_f, f_f, 10*np.log10(Sxx_f+1e-10), shading='gouraud')
plt.title("Spectrogram (Filtered Audio)")
plt.ylabel("Frequency (Hz)")
plt.xlabel("Time (seconds)")
plt.colorbar(label="Intensity (dB)")
plt.show()

# Step 11: Audio playback
print("Original Audio:")
display(Audio(x, rate=fs))
print("Filtered Audio:")
display(Audio(x_filtered, rate=fs))
```
# output
<img width="515" height="234" alt="image" src="https://github.com/user-attachments/assets/099baa5f-8a06-4dea-8842-cdb33a73c9d3" />
<img width="523" height="233" alt="image" src="https://github.com/user-attachments/assets/166d7b57-b1fa-4548-9e7f-39d6173f3b0b" />
<img width="483" height="271" alt="image" src="https://github.com/user-attachments/assets/caaefa99-c6bc-498a-84a6-88e38d035292" />

<img width="566" height="257" alt="image" src="https://github.com/user-attachments/assets/8a2e401d-c7d3-44d6-b0db-15e5e60bc792" />

<img width="492" height="219" alt="image" src="https://github.com/user-attachments/assets/61deeec7-a3b3-41c5-9af0-475a4405346e" />
<img width="574" height="245" alt="image" src="https://github.com/user-attachments/assets/8bc46422-3929-401f-ae79-17ddb9b297f1" />




# result 

Analysis-of-audio-signal-for-noise is succesfuly verified




 
