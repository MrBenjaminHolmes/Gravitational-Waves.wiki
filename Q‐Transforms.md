The Making of the GW170814 Event - from two [merging black holes](https://en.wikipedia.org/wiki/GW170814)
## Task 📋

* Download the data for all detectors involved with the GW170814 detection. Which detectors registered this event?
* Generate a Q-scan for the data in each detector. (Hint: try using a much smaller time range and Q-range than you did for GW170817)
## Code ⌨️
Here you can find the full code: [`GW170814-Q-Tranform.py`](https://github.com/MrBenjaminHolmes/Gravitational-Waves/blob/main/scripts/GW170814-Q-Transform.py)
```gps = event_gps("GW170814")
segment = (int(gps) - 5, int(gps) + 2)
hData = TimeSeries.fetch_open_data('H1', *segment, verbose=True, cache=True)
lData = TimeSeries.fetch_open_data('L1', *segment, verbose=True, cache=True)
vData = TimeSeries.fetch_open_data('V1', *segment, verbose=True, cache=True)

hq = hData.q_transform(frange=(30, 400), qrange=(4, 20), outseg=(gps-0.2, gps+0.2))
lq = lData.q_transform(frange=(30, 400), qrange=(4, 20), outseg=(gps-0.2, gps+0.2))
vq = vData.q_transform(frange=(30, 400), qrange=(4, 20), outseg=(gps-0.2, gps+0.2))

hq_plot = hq.abs()**0.5
lq_plot = lq.abs()**0.5
vq_plot = vq.abs()**0.5

#-----------Graphing Data-----------#
fig, ax = plt.subplots(ncols=3, figsize=(15, 5), sharey=True)

xt_h = hq_plot.times.value - gps
xt_l = lq_plot.times.value - gps
xt_v = vq_plot.times.value - gps

im0 = ax[0].pcolormesh(xt_h, hq_plot.frequencies.value, hq_plot.value.T, vmin=1, vmax=5)
im1 = ax[1].pcolormesh(xt_l, lq_plot.frequencies.value, lq_plot.value.T, vmin=1, vmax=5)
im2 = ax[2].pcolormesh(xt_v, vq_plot.frequencies.value, vq_plot.value.T, vmin=1, vmax=5)

# Axis formatting
ax[0].set_title('H1')
ax[1].set_title('L1')
ax[2].set_title('V1')

ax[1].set_xlabel("Time [s]")

for a in ax:
    a.set_yscale('log')

ax[0].set_ylabel('Frequency [Hz]')


cbar = fig.colorbar(im2, ax=ax[2], pad=0.02)
cbar.set_label('Normalized energy')

fig.subplots_adjust(wspace=0.05)
plt.suptitle("Q-Transforms of GW170814 (H1, L1, V1)", fontsize=14)
plt.show()
#---------------------------------------#
```
## Results 📈

![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/GW170814-Q-Transform.png)


## Analysis 🔎
As shown in the Q-Transform plots all three detectors— `L1 (Livingston)`,` H1 (Hanford)`, and `Virgo`—recorded the strain gravitational-wave signal from the black hole merger GW170814. The `L1` Livingston Detector was the first to detect the signal followed by the _H1_ station then finally Virgo with a weaker but still clear signal.  The differences in signal strength reflect each detector’s sensitivity and orientation relative to the source.