Infering unknown data from a wave

# First Model

## Code ⌨️
```python
url = "https://raw.githubusercontent.com/MrBenjaminHolmes/Gravitational-Waves/main/SampleData/3.1/toy_model.csv"
filename, _ = urllib.request.urlretrieve(url)
print(f'Getting: {url}')

time, yobs = numpy.genfromtxt(filename, delimiter=",").T

fig, ax = plt.subplots()
ax.plot(time, yobs)
ax.set(xlabel="Time [s]", ylabel="Observed y values [arb. units]")
plt.show()

def model_Ms(time, freq, alpha):
    return numpy.exp(-(time/alpha)**2) * numpy.sin(2*numpy.pi*time*freq)

likelihood_Ms = bilby.core.likelihood.GaussianLikelihood(time, yobs, model_Ms, sigma=0.1)

##Set Alpha and Freq Bounds
priors_Ms = dict(
    freq=bilby.core.prior.Uniform(0, 5),
    alpha=bilby.core.prior.Uniform(0, 1)
)

result_Ms = bilby.run_sampler(
    likelihood_Ms,
    priors_Ms,
    label="model_Ms",
    outdir="toy_model",
    clean=True,
    sampler="bilby_mcmc",
    nsamples=1000,
    verbose = False,
    L1steps=1,
)

result_Ms.plot_corner()
```

## Formula 🧮

This is a basic model described as: 

$$
M(s) = e^{-\left(\frac{t}{\alpha}\right)^2} \cdot \sin(2\pi f t)
$$

This consists of 2 unknows: 
$$f$$ `frequency` and $${\alpha}$$ `alpha`

Essentially the model is made up from a bell curve and a sin wave multiplied together.

## Results 📈
![MsCorner](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/MsCorner.png)
![MsFit](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/MsFit.png)

# Second Model

## Code ⌨️
```python
def model_Mt(time,alpha, freq, df):
  return numpy.exp(-(time/alpha)**2) * numpy.sin(2*(numpy.pi)*(freq+df*time)*time)

likelihood_Mt = bilby.core.likelihood.GaussianLikelihood(time, yobs, model_Mt, sigma=0.1)

##Set Alpha and Freq Bounds
priors_Mt = dict(
    freq=bilby.core.prior.Uniform(0, 5),
    alpha=bilby.core.prior.Uniform(0.01, 1),
    df=bilby.core.prior.Uniform(-5, 5)
)

result_Mt = bilby.run_sampler(
    likelihood_Mt,
    priors_Mt,
    label="model_Mt",  
    outdir="toy_model",  
    clean=True, 
    sampler="bilby_mcmc",  
    nsamples=1000,  
    verbose = False,
    printdt=5,
    L1steps=1,  
)




plt.plot(time, yobs)
plt.plot(time, model_Mt(time,
                        result_Mt.posterior.alpha.mean(),
                        result_Mt.posterior.freq.mean(),
                        result_Mt.posterior.df.mean()))
plt.xlabel("Time [s]")
plt.ylabel("Observed and Model values")
plt.legend(["Observed data", "Model fit"])
plt.show()

result_Mt.plot_corner()
```

## Formula 🧮

This is a better model described as: 

$$
M(t) = e^{-\left(\frac{t}{\alpha}\right)^2} \cdot \sin\big(2 \pi (f + df \cdot t) \cdot t \big)
$$

This consists of 3 unknows: 
$$f$$ `start frequency`, $$df$$ ` frequency change` and $${\alpha}$$ `alpha` and $${\alpha}$$ `alpha`

## Results 📈
![MtCorner](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/MtCorner.png)
![MtFit](https://github.com/MrBenjaminHolmes/Gravitational-Waves-Workshop/blob/main/images/MtFit.png)

# Comparing Models

We can visually see that `M(t)` is much better then `M(s)` however to quanitfy this we can caluculate the **Bayes factor**

## Code ⌨️
```python
result_Mt = bilby.run_sampler(
    likelihood_Mt,
    priors_Mt,
    label="model_Mt",
    outdir="toy_model",
    clean=True,
    sampler="dynesty",
    sample="rwalk",
    nsamples=1000,
    verbose = False,
    printdt=5,
    nlive=500,
    L1steps=1,
)

result_Ms = bilby.run_sampler(
    likelihood_Ms,
    priors_Ms,
    label="model_Ms",
    outdir="toy_model",
    clean=True,
    sampler="dynesty",
    sample="rwalk",
    nsamples=1000,
    verbose = False,
    printdt=5,
    nlive=500,
    L1steps=1,
)
print(f"Bayes Factor (Mt vs Ms): {numpy.exp(result_Mt.log_evidence - result_Ms.log_evidence):.3e} → Decisive evidence for Mt")
```
## Results 📈

Bayes Factor (Mt vs Ms): 7.698e+19 → Decisive evidence for Mt

This numerically shows how `M(t)` is **much** better then `M(s)`

