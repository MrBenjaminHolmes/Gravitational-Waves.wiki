In this exercise I was required to make a Waveform for the _GW170817_ Event

## Task 📋

Generate and plot the waveform associated to the binary neutron star merger GW170817. Look up the [GWTC-1](https://www.google.com/url?q=https%3A%2F%2Fgwosc.org%2FGWTC-1%2F) catalog page to obtain the estimated parameters for this source.

## Data 📊
The required data from the catalog page. The `Mass` in _Solar Masses ☉_ and `Distance` in _Megaparsecs (Mpc)_

|  Data  | Value |
| ------------- | ------------- |
| Mass 1  (☉)|  1.46 |
| Mass 2 (☉)|  1.27 |
| Distance (Mpc) |  40 |

## Code ⌨️
Here you can find the full code: [`GW170817-Waveform.py`](https://github.com/MrBenjaminHolmes/Gravitational-Waves/blob/main/scripts/GW170817-Waveform)
```python
plt.figure(figsize=(10, 6))
hp,hc = get_td_waveform(approximant="IMRPhenomD",
                         mass1=1.46,
                         mass2=1.27,
                         delta_t=1.0/4096,
                         f_lower=30,
                        distance = 40
                        )
plt.plot(hp.sample_times, hp, label='Plus Polarization (hp)')
plt.plot(hc.sample_times, hc, label='Cross Polarization (hc)')
plt.legend()
plt.grid(True)
plt.xlabel('Time (s)')
plt.ylabel('Strain')
plt.show()

plt.plot(hp.sample_times, hp, label='Plus Polarization (hp)')
plt.plot(hc.sample_times, hc, label='Cross Polarization (hc)')
plt.legend()
plt.grid(True)
plt.xlim(-0.05,0)
plt.xlabel('Time (s)')
plt.ylabel('Strain')
plt.show()
```
## Results 📈

![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/GW170817-Waveform.png)
![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/GW170817-Waveform-Zoomed.png)


## Analysis 🔎

These plots illustrate how the fabric of spacetime is disturbed by the inspiral and merger of two neutron stars, as captured through gravitational waves. In the full signal plot, the dominant plus polarization (h₊) is visible over a long duration, representing the characteristic "chirp" of the waveform. When zooming into the final moments before the merger, both plus (h₊) and cross (h×) polarizations become more distinguishable. Their interference patterns reflect the stretching and squeezing of spacetime as the binary system radiates energy.