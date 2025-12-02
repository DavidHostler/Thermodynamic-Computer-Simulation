# Thermodynamic Computing

Thermodynamic computing is an emerging paradigm for computation between classical and quantum implementations, enabling room-temperature 
solutions to statistical and machine learning problems. 
A thermodynamic computer is effectively comprised of coupled RLC circuits, and operates as a Boltzmann Machine. 

Boltzmann Machines are a concept popularized by Geoffrey Hinton, in which a simulated brain arrived at decisions by arriving at the configuration 
of parameter values corresponding to the lowest possible energy value for a given system. 
Thermodynamic computers attempt to approximate complex probability distributions of several variables using the Gibbs sampling algorithm. 
Leveraging the non-equilibrium thermodynamics of the chips due to Johnson-Nyquist noise, the machine samples conditional probabilties from 
each TSU, and quickly converges onto the highest density values of the distribution; the result is hyper-efficient sampling. 
The RNG of each p-bit or probabilistic bit arises from thermal noise within the chip at small scales. 


## Current Limitations of Thermodynamic Computing

Thermodynamic computing is limited in its current ability to model complex non-Gaussian multivariate distributions. This is because measurements of voltage are normally distributed, as per the equations of motion of stochastic RLC circuits- they are governed by the electrical potential energy stored in the capacitors, which varies as ~CV^2.

Extropic has proposed a handful of solutions to tackle this limitation. One of the earliest examples was the implementation where transistors are replaced by super-cooled Josephson Junctions. In this version of the computer, it had been suggested that quantum tunneling of Cooper pairs through the Josephson Junctions would enable the chips to naturally explore nonlinearities in voltage distributions, and thereby successfully model non-Gaussian distributions. The only foreseeable problem with this approach is that Josephson Junctions require supercooling, which is difficult to do in a heat-based computer.

A more commercially viable alternative was proposed in Extropic's recent paper, introducing the Denoising Thermodynamic Model (DTM). In this approach, a chain of EBMs sequentially predicts noise retroactively added to a piece of data sampled from a complex distribution, effectively denoising it until the chain models the target distribution. While promising, the limitations around this appear in Meta Learning- even training a conventional Diffusion Model to learn the loss landscape of another deep learning model's parameter space provides minimal advantage compared with traditional gradient descent.

An alternative which I am actively looking into is to develop non-Gaussian primitives for future Thermodynamic computers, using techniques from Fourier analysis to model loss functions as a weighted sum of solutions to a partial differential equation, effectively enabling prior knowledge of a deep learning model's parameter space given its initial dataset.

It is surprising that this hasn't been explored in greater depth, given that loss functions are continuous, differentiable and appear to have very wavelike patterns. Any physicist should notice this pattern quickly.
