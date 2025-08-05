## Task 📋
Use the methods to see if you can calculate the SNR time series and re-weighted SNR timeseries in the following data set. This data set contains one signal and two glitches. At what times do you find peaks in the SNR timeseries? Which peaks are still present in the re-weighted SNR timeseries?

Information that may be useful:

* The signal and glitches are all placed between 100 and 120 seconds into the frame file.
* You may assume mass1 = mass2 (equal mass) and that the component mass of the signal is 32.
* Each file starts at gps time 0, and ends at gps time 128
* The channel name in each file is "H1:TEST-STRAIN"

## Code ⌨️
Here you can find the full code: [`signalConsistancy.py`](https://github.com/MrBenjaminHolmes/Gravitational-Waves/blob/main/scripts/signalConsistancy.py)
```python
file_name = 'PyCBC_T3_0.gwf'
channel_name = "H1:TEST-STRAIN"
start = 0
end = start + 128

get_file(file_name)

# Load and preprocess strain
ts = read_frame(file_name, channel_name, start, end)
ts = ts.highpass_fir(15, 512)
ts = resample_to_delta_t(ts, 1.0/2048).crop(2, 2)

# Compute PSD
psd = ts.psd(2)
psd = interpolate(psd, ts.delta_f)
psd = inverse_spectrum_truncation(psd, int(2 * ts.sample_rate), low_frequency_cutoff=15.0)

# Generate waveform
hp, _ = get_fd_waveform(approximant="IMRPhenomD",
                         mass1=32, mass2=32,
                         f_lower=20.0, delta_f=ts.delta_f)
hp.resize(len(ts.to_frequencyseries()))

# Matched filter
snr = matched_filter(hp, ts, psd=psd, low_frequency_cutoff=20)
snr = snr.crop(5, 4)

# Plot SNR
plt.plot(snr.sample_times, abs(snr.data))
plt.title("SNR")
plt.xlim(100, 120)
plt.show()

# Chi-squared test
nbins = 26
chisq = power_chisq(hp, ts, nbins, psd, low_frequency_cutoff=20.0)
chisq = chisq.crop(5, 4)
dof = nbins * 2 - 2
chisq /= dof

plt.figure(figsize=[14, 4])
plt.plot(chisq.sample_times, chisq.data)
plt.grid()
plt.title("
 Consistency test")
plt.xlim(100, 120)
plt.ylabel('
')
plt.show()


nsnr_x = newsnr(abs(snr), chisq)

# Plot the new SNR timeseries
plt.figure(figsize=[14, 4])
plt.plot(snr.sample_times, nsnr_x, label='H1')
plt.title('NewSNR Timeseries')
plt.grid()
plt.xlim(100,120)
plt.ylim(0, 15)
plt.xlabel('Time (s)')
plt.ylabel('Re-weighted Signal-to-noise')
plt.show()
```
### Explaination
Firstly we download the .gwf and condition th data filtering lower frequencies and croping any edge artefects.

Next we create a SNR and Match filter over a genereated wave with each mass at 32☉. After plotting this data we can see 3 signals appear. All clearly stick out as shown in th first result. To remove the glitches we need to perform a consistency test.

**Chi-Squared Test for Signal Consistency**

To assess how well the data matches a given waveform template, we use a **χ²-based signal consistency test**.

We divide the template waveform into `p` frequency bins, where each bin is expected to contribute equally to the total signal-to-noise ratio (SNR). We then compare the observed SNR in each bin to the expected value. If the signal is consistent with the template, each bin should contribute roughly `ρ/p` to the total SNR.

$$
\chi^2 = \sum_{i=0}^{p} \left( \rho_i - \frac{\rho}{p} \right)^2
$$

Where:
- $\rho_i$ is the SNR in the *i*-th frequency bin  
- $\rho$ is the total SNR  
- $p$ is the number of bins  

This statistic has $2p - 2$ degrees of freedom because each $\rho_i$ is complex (representing both phase components), and the total SNR is fixed by construction.

To make interpretation easier, we normalize it to get the **reduced chi-squared**:

$$
\chi_r^2 = \frac{\chi^2}{2p - 2}
$$

- If $\chi_r^2 \approx 1$: the data matches the template well (real signal or Gaussian noise).
- If $\chi_r^2 \gg 1$: the data is inconsistent with the template (likely a glitch or mismatch).

This test helps distinguish true astrophysical signals from detector noise or glitches.

#### Example
Let the **SNR** at this point be 8.

In our case, the PSD shows the power across frequencies should be equal.

| Bin | Expected % | Power Expected | Actual Power |
|-----|------------|----------------|--------------|
| 1   | 25%        | 2.0            | 2.1          |
| 2   | 25%        | 2.0            | 1.9          |
| 3   | 25%        | 2.0            | 2.0          |
| 4   | 25%        | 2.0            | 2.0          |

Since,

$$
\chi^2 = \sum_{i=1}^p \left( \rho_i - \frac{\rho}{p} \right)^2
$$

$$
\chi^2 = \sum_{i=1}^4 (\rho_i - 2)^2 = (2.1 - 2)^2 + (1.9 - 2)^2 + (2.0 - 2)^2 + (2.0 - 2)^2
$$

$$
= (0.1)^2 + (-0.1)^2 + 0^2 + 0^2 = 0.01 + 0.01 + 0 + 0 = 0.02
$$

Degrees of freedom are:

$$
dof = 2p - 2 = 2 \times 4 - 2 = 6
$$

Finally, the reduced chi-squared is:

$$
\chi^2_r = \frac{\chi^2}{dof} = \frac{0.02}{6} \approx 0.0033
$$

This low value indicates the power distribution across frequency bins is very consistent with expectations, suggesting a good signal or Gaussian noise.

## Results 📈

![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/consistancySNR.png)
![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/consistancyChi.png)
![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/consistancyReweighedSNR.png)
## Analysis 🔎
The real is signal $\approx$ 104s as shown in the $\chi_r^2$ test