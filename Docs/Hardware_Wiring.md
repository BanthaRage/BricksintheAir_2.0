# BricksInTheAir — Hardware Wiring Reference

How the Raspberry Pi 5 connects to the LEGO Technic 42025 Cargo Plane hardware. The pin assignments here match `BitA_Simulation/gpio_driver.py`. If you change a pin in the code, update this document too.

---

## Connection Diagram

```
 RASPBERRY PI 5 (own PSU)            DRIVER                          LOAD                 SUPPLY
 ────────────────────────            ──────                          ────                 ──────

 Pin 32  GPIO12 ───────────► TRIG  MOSFET 1  OUT+/OUT− ───► PF L motor (propeller)       VIN+ ◄── 9 V
 Pin 40  GPIO21 ───────────► TRIG  MOSFET 2  OUT+/OUT− ───► Halo Triton II coil          VIN+ ◄── 9 V

 Pin 36  GPIO16 ───────────► IN1 ┐ DRV8833   OUT1/OUT2 ───► PF L motor (landing gear)    VCC  ◄── 9 V
 Pin 38  GPIO20 ───────────► IN2 ┘           (EEP, ULT, IN3/4, OUT3/4 not connected)

                                                         9 V ──► LM2596S ──► 5 V
 Pin 33  GPIO13 ───────────► TRIG  MOSFET 3  OUT+/OUT− ───► DFRobot FIT0801 pump         VIN+ ◄── 5 V

 GND (pin 34/39) ──────────┬── MOSFET 1, 2, 3 (VIN− and trigger GND)
                           ├── DRV8833 GND
                           ├── LM2596S IN− / OUT−
                           └── 9 V POWER RAIL (−)  ◄── all grounds meet here
```

---

## Parts List

**Controller**
- 1 × Raspberry Pi 5
- 1 × Raspberry Pi 5 power supply (separate from the 9 V rail)

**Power**
- 1 × Type-C PD3.0 QC trigger board, set to 9 V (rated 5 A)
- 1 × Anker 45 W USB-C charger (9 V ⎓ 3 A)
- 1 × LM2596S adjustable buck regulator, set to 5 V

**Drivers**
- 3 × Dual High-Power MOSFET Trigger Switch Drive Module, 0–20 kHz PWM (propeller, coil, pump)
- 1 × DRV8833 dual H-bridge motor driver module (gear motor)

**Loads**
- 1 × LEGO Technic 42025 Cargo Plane
- 2 × Mould King MOC Power Functions L Motor, compatible with LEGO PF (one for the propeller, one for the landing gear)
- 1 × Halo Triton II coil, about 1.5 Ω (fog heater)
- 1 × DFRobot FIT0801 pump (fog)

**Wiring**
- Jumper wires from the Pi header to the driver modules
- Power wiring for the 9 V rail and the common ground

**Recommended additions (not yet fitted)**
- 2 × Schottky flyback diodes, e.g. 1N5819 or SS34 (across the propeller motor and the pump)
- 1 × Electrolytic capacitor, 1000–2200 µF, rated 16 V or more (across the 9 V rail)

---

## Raspberry Pi 5 GPIO Pin Map

All outputs use software PWM at 1000 Hz through `lgpio` (gpiochip0). The direction labels below describe what the hardware actually does as wired. They have been checked on the real plane.

| Board pin | BCM GPIO | Code constant | Goes to | Function |
|-----------|----------|------------------|-----------------|----------|
| 32 | GPIO12 | `GPIO_PROP` | MOSFET 1 TRIG | Propeller speed |
| 33 | GPIO13 | `GPIO_PUMP` | MOSFET 3 TRIG | Fog (AFSS) pump |
| 36 | GPIO16 | `GPIO_GEAR_UP` ⚠ | DRV8833 IN1 | **Gear DOWN** (extend) |
| 38 | GPIO20 | `GPIO_GEAR_DOWN` ⚠ | DRV8833 IN2 | **Gear UP** (retract) |
| 40 | GPIO21 | `GPIO_COIL` | MOSFET 2 TRIG | Fog (AFSS) heater coil |
| Any GND (e.g. 34, 39) | — | — | 9 V rail (−) | Common ground |

> ⚠ **The constant names are backwards.** Commit `af426f4` changed `gear_up()` and `gear_down()` to match the physical orientation, but didn't rename the constants. Today `gear_up()` drives GPIO20/IN2 high and `gear_down()` drives GPIO16/IN1 high. Follow the "Function" column, not the constant names.

---

## Power

| Rail | Source | Feeds |
|------|--------|-------|
| 9 V | USB-C PD/QC trigger board set to 9 V (board rated 5 A), fed by an Anker 45 W USB-C charger (**9 V ⎓ 3 A max = 27 W**) | MOSFET 1 (propeller), MOSFET 2 (coil), DRV8833 VCC (gear motor), LM2596S input |
| 5 V | LM2596S adjustable buck regulator, set to 5 V from the 9 V rail | MOSFET 3 (pump) |
| Pi | Separate Raspberry Pi 5 power supply | Raspberry Pi 5 only |
| GND | All grounds run to the 9 V rail (−) | Pi GND, all MOSFET modules, DRV8833, LM2596S |

**Notes**
- **The Pi must share ground with the 9 V rail.** It runs from its own supply, so without this link the MOSFET trigger inputs and the DRV8833 inputs have no reference for the GPIO signals.
- **The USB-C charger sets how much current is available, not the trigger board.** The trigger board can carry 5 A, but it only asks the charger for 9 V. The Anker 45 W charger only reaches 45 W at its higher voltages. At 9 V it gives about 3 A (27 W); check the "9V ⎓ A" line on its label to confirm. If you swap the charger or cable, make sure the new one gives at least 3 A at 9 V.
- **Peak current on the 9 V rail.** In each PWM pulse the coil draws about 6 A (9 V ÷ 1.5 Ω), on top of the motors and the regulator. That's twice what the charger gives at 9 V. It works today because the coil only runs 19% of the time (about 1.1 A on average) and the trigger board's capacitors cover the short peaks. Don't raise the duty limits or add loads without checking the supply first.
- **If the whole rail cuts out** when the fog and propeller run together, the charger is most likely shutting off from overload. A bulk electrolytic capacitor across the 9 V rail (e.g. 1000–2200 µF, rated 16 V or more) or a higher-wattage charger should fix it.
- **The LM2596S output must be set to 5 V** before you connect the pump. Check it with a multimeter after any change to the regulator.
- **Never connect the 9 V rail, or anything on it, to a Pi GPIO pin.** The Pi's GPIO is 3.3 V only.

---

## Component Details

### MOSFET modules (×3)

**Part:** Dual High-Power MOSFET Trigger Switch Drive Module, 0–20 kHz PWM

| Terminal | MOSFET 1 (propeller) | MOSFET 2 (coil) | MOSFET 3 (pump) |
|----------|---------------------|-----------------|-----------------|
| VIN+ | 9 V rail (+) | 9 V rail (+) | LM2596S OUT+ (5 V) |
| VIN− | Common GND | Common GND | Common GND |
| TRIG / PWM | Pi pin 32 (GPIO12) | Pi pin 40 (GPIO21) | Pi pin 33 (GPIO13) |
| Trigger GND | Common GND | Common GND | Common GND |
| OUT+ | PF L motor | Coil | Pump (+) |
| OUT− | PF L motor | Coil | Pump (−) |

- These modules switch the low side: OUT− is switched to ground and OUT+ stays at VIN+.
- The trigger accepts the Pi's 3.3 V logic directly.
- **Flyback diodes:** these modules don't usually have one on the board. If the propeller motor and pump don't have diodes already, fit a Schottky diode (e.g. 1N5819 or SS34) across OUT+/OUT−, with the stripe toward OUT+. The coil is a plain resistor and doesn't need one.

### DRV8833 dual H-bridge (gear motor)

| Pin | Connection | Notes |
|-----|------------|-------|
| VCC | 9 V rail (+) | Motor supply. The chip makes its own logic supply from this. Allowed range is 2.7–10.8 V. |
| GND | Common GND | |
| IN1 | Pi pin 36 (GPIO16) | High = gear **down** |
| IN2 | Pi pin 38 (GPIO20) | High = gear **up** |
| OUT1 / OUT2 | PF L motor (landing gear) | Swapping these two wires reverses the direction. If you do, update the code to match. |
| IN3 / IN4 | Not connected | Second channel, unused. Internal pull-downs keep them low. |
| OUT3 / OUT4 | Not connected | Second channel, unused |
| EEP | Not connected | Sleep/enable pin. A pull-up on the board holds it high, so the driver is always awake while 9 V is on. |
| ULT | Not connected | Fault output (open-drain, goes low on a fault). To read it from the Pi, pull it up to **3.3 V only**, never to VCC. |

**Drive logic** (from `gpio_driver.py`)

| IN1 (GPIO16) | IN2 (GPIO20) | Result |
|--------------|--------------|--------|
| 0 | 1 | Gear UP (retract) |
| 1 | 0 | Gear DOWN (extend) |
| 0 | 0 | Stop (coast). Used by `gear_stop()` and the emergency stop. |
| 1 | 1 | Brake. Not used by the code. |

The gear runs at 100% duty and stops on a timer: `GEAR_TRANSIT_DELAY_S = 2.5` s in `devices.py`. There are no limit switches.

### LM2596S buck regulator

| Terminal | Connection |
|----------|------------|
| IN+ | 9 V rail (+) |
| IN− | Common GND |
| OUT+ | MOSFET 3 VIN+ (5 V) |
| OUT− | Common GND |

---

## Duty-Cycle Limits in the Code

These values are tuned for the hardware above. Check this section before you change them.

| Output | Rail | Setting | Value | Where |
|--------|------|---------|-------|-------|
| Propeller | 9 V | Speed 0 → 5 | 0 / 35 / 50 / 65 / 80 / 100 % | `SPEED_DUTY` in `gpio_bridge.py` |
| Propeller | 9 V | Start-up / shutdown ramp | 10 s each | `STARTUP_RAMP_S`, `SHUTDOWN_RAMP_S` |
| Coil | 9 V | Running duty | 19 % (≈ 10 W) | `COIL_START_DUTY` |
| Coil | 9 V | **Hard ceiling** | **25 % (≈ 13.5 W)** | `COIL_MAX_DUTY` |
| Coil | 9 V | Pre-soak | 10 % for 2 s | `COIL_IDLE_PRESOAK_*` |
| Coil | 9 V | Rated power | 8.6 W ≈ 16 % | comment in `gpio_driver.py` |
| Pump | 5 V | Running duty | 75 % (≈ 3.75 V average) | `PUMP_START_DUTY` |
| Gear | 9 V | Drive duty | 100 % | `GEAR_DUTY` |

Coil power on the 9 V rail ≈ 54 W × duty (that's 9² ÷ 1.5 Ω).

---

## Bring-Up Checklist

1. With the Pi disconnected, power the 9 V rail and set the LM2596S output to 5.0 V.
2. Check that the Pi GND is connected to the 9 V rail (−).
3. Run `gpioinfo` on the Pi and check that the outputs are on gpiochip0.
4. Start the software (`opi_main.py`) and check each output in turn: propeller, gear up, gear down, then fog.
5. If the gear moves the wrong way, swap the motor wires on DRV8833 OUT1/OUT2 rather than changing the code.
