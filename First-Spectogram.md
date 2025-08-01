In this exercise I was required to make a spectogram for the _GW170817_ Event

## Task 📋

Make a spectrogram of data for 10 minutes around the _GW170817 _detection for the LIGO-Livingston detector

## Code ⌨️
Here you can find the full code: [`Spectogram.py`](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/scripts/Spectogram.py)
```python
gps = event_gps("GW170817")
ldata = TimeSeries.fetch_open_data("L1", gps - 300, gps + 300, cache=True)
specgram = ldata.spectrogram2(fftlength=4, overlap=2, window='hann') ** (0.5)
plot = specgram.plot();

ax = plot.gca()
ax.set_yscale('log')
ax.set_ylim(10, 1400)
ax.colorbar(
    clim=(1e-24, 1e-20),
    norm="log",
    label=r"Strain noise [$1/\sqrt{\mathrm{Hz}}$]",
)

```
## Results 📈

![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/firstSpectogram.png)

## Analysis 🔎

The spectrogram shows us a clear vertical streak around ~5 minutes, which corresponds to the GW170817 signal — the first confirmed detection of gravitational waves from the merger of two neutron stars. This chirp-like signal rises in frequency over a short duration, starting below 30 Hz and extending up to several hundred Hz, characteristic of a long inspiral followed by merger.

In addition to the signal itself, we also observe background noise consistently across the full 10-minute window. This noise originates from a combination of sources, including:

* Seismic noise at low frequencies (below ~30 Hz)

* Thermal and instrumental noise at mid-to-high frequencies

* Environmental interference, most notably a persistent horizontal line at ~60 Hz, which is due to electrical mains power in the United States. This line is clearly visible and does not vary with time, indicating its instrumental (non-astrophysical) origin. (_For more information on this view_: [Interference Page](../Interference))