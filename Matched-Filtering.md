This is the basics of Matched Filtering. ALthough I am only using a basic Gaussian Noise with one template it can pick up a signal burried in the noise.

## Task 📋

Recreate a Matched Filtering 

## Code ⌨️
Here you can find the full code: [`MatchedFiltering.py`](https://github.com/MrBenjaminHolmes/Gravitational-Waves/blob/main/scripts/MatchedFiltering.py)
```python
# Define Sample Properties
sample_rate = 1024
data_length = 1024

# Generate Signal
hp1, _ = get_td_waveform(approximant="IMRPhenomD",
                         mass1=10,
                         mass2=10,
                         delta_t=1.0/sample_rate,
                         f_lower=25)
hp1 = hp1 / max(numpy.correlate(hp1, hp1, mode='full'))**0.5

#Injection Time
fixed_time = 500
waveform_start = int(fixed_time * sample_rate)

# Create sample PSD
flow = 10.0
delta_f = 1.0 / 128
flen = int(sample_rate / (2 * delta_f)) + 1
psd = pycbc.psd.aLIGOZeroDetHighPower(flen, delta_f, flow)

# Generate Fake Noise from PSD
delta_t = 1.0 / sample_rate
ts = pycbc.noise.noise_from_psd(data_length*sample_rate, delta_t, psd, seed=127)

# Inject FAKE event into code
ts[waveform_start:waveform_start+len(hp1)] += hp1.numpy() * 1E-20

# PSD's for Whittening
flow = 10.0
delta_f = 1.0 / data_length
flen = int(sample_rate / (2 * delta_f)) + 1
psd_td = pycbc.psd.aLIGOZeroDetHighPower(flen, delta_f, 0)

delta_f = sample_rate / float(len(hp1))
flen = int(sample_rate / (2 * delta_f)) + 1
psd_hp1 = pycbc.psd.aLIGOZeroDetHighPower(flen, delta_f, 0)

# Avoding NaNs and 0 Division
psd_td[0] = psd_td[1]
psd_td[len(psd_td) - 1] = psd_td[len(psd_td) - 2]
psd_hp1[0] = psd_hp1[1]
psd_hp1[len(psd_hp1) - 1] = psd_hp1[len(psd_hp1) - 2]

# Whitten the Noise and the Waveform
data_whitened = (ts.to_frequencyseries() / psd_td**0.5).to_timeseries()
hp1_whitened = (hp1.to_frequencyseries() / psd_hp1**0.5).to_timeseries() * 1E-21

# Create NumPy Arrays for Data

hp1n = hp1_whitened.numpy()
datan = data_whitened.numpy()
cross_correlation = numpy.zeros([len(datan)-len(hp1)])

# Slide Template Across Sample
for i in range(len(datan) - len(hp1n)):
    cross_correlation[i] = (hp1n * datan[i:i+len(hp1n)]).sum() # Calulcate Product


# Plotting
plt.figure()
times = numpy.arange(len(datan) - len(hp1n)) / float(sample_rate)
plt.plot(times, cross_correlation)
plt.plot([waveform_start/float(sample_rate), waveform_start/float(sample_rate)],
           [(min(cross_correlation))*1.1,(max(cross_correlation))*1.1],'r:')
plt.xlabel('Time (s)')
plt.ylabel('Cross-correlation')
plt.show()
```
### Explaination
This code took me ages to wrap my head around and get correct. Firstly We setup the basic paremeters for our sample, `sample_rate` and `data_legnth`. Following this we declare the injection time which is the time in which the singal is planted and where we should expect to see a peak in out filter.

Next we create a fake event using `get_td_waveform` and generate a PSD which simulates the noise of a LIGO using `psd = pycbc.psd.aLIGOZeroDetHighPower(flen, delta_f, flow)` This acts as a refernce for the next step.

We then generate some fake noise based on the previous PSD. This noise now represents the output of a LIGO detector. 
We then inject the **simulated gravitational wave signal** (our template waveform `hp1`) into the fake noise at the predetermined injection time (`fixed_time`). This simulates a real gravitational wave signal buried in detector noise.

Next, we prepare for matched filtering by **whitening** both the noisy data and the template waveform. Whitening means dividing their frequency components by the square root of the PSD, which flattens the noise spectrum and improves the filter’s sensitivity.

To avoid numerical issues, we adjust the PSD arrays to eliminate zeros or NaNs at the edges.

The core matched filtering happens in the loop where the whitened template is **slid across the whitened noisy data**, calculating the cross-correlation (dot product) at each time shift. This measures how well the template matches the data at every time step.

Finally, we **plot the cross-correlation output** over time. A clear peak at the injection time indicates successful detection of the buried signal. 


## Results 📈

![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/MatchedFiltering.png)

## Analysis 🔎
As we can see the program picked out the hidden signal. This is obviously just a basic program, in practice it is much more complex with more wave templates (approximations) used, however the basic concept is correct.

## Further Results 📊
![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/TimeSeriesHistogram.png)<br>
![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/CrossCorrelation.png)

These histograms show the distributions of the whitened noise and the cross-correlation output, respectively. Both approximate a Gaussian distribution, confirming that the whitening and matched filtering process is working as intended. The Gaussian nature means standard Gaussian statistics can be used to 
further analyse the whitened data.

```python
#Order Cross-Correlation in Size
peak_index = numpy.argmax(numpy.abs(cross_correlation))
peak_time = times[peak_index]
peak_value = cross_correlation[peak_idx]

print("Signal Location: ",peak_time,"S")

signal_value = numpy.abs(peak_val)/numpy.std(cross_correlation)
print("Signal Value:", signal_value)
```

Finally I located the peak using the cross correlation data and computed a SNR value for the signal

$\displaystyle \text{SNR} = \frac{|\text{peak}|}{\sigma_{\text{cross}}}$