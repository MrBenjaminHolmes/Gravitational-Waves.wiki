## Binary Mass VS Strain

## Code ⌨️
Here you can find the full code: [`BinaryMassStrain.py`](https://github.com/MrBenjaminHolmes/Gravitational-Waves/blob/main/scripts/BinaryMassStrain.py)
```python
plt.figure(figsize=(10, 6))
for m in [5, 10, 30, 100]:
    hp, hc = get_td_waveform(approximant="IMRPhenomD",
                         mass1=m,
                         mass2=m,
                         delta_t=1.0/4096,
                         f_lower=30)
    
    plt.plot(hp.sample_times, hp, label='$M_{\odot 1,2}=%s$' % m)
plt.legend()
plt.grid(True)
plt.tight_layout() 
plt.xlabel('Time (s)')
plt.ylabel('Strain')
plt.show()
```
## Results 📈

![Alt text](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/StrainVsMass.png)

## Analysis 🔎
This Plot can show us alot about how binarys act. Firstly and most obviously the larger the mass of the binary system the larger the strain on spacetime. Additionally larger merges result in a shorter wave duration. Finally the graph shows us how more massive binaries merge more slowly and radiate at lower frequencies.