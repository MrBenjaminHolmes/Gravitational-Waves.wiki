# Challenge 3 🥈

## Task 📋
* Use the data file `challenge3.gwf` with channel `H1:CHALLENGE3`.
* These are real LIGO data from O2, though we've adjusted the time labels and
  added some simulated signals.
* The data contain a loud simulated signal with m1 = m2 = 10 solar masses.

1. What is the merger time of this signal?
2. What is the matched-filter SNR of this signal?

## Code ⌨️
```python
! wget https://dcc.ligo.org/public/0187/G2300818/001/challenge3.gwf

strain = read_frame('challenge3.gwf', 'H1:CHALLENGE3')
strain = strain.highpass_fir(15, 512)
strain = resample_to_delta_t(strain, 1.0/2048).crop(2, 2)
psd = strain.psd(4)
psd = interpolate(psd, strain.delta_f)
psd = inverse_spectrum_truncation(psd, int(4 * strain.sample_rate),
                                  low_frequency_cutoff=15)

hp, hc = get_td_waveform(approximant="SEOBNRv4_opt",
                     mass1=10,
                     mass2=10,
                     delta_t=strain.delta_t,
                     f_lower=15)

hp.resize(len(strain))

snr = matched_filter(hp, strain,
                     psd=psd, low_frequency_cutoff=20)

plt.plot(snr.sample_times,abs(snr))
plt.title("SNR")
plt.grid(False)
plt.xlabel("Time (s)")

nbins = 26
chisq = power_chisq(hp, strain, nbins, psd, low_frequency_cutoff=20.0)
chisq = chisq.crop(5, 4)
dof = nbins * 2 - 2
chisq /= dof

plt.figure(figsize=[14, 4])
plt.plot(chisq.sample_times, chisq.data)
plt.axhline(y=1, color='red', linestyle='--', label='y = 1')
plt.grid()
plt.title("Consistency test")
plt.show()

plt.figure(figsize=[14, 4])
plt.plot(chisq.sample_times, chisq.data)
plt.axhline(y=1, color='red', linestyle='--', label='y = 1')
plt.xlim(1624,1626)
plt.ylim(0,100)
plt.title("Consistency Signal 1")
plt.show()

plt.figure(figsize=[14, 4])
plt.plot(chisq.sample_times, chisq.data)
plt.axhline(y=1, color='red', linestyle='--', label='y = 1')
plt.xlim(2470,2474)
plt.ylim(0,100)
plt.title("Consistency Signal 2")
plt.show()

plt.figure(figsize=[14, 4])
plt.plot(chisq.sample_times, chisq.data)
plt.axhline(y=1, color='red', linestyle='--', label='y = 1')
plt.xlim(2878,2881)
plt.ylim(0,100)
plt.title("Consistency Signal 3")
plt.show()

plt.figure(figsize=[14, 4])
plt.plot(chisq.sample_times, chisq.data)
plt.axhline(y=1, color='red', linestyle='--', label='y = 1')
plt.xlim(4078,4090)
plt.ylim(0,1600)
plt.title("Consistency Signal 4")
plt.show()

rho = abs(snr)
chi_r_sq = chisq.data


newSNR_array = newsnr(rho, chi_r_sq)

times = rho.sample_times.numpy()

t_low = 2400
t_high = 2500

mask = (times >= t_low) & (times <= t_high)

rho_cropped = rho.data[mask]
times_cropped = times[mask]
newSNR_cropped = newSNR_array[mask]

# Peak detection
peakIndex = numpy.argmax(newSNR_cropped)
peakValue = newSNR_cropped[peakIndex]
peakTime = times_cropped[peakIndex]

print(f"Peak Value: {peakValue:.2f} at t = {peakTime:.3f} s")

# Plot
plt.figure(figsize=(14,4))
plt.plot(times_cropped, newSNR_cropped, label="Reweighted SNR")
plt.xlabel("Time (s)")
plt.ylabel("NewSNR")
plt.grid(True)
plt.legend()
plt.show()

```

## Results 📈
<img width="547" height="466" alt="image" src="https://github.com/user-attachments/assets/f627dd9f-fe94-4bc1-b201-2fdccfb6ba6c" />
<img width="1157" height="379" alt="image" src="https://github.com/user-attachments/assets/1e8a29fc-8faa-4bc6-97b6-a61bb2a2d301" />
<img width="1182" height="379" alt="image" src="https://github.com/user-attachments/assets/82eb391f-4781-4c18-930e-93c60fccd9b2" />
<img width="1176" height="379" alt="image" src="https://github.com/user-attachments/assets/7829db4c-ebac-474c-8c1f-2aaa70556189" />
<img width="1176" height="379" alt="image" src="https://github.com/user-attachments/assets/2010e5eb-5915-4ec0-98db-2308794c4588" />
<img width="1179" height="379" alt="image" src="https://github.com/user-attachments/assets/91fef996-ab59-4882-ae36-c3b69cb08b94" />
<img width="1162" height="383" alt="image" src="https://github.com/user-attachments/assets/10988da6-0672-406d-9607-a13fc4b271d3" />

## Answers
 
Peak Value: 29.06 at t = 2470.977 s

 
