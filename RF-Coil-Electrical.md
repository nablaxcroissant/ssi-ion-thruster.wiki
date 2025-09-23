The RF coil is essentially an inductor that switches at 1.5MHz as per Tigris paper recommendation. May want to be able to adjust the frequency, but the coil itself will probably not change.

## Coil Inductance Calculations
Assuming a cylindrical coil, the most common model assumes an infinite length surface current around a continuous cylinder. That model yields the equation for inductance as:

$ L = \mu_0 \cdot N^2 \cdot \pi \cdot r^2 / h $

This is a first order equation and it makes some simplifications. 
We might want to run FEM simulations to get better results.