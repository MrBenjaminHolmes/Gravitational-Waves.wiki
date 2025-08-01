## US Mains Interference ⚡

---

Although the instruments are designed to minimize any external signals, their incredible sensitivity means that completely eliminating all noise is nearly impossible. This is especially true for signals originating from the power grid, which can easily couple into the system.

Here, we examine the US mains electrical system, which oscillates at **60 Hz**. For comparison, the UK mains system oscillates at **50 Hz**.

- 🔴 **Red trace:** Represents the US 60 Hz mains frequency  
- 🔵 **Blue trace:** Represents the UK 50 Hz mains frequency  

<img width="620" alt="US and UK mains frequency comparison" src="https://github.com/user-attachments/assets/b001a5f3-d7a3-457a-94be-3dbdd50198d3" />

---

### Findings 🔎

The Power Spectral Density (PSD) plot, focused on the 60 Hz region, shows how each sensor picks up noise at this frequency. Among them, the `H1` and `L1` sensors provide the clearest signatures of the mains interference.

![Power Spectral Density of Electrical Mains Interference](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/electricalMainInterferencePDS.png)

---

Additionally, the spectrogram illustrates how this 60 Hz signal persists over time. This persistence indicates the noise is caused by continuous external interference—confirming it originates from man-made electrical sources rather than any astronomical event.

![Spectrogram of Electrical Mains Interference](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/electricalMainInterferenceSpec.png)

---