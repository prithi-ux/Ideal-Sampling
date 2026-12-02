# Ideal, Natural, & Flat-top -Sampling
# Aim
Write a simple Python program for the construction and reconstruction of ideal, natural, and flattop sampling.
# Tools required
# Program
```
```import numpy as np
import matplotlib.pyplot as plt

# Parameters
fm = 5
fs = 50
T = 1/fs
t = np.linspace(0, 1, 2000)

# Original message signal
x = np.sin(2*np.pi*fm*t)

# Sampling instants
ts = np.arange(0, 1, T)
xs = np.sin(2*np.pi*fm*ts)

# Pulse width
pw = 0.008

# Ideal sampling using sinc interpolation
ideal = np.zeros_like(t)
for i in range(len(ts)):
    ideal += xs[i] * np.sinc((t-ts[i])/T)

# Natural sampling
natural = np.zeros_like(t)
for i in range(len(ts)):
    mask = (t >= ts[i]) & (t < ts[i]+pw)
    natural[mask] = np.sin(2*np.pi*fm*t[mask])

# Flat-top sampling
flattop = np.zeros_like(t)
for i in range(len(ts)):
    mask = (t >= ts[i]) & (t < ts[i]+pw)
    flattop[mask] = xs[i]

# Reconstruction
reconstructed = ideal

# Plot all waveforms
plt.figure(figsize=(12, 14))

plt.subplot(5,1,1)
plt.plot(t,x)
plt.title("Original Message Signal")
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")
plt.grid()

plt.subplot(5,1,2)
plt.stem(ts,xs)
plt.title("Ideal Sampling")
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")
plt.grid()

plt.subplot(5,1,3)
plt.plot(t,natural)
plt.title("Natural Sampling")
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")
plt.grid()

plt.subplot(5,1,4)
plt.plot(t,flattop)
plt.title("Flat-top Sampling")
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")
plt.grid()

plt.subplot(5,1,5)
plt.plot(t,x,label="Original Signal")
plt.plot(t,reconstructed,'--',label="Reconstructed Signal")
plt.title("Signal Reconstruction")
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")
plt.legend()
plt.grid()

plt.tight_layout()
plt.show()```
```
Attach the output waveform
```
<img width="1478" height="676" alt="image" src="https://github.com/user-attachments/assets/3a52ce66-69d0-4832-b81e-600e16193fa6" />

```
Attach the output waveform
```
<img width="1474" height="695" alt="image" src="https://github.com/user-attachments/assets/2f1400e4-cd1f-4560-9670-aeceb343f6c8" />
<img width="1479" height="372" alt="image" src="https://github.com/user-attachments/assets/3dbc236d-682a-44fb-8493-73808d358ae6" />

