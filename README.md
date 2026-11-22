# AEGIS (Adiabatic Evolution through Gravitationally Induced Stripping)

AEGIS is a code for evaluating the asymptotic effects of tidal stripping analytically. This preliminary release makes AEGIS publicly available for reproducibility. A dedicated methods paper and fuller documentation are planned.

The following features are already supported:

- **Adiabatic tidal stripping:** self-consistent calculation of remnant density profiles and bound masses for spherical systems in a radial tidal field.
- **Flexible density profiles:** built-in analytical models, including NFW, Einasto, Hernquist, Plummer, and power-law profiles, alongside numerically specified profiles.
- **Multiple components:** composite systems, such as dark matter and stars, with component-specific distribution functions and stripping remnants.
- **Velocity anisotropy:** isotropic and constant-anisotropy initial distribution functions.
- **Phase-space and orbital calculations:** distribution-function inversion, radial actions, orbital turning points, and orbital periods in spherical potentials.
- **Particle sampling:** generation of particle realizations from distribution functions for initial conditions of idealized N-body simulations, including weighted sampling for increased resolution in selected orbital regions.

## Installation:
```bash
pip install -e .
```

## Getting started

The following notebooks provide some examples of usage:

- [Tidal stripping](notebooks/examples/composite_example.ipynb):
  calculate stripped remnants of an NFW halo and a two-component
  system containing dark matter and stars.
- [Creating N-body initial conditions](notebooks/tutorials/creating_ics.ipynb):
  sample particle positions, velocities, and masses for idealized
  N-body simulations, including equal-mass and adaptive-resolution
  realizations.

## Running unit tests:
```
pytest -m "not veryslow"
```

## Acknowledgement:
The paper for this code is not yet published. However, it is an overhaul of the [adiabatic-tides code](https://github.com/jstuecker/adiabatic-tides), so for now, please cite~[Stücker et al. (2022)](https://arxiv.org/abs/2207.00604) if you use AEGIS.

## References:
A related code -- treating the effect of stellar encounters on prompt cusps -- can be found here [https://github.com/jstuecker/cusp-encounters](https://github.com/jstuecker/cusp-encounters)
