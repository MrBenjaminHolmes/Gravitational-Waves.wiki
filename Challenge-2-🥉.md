# Challenge 2 🥉

## Task 📋
Signal in colored, Gaussian noise.

* Use the data file `challenge2.gwf`, with channel name `H1:CHALLENGE2`.
* The data contain a BBH signal with m1 = m2 = 30 solar masses, spin = 0.

1. What is the approximative time of the merger? (Hint: a plot of the q-transform could help)
2. Generate a time-domain template waveform using approximate `SEOBNRv4_opt`.
   with the same parameters as above. Plot this waveform.
3. Calculate a PSD of the data, and plot this on a log-log scale.
   Use axes ranging from 20 Hz up to the Nyquist frequency.
4. Use the template waveform and PSD to calculate the SNR time series. Plot the SNR time-series.
5. What is the matched filter SNR of the signal?

## Code ⌨️
```python
mass=30

file_name = 'challenge2.gwf'
channel_name = "H1:CHALLENGE2"
start = 0
end = start + 128

get_file(file_name)
ts = read_frame(file_name, channel_name, start, end)

#Condition data
ts = ts.highpass_fir(15, 512)
ts = resample_to_delta_t(ts, 1.0/2048).crop(2, 2)

# Q-transform
time, frequency, power = ts.whiten(4, 4).qtransform(
    .001, logfsteps=100, qrange=(4, 20), frange=(25, 500)
)
power_sqrt = power**0.5

plt.figure(figsize=(10, 6))
plt.pcolormesh(time, frequency, power_sqrt, vmin=1, vmax=6, shading="auto")
plt.yscale('log')
plt.xlabel('Time (s)')
plt.ylabel('Frequency (Hz)')
plt.title('Q-Transform of Challenge.gwf')
plt.colorbar(label='Normalized energy')
plt.xlim(49 - 1, 49 + 2)
plt.show()

hp, hc = get_td_waveform(approximant="SEOBNRv4",
                         mass1=mass,
                         mass2=mass,
                         delta_t=ts.delta_t,
                         f_lower=20)

plt.plot(hp)
plt.plot(hc)
plt.show()

hp.resize(len(ts))

psd = ts.psd(4)
psd = interpolate(psd,  ts.delta_f)
psd = inverse_spectrum_truncation(psd, int(4 *  ts.sample_rate),
                                  low_frequency_cutoff=15)

snr = matched_filter(hp,ts,
                      psd=psd, low_frequency_cutoff=20)
snr = snr.crop(4 + 4, 4)

plt.figure()
plt.plot(snr.sample_times, abs(snr))
plt.xlabel("Time (s)")
plt.ylabel("SNR")
plt.show()

maxIndex=  numpy.argmax(snr)
peak = snr.data[maxIndex]

print("Peak SNR:" , peak)
```

## Results 📈

<img width="817" height="558" alt="q-transform" src="https://github.com/user-attachments/assets/9334c07e-43bf-42e8-b9fd-ecf063297191" />
<img width="557" height="437" alt="generated wave form" src="https://github.com/user-attachments/assets/2bc5998c-ae28-431d-9259-392d4f9c94cc" />
<img width="573" height="443" alt="SNR" src="https://github.com/user-attachments/assets/46948317-9829-4b63-aaa7-0385c528518b" />

 
