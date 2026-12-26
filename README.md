# G6LBQ Electronics and RF Calculators

Free offline electronics and RF calculators for radio amateurs and homebrew constructors, by Andy G6LBQ.

## Download

Get the latest pack from **[Releases](https://github.com/G6LBQ/g6lbq-rf-calculators/releases/latest)**, or download it directly:

**[G6LBQ-RF-Calculators.zip](https://github.com/G6LBQ/g6lbq-rf-calculators/releases/latest/download/G6LBQ-RF-Calculators.zip)**

Unzip it and double-click **G6LBQ Electronics and RF Calculators.html**. It opens in your web browser (Firefox, Brave, Chrome and others), works with no internet connection, and there is nothing to install.

## What's included

32 calculators:

| Basics and power | RF and filters | Receivers and design |
|---|---|---|
| Ohm's law and power | Reactance | Superhet birdie finder |
| Series and parallel | LC resonance | Receiver line-up: cascaded gain, noise figure and IP3 |
| Voltage divider | Toroid and binocular core turns | S-meter, dBm and microvolts (with AD8307 detector voltages) |
| LM2596 buck converter resistors and inductor | Ferrite transformer (toroids and binocular cores) | Si5351 frequency plan and register calculator |
| PCB trace width for current (IPC-2221) | L-network impedance match | dB, dBm and watts |
| Resistor colour code | Low-pass and band-pass filter designers | SWR and return loss |
| | Top-coupled band-pass filter | Wavelength and antenna lengths |
| | Crystal ladder filter (Dishal) | Pi and T attenuator |
| | Pi-network PA tank | Image frequency and IF planner |
| | Op-amp gain calculator | Op-amp audio filter designer |
| | Cascode amplifier designer | Norton amplifier designer |
| | RF feedback amplifier designer | Parallel-pair RF amplifier designer |
| | Emitter follower designer | |

Built with plain HTML, CSS and JavaScript in a single file, with no frameworks or libraries. It runs entirely in your browser, sends nothing anywhere, and you can open it in a text editor to see exactly how each calculation is done.

## What's new

**Version 1.6:** five RF amplifier designers. Cascode: J310 and other JFETs or bipolar transistors under a common-base transistor, tuned or broadband load, high or low impedance (link) output, with gain, noise and IP3 estimates. Norton (lossless feedback): turns ratios, windings on toroids and binocular cores, bias for any collector current, noise and IP3. RF feedback amplifier: shunt and emitter feedback for a chosen gain with both ports matched, worked out from a model of the whole circuit. Parallel pair: the same with two transistors sharing the current, and when and why to use two. Emitter follower: terminates a filter and drives 50 Ω, with a low-impedance or matched output.

**Version 1.5:** a light theme to go with the dark one, with a switch at the top of the page. It follows your computer's own light or dark setting the first time and then remembers your choice. All the schematics, graphs and results are redrawn in matching colours.

**Version 1.4:** binocular (two-hole) cores in the toroid turns and broadband transformer calculators, including the BN-43-2402 and BN-43-202, with half-turn options and a guide to counting turns on a binocular core. Also more cores: iron-powder toroids in mixes 1, 2, 6, 10 and 17 from T25 to T200, and 77 and 31 mix ferrite toroids.

**Version 1.3:** two op-amp calculators. The gain calculator picks standard resistors for inverting, non-inverting and difference amplifiers, adds single-supply bias and coupling capacitors, and checks bandwidth, slew rate and output swing. The audio filter designer gives Sallen-Key and multiple-feedback low-pass, high-pass, SSB and CW band-pass filters, with parts for every stage and the response curve.

**Version 1.2:** new image frequency and IF planner. For any IF it shows where the image, half-IF spur and IF feedthrough fall on every band, how much your front-end filter rejects them, and compares common IFs side by side.

**Version 1.1:** five new calculators: S-meter and dBm converter, receiver line-up (cascaded noise figure and IP3), Si5351 registers, Pi-network PA tank and PCB trace width.

**Version 1.0:** the first offline edition, with 19 calculators.

## Online version and project write-ups

The same calculators run online on my blog: [Electronics and RF Calculators](https://g6lbq.blogspot.com/p/electronics-and-rf-calculators.html)

Write-ups of my homebrew radio projects, including the Irwell HF transceiver and my Red Pitaya SDR build, are on [my blog](https://g6lbq.blogspot.com/).

## Please note

The results use standard textbook formulas and ideal components. Real parts have tolerances and strays, so treat the answers as a starting point: build, measure and trim.

Free to use and share. Bug reports and ideas for new calculators are welcome: open an issue here, or send me a message on QRZ.

73 de Andy G6LBQ
