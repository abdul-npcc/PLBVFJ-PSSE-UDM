# PLBVFJ — Voltage, Frequency, and Phase-Jump Playback UDM for PSS/E 35

PLBVFJ is a user-defined generator model that extends PLBVFU1 with phase-jump playback. It replays voltage, frequency, and phase-jump signals from a .plb file in PSS/E dynamic simulations. Each playback mode can be enabled independently.

## Background

PLBVFJ is an independent implementation based on the documented PSS/E PLBVFU1 playback model. It adds phase-jump playback through a fourth column in the `.plb` file.

## Results

![alt text](V1F0J0.png)

![alt text](V0F1J0.png)

![alt text](V0F0J1.png)

## Files!

- `dll/psse35/` contains the DLL and sample DYR record.
- `test network/` contains SMIB.sav, SMIB.dyr and VFJ.plb.


## Author

Abdul Rauf

[Report an issue](https://github.com/abdul-npcc/PLBVFJ-PSSE-UDM/issues)

## Disclaimer

This model is provided as-is for research and educational purposes.
