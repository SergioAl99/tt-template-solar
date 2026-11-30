<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->


## How it works

This project is a **smart solar energy system** that controls electricity from solar panels, batteries, and the electrical grid.

It uses **logic gates and flip-flops** to decide which energy source to use.

- **Solar Power:** When sunlight is available, the system uses solar energy to power the light.
- **Battery Charging:** When the light is OFF, solar energy can charge the batteries.
- **Energy Export:** If the batteries are full, extra solar energy can be sent to the electrical grid.
- **Grid Power:** When there is no sunlight, the system uses grid electricity.
- **Battery Backup:** If grid power is unavailable, the system uses the batteries.

---

## How to test

1. Start the simulation in **Wokwi**.
2. Press **RESET** to initialize the system.
3. Use the DIP switches to change the energy conditions.
4. Observe the LEDs to see which functions are active.

### Input switches

- **A:** Solar power
- **B:** Grid power
- **C:** Battery available
- **D:** Light switch
- **E:** Battery preference
- **F:** Battery full
- **X:** Extra solar energy

**1 = ON | 0 = OFF**

### Test configurations

| Configuration | Inputs | Expected result |
|---|---|---|
| ABCD | `1111000` | Uses solar energy to power the light. |
| AC | `1010000` | Charges the battery. |
| ABCFX | `1110011` | Sends extra energy to the grid. |
| BCD | `0111000` | Uses grid electricity. |
| BCDE | `0111100` | Uses battery power instead of grid electricity. |
| CD | `0011000` | Uses the battery as emergency backup. |
| ABCDX | `1111001` | Powers the light and charges the battery. |
| ABCDFX | `1111011` | Powers the light and exports extra energy. |

**Note:** After changing the switches, allow the clock to advance so the flip-flops can update the system.

---

## External hardware

The project uses the following simulated components:

- **DIP switches:** Simulate different energy conditions.
- **LEDs:** Show which outputs are active.
- **Clock generator:** Controls the flip-flops.
- **Reset button:** Restarts the system.

**Note:** Solar panels, batteries, and the electrical grid are simulated using digital signals. No real electricity is transferred.
