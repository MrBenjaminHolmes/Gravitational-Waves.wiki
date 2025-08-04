
## Task 📋

Isolate and subtract a signal from an Event

## Code ⌨️
Here you can find the full code: [`signalSubtraction.py`](https://github.com/MrBenjaminHolmes/Gravitational-Waves/blob/main/scripts/MatchedFiltering.py)
```python
#Get Merger Raw Signal
merger = Merger("GW150914")
strain = merger.strain("H1")

#Remove Low Frequencies with a Highpass
strain = highpass(strain,15)
#Resample data
strain = resample_to_delta_t(strain,1/2048)
#Crop Start and End Peaks
strain = strain.crop(2, 2)

plt.plot(strain.sample_times, strain)
plt.title("Raw Data")
plt.grid(False)
plt.xlabel('Time (s)')
plt.show()

#Create PSD
psd = strain.psd(4)
psd = interpolate(psd, strain.delta_f)
psd = inverse_spectrum_truncation(psd, int(4 * strain.sample_rate),
                                  low_frequency_cutoff=15)

#Create Event Template
hp, hc = get_td_waveform(approximant="SEOBNRv4_opt",
                     mass1=36,
                     mass2=36,
                     delta_t=strain.delta_t,
                     f_lower=20)

# Resize the Waveform Vector to match our data
hp.resize(len(strain))

snr = matched_filter(hp, strain,
                     psd=psd, low_frequency_cutoff=20)

snr = snr.crop(4 + 4, 4)
plt.plot(snr.sample_times,abs(snr))
plt.title("SNR")
plt.grid(False)
plt.xlabel("Time (s)")
plt.ylabel("Signal-to-Noise")
plt.show()

peak = abs(snr).numpy().argmax()
snrp = snr[peak]
time = snr.sample_times[peak]

print("We found a signal at {}s with SNR {}".format(time, abs(snrp)))

dt = time-strain.start_time
aligned = hp.cyclic_time_shift(dt)

#Scale so SNR=1 in the Data
aligned /= sigma(aligned, psd=psd, low_frequency_cutoff=20.0)

aligned = (aligned.to_frequencyseries() * snrp).to_timeseries()
aligned.start_time = strain.start_time


white_data = (strain.to_frequencyseries() / psd**0.5).to_timeseries()
white_template = (aligned.to_frequencyseries() / psd**0.5).to_timeseries()

#Highpass and Lowpass on Both
white_data = white_data.highpass_fir(30, 512).lowpass_fir(300, 512)
white_template = white_template.highpass_fir(30, 512).lowpass_fir(300, 512)

#Select the time around the merger
white_data = white_data.time_slice(merger.time-.2, merger.time+.1)
white_template = white_template.time_slice(merger.time-.2, merger.time+.1)


plt.figure(figsize=[15, 3])
plt.plot(white_data.sample_times, white_data, label="Data")
plt.plot(white_template.sample_times, white_template, label="Template")
plt.grid(False)
plt.title("Template VS Data")
plt.legend()
plt.show()

subtracted = strain-aligned


for data, title in [(strain, 'Original H1 Data'),
                    (subtracted, 'Signal Subtracted from H1 Data')]:
                      time,frequency,power = data.whiten(4, 4).qtransform(.001, logfsteps=100, qrange=(8, 8), frange=(20, 512))
                      plt.figure(figsize=[15, 3])
                      plt.pcolormesh(time,frequency,power**0.5, vmin=1, vmax=6, shading='auto')
                      plt.title(title)
                      plt.yscale('log')
                      plt.xlabel('Time (s)')
                      plt.ylabel('Frequency (Hz)')
                      plt.xlim(merger.time - 2, merger.time + 1)
                      plt.show()
```
### Explaination
The script begins by retrieving the raw strain data for GW150914. To clean the signal, a high-pass filter is applied to remove low-frequency noise, and the data is resampled to a uniform time step. The beginning and end of the dataset are cropped to eliminate edge artifacts.

Next, a **Power Spectral Density (PSD)** is calculated to model the detector's noise characteristics.

A theoretical gravitational wave template is then generated using the `SEOBNRv4_opt` approximant, which models the signal from two black holes, each 36 solar masses. This template is resized to match the length of the observed data.

Matched filtering is then performed, comparing the template against the data using the PSD. This results in a **Signal-to-Noise Ratio (SNR)** time series, which indicates the strength of the match over time. The code identifies the peak SNR, which corresponds to the most likely time of the gravitational wave event.

To align the template with the detected signal, the waveform is time-shifted and scaled so that it has the same amplitude (SNR) as the observed signal. Both the template and data are then whitened—this flattens the noise spectrum—and filtered again.

The script then visually compares the whitened, filtered data and template to verify how well they match near the time of merger. Following this, the matched template is subtracted from the original data.

Finally, the script generates time-frequency spectrograms (via **Q-transforms**) for both the original and signal-subtracted data. These spectrograms help visualize how effectively the gravitational wave signal was isolated and removed.

## Results 📈
![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/SubRawData.png)
![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/SubSNR.png)
<br>
![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/SubComparison.png)
<br>
![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/SubOriginalQTransform.png)
![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/SubSubtractedQTransform.png)
## Analysis 🔎
As is clear by the last two **Q-Transforms** we succesfully identified and subtracted the signal from the data
