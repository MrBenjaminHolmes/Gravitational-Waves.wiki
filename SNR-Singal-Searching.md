## Task 📋
Calculate the SNR time series in the following data sets. What is the SNR of each signal? Which template matched best to which data?

Information that may be useful:

Signals are all placed between 100 and 120 seconds into the frame file.
You may assume mass1 = mass2 (equal mass) and that each component mass is one of 15, 30, or 45.
Each file starts at gps time 0, and ends at gps time 128
The channel name in each file is "H1:TEST-STRAIN"

## Code ⌨️
Here you can find the full code: [`SNRSignalSearch.py`](https://github.com/MrBenjaminHolmes/Gravitational-Waves/blob/main/scripts/SNRSignalSearch.py)
```python
def get_file(fname):
    url = f"https://raw.githubusercontent.com/MrBenjaminHolmes/Gravitational-Waves/main/SampleData/2.22/{fname}"
    urllib.request.urlretrieve(url, fname)
    print(f'Getting: {url}')

files = ['PyCBC_T2_0.gwf', 'PyCBC_T2_1.gwf', 'PyCBC_T2_2.gwf']
channel_name = "H1:TEST-STRAIN"
start = 0
end = start + 128
conditionedData = []
fig, axs = plt.subplots(len(files), 1, figsize=(10, 7), sharex=True)

for i, file_name in enumerate(files):
    get_file(file_name)
    ts = read_frame(file_name, channel_name, start, end)
    ts  = highpass(ts ,15)
    ts  = resample_to_delta_t(ts ,1/2048)
    ts = ts.crop(2,2) 
    conditionedData.append([file_name,ts])
    axs[i].plot(ts.sample_times, ts.data)
    axs[i].set_title(f"{file_name}")
    axs[i].grid(False)
    axs[i].set_ylabel("Strain")

axs[-1].set_xlabel("Time (s)")
plt.tight_layout()

plt.show()

masses = [15, 30, 45]

for i, strain_data in enumerate(conditionedData):
    fig, axs = plt.subplots(1, len(masses), figsize=(15, 5), sharey=True)
    fig.suptitle(strain_data[0])
    
    print(f"------------- {strain_data[0]} -------------")
    
    for j, mass in enumerate(masses):
        # Create PSD
        psd = strain_data[1].psd(4)
        psd = interpolate(psd,  strain_data[1].delta_f)
        psd = inverse_spectrum_truncation(psd, int(4 *  strain_data[1].sample_rate),
                                          low_frequency_cutoff=15)

        # Create Event Template
        hp, hc = get_td_waveform(approximant="SEOBNRv4_opt",
                                 mass1=mass,
                                 mass2=mass,
                                 delta_t= strain_data[1].delta_t,
                                 f_lower=20)

        # Resize waveform vector to match data length
        hp.resize(len( strain_data[1]))

        # Matched filter
        snr = matched_filter(hp,strain_data[1],
                             psd=psd, low_frequency_cutoff=20)
        snr = snr.crop(4 + 4, 4)

        peak = abs(snr).numpy().argmax()
        snrp = snr[peak]
        time = snr.sample_times[peak]

        axs[j].plot(snr.sample_times, abs(snr))
        axs[j].set_title(f'Mass = {mass}')
        axs[j].set_xlabel('Time (s)')
        if j == 0:
            axs[j].set_ylabel('SNR')

        print(f"Signal at {time}s with SNR {abs(snrp)} using mass {mass}")

    plt.tight_layout(rect=[0, 0.03, 1, 0.95])
    plt.show()
```
## Results 📈

![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/PyCBC_T2_0-SNR.png)
```
------------- PyCBC_T2_0.gwf -------------
Signal at 102.052734375s with SNR 5.590479771081665 using mass 15
Signal at 104.15673828125s with SNR 8.954908277088691 using mass 30
Signal at 104.60791015625s with SNR 12.867380075968004 using mass 45
```

![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/PyCBC_T2_1-SNR.png)
```
------------- PyCBC_T2_1.gwf -------------
Signal at 115.0439453125s with SNR 9.005419121776077 using mass 15
Signal at 117.15234375s with SNR 21.912539641464434 using mass 30
Signal at 117.60205078125s with SNR 15.990413721148398 using mass 45
```
![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/PyCBC_T2_2-SNR.png)
```
------------- PyCBC_T2_2.gwf -------------
Signal at 98.03515625s with SNR 9.132225532462627 using mass 15
Signal at 99.9853515625s with SNR 5.187664678465255 using mass 30
Signal at 61.20361328125s with SNR 4.579880219845696 using mass 45
```

## Analysis 🔎
These plots illustrate the **Signal-to-Noise Ratio** (SNR) for gravitational wave data conditioned from different files, matched against templates generated for three different solar masses (15, 30, and 45 solar masses).

The SNR measures how well the template waveform matches the actual strain data recorded by the detector. Higher SNR values indicate a stronger match, implying that the corresponding mass value is more likely to represent the true parameters of the gravitational wave source.These Plots tell us which Solar Mass best fits the Graviational Waves.

The first file, `PyCBC_T2_0`, matched most clearly to the 45☉ <br>
The second file, `PyCBC_T2_1`, matched most clearly to the 30☉ <br>
The third file, `PyCBC_T2_2`, matched most clearly to the 15☉ 