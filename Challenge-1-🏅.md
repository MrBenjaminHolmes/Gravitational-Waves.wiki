# Challenge 1 🏅

## Task 📋
Identify a loud binary black hole signal in white, Gaussian noise.

* Use the data file `challenge1.gwf`. The channel name is `H1:CHALLENGE1`.
* The data are white, Gaussian noise containing a simulated BBH signal.

1. Load the data into memory. What are the sampling rate and duration of the data?
2. Plot the data in the time-domain.
3. Plot a spectrogram (or q-transform) of the data, and try to identify the signal.
4. What is the time of the merger?

## Code ⌨️
```python
def get_file(fname):
    url = f"https://raw.githubusercontent.com/MrBenjaminHolmes/Gravitational-Waves/main/SampleData/challengeData/{fname}"
    urllib.request.urlretrieve(url, fname)
    print(f'Getting: {url}')

file_name = 'challenge1.gwf'
channel_name = "H1:CHALLENGE1"
start = 0
end = start + 128

get_file(file_name)


# Load and preprocess strain
ts = read_frame(file_name, channel_name, start, end)

sampling_rate = 1.0 / ts.delta_t
print(f"Sampling rate: {sampling_rate} Hz")

duration = ts.duration  # in seconds
print(f"Duration: {duration} seconds")

ts = ts.highpass_fir(15, 512)
ts = resample_to_delta_t(ts, 1.0/2048).crop(2, 2)

plt.figure()
plt.plot(ts.sample_times, ts.data)
plt.xlabel("Time (s)")
plt.ylabel("Strain")
plt.title("Strain Time Series")
plt.show()

time, frequency, power = ts.whiten(4, 4).qtransform(.001, logfsteps=100, qrange=(4, 20), frange=(25, 500))
power_sqrt = power**0.5

plt.figure(figsize=(10, 6))
plt.pcolormesh(time, frequency, power_sqrt, vmin=1, vmax=6, shading = "auto")
plt.yscale('log')
plt.xlabel('Time (s)')
plt.ylabel('Frequency (Hz)')
plt.title('Q-Transform of Challenge.gwf')
plt.xlim(65-2,65+4)
plt.colorbar(label='Normalized energy')
plt.show()
```

## Results 📈

<img width="576" height="466" alt="rawDataC1" src="https://github.com/user-attachments/assets/2751c498-a1e1-44f8-850d-50841263b772" />
<img width="817" height="558" alt="qTransformC1" src="https://github.com/user-attachments/assets/89e4bdcd-8e45-46db-9bcd-7cee4bae410b" />

## Analysis 🔎

1. Our code finds;
`Sampling rate: 4096.0 Hz`
`Duration: 128.0 seconds`

4. As Shown in the Q-Transform the Merger Begins at 65 seconds 
