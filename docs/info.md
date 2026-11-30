<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a smart solar energy system that controls electricity from solar panels, batteries, and the electrical grid.

It uses logic gates and flip-flops to decide which energy source to use.

When sunlight is available, the system uses solar energy to power a light or charge the batteries. If the batteries are full, extra solar energy can be sent to the electrical grid.

When there is no sunlight, the system uses grid electricity or battery power as a backup.

## How to test

Start the simulation in Wokwi and use the switches to change the conditions:

  A: Solar power
  B: Grid power
  C: Battery available
  D: Light switch
  E: Battery preference
  F: Battery full
  X: Extra solar energy

Turn the switches ON (1) or OFF (0) to test different situations.

For example:

  ABCD: Uses solar energy to turn on the light.
  AC: Charges the battery.
  ABCFX: Sends extra energy to the grid.
  BCD: Uses grid electricity.
  BCDE: Uses battery power instead of grid electricity.
  CD: Uses the battery as emergency backup.
  ABCDX: Powers the light and charges the battery.
  ABCDFX: Powers the light and sends extra energy to the grid.

The LEDs show which functions are active.

## External hardware

The project uses:

  DIP switches: To simulate different energy conditions.
  LEDs: To show the system's outputs.
  Clock generator: To control the flip-flops
  Reset button: To restart the system.

The solar panels, batteries, and electrical grid are simulated, so no real electricity is transferred.
