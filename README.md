# Solar panel model

Simscape model of a solar panel. A voltage ramp is applied to the panel to get its current, voltage and power.

![Simulink model](Screenshot%202023-05-12%20200044.png)

## Files
- `Solar.slx`: the panel model
- `Solar Live script.mlx`: sets irradiance and temperature, runs the model and plots the power-voltage curve
- `parameters.pdf`: panel parameters
- `App designer.mlapp`: a separate small MATLAB app for an input shaper test

Needs MATLAB with Simulink and Simscape Electrical.
