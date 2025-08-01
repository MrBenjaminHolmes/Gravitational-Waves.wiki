This exercise involved comparing the noise between to events. _GW190412_ and _GW150914_.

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
### Results 📈

![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/noiseComparison.png)

As you can see the blue line representing the  _GW190412_ is lower than the _GW150914_. This means the _GW190412_ is better around the important 100Hz range which is common for gravitational waves. This also shows the improvments made by the instruments between the two events