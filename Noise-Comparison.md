This exercise involved comparing the noise between to events. _GW190412_ and _GW150914_.

## Task 📋

Make an ASD around the time of an O3 event, GW190412 for L1 detector . Compare this with the ASDs around GW150914 for L1 detector. Which data have lower noise - and so are more sensitive - around 100 Hz?

## Code ⌨️
Here you can find the full code: [`noiseComparison.py`](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/scripts/noiseComparison.py)
```python
from gwpy.timeseries import TimeSeries
from pycbc.events import event_gps
import matplotlib.pyplot as plt

# -- GW190412 Data --
gw19 = event_gps('GW190412')
gw19Data = TimeSeries.fetch_open_data('L1', int(gw19)-512, int(gw19)+512, cache=True)
gw19ASD = gw19Data.asd(fftlength=4, method="median")

# -- GW150914 Data --
gw15 = event_gps('GW150914')
gw15Data = TimeSeries.fetch_open_data('L1', int(gw15)-512, int(gw15)+512, cache=True)
gw15ASD = gw15Data.asd(fftlength=4, method="median")

# Plot the ASDs
plt.loglog(gw19ASD, label='GW190412')
plt.loglog(gw15ASD, label='GW150914')
plt.legend()
plt.show()
```
## Results 📈

![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/noiseComparison.png)

## Analysis 🔎
From the plot, we can see that the blue line _(GW190412)_ lies below the orange line _(GW150914)_ around the crucial ~100 Hz frequency range, which is especially important for gravitational wave signals. This indicates that the noise level was lower during the _GW190412_ event, reflecting improved detector sensitivity and upgrades made between these two observations.