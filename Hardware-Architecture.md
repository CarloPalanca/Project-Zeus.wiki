---

# ⚡ **Hardware Architecture**
This section details the physical and electronic design of the Smart Sumo Robot.

---

## 🧱 Components
* Arduino IDE
* Arduino Uno Microcontroller
* 2 BTS7960 Motor Driver
* 2 Mini-Breadboards
* 3 TCRT5000 1-Channel Line Sensors
* 2 3.7V 18650 Li-ion Batteries
* 2-Cell Battery Holder
* 2 SGM 2000RPM 6V Geared DC Motor with Wheels
* 2 SGM Motor Bracket
* Caster Wheel
* Laser Cut Acrylic
* 3M Nuts, Bolts, Spacers

---

## 🔋 System Diagram
```
BAT 2S (7.4V) ── Switch ── Fuse ──+─────────> BTS7960s VIN ──> SGM motors (2)
                                   |
                                   +────> Bulk caps (2200 µF)
                                   |
                                  GND common

BAT 2S ──> 5V Buck ──> Arduino UNO ──> sensors (TCRT5000 x3)
Signal: Arduino PWM → BTS7960 control inputs
```

---

## ⚙️ Power Flow
* Motor supply: 7.4 V is close to 6V motor rating; motors will run slightly faster; confirm motor nominal. SGM motors may draw significant current — BTS7960 capable of 43 A peak, but ensure wiring & fuse rating are correct (e.g., fuses 5–20 A depending on motor).
* Logic supply: Use 5V buck for Arduino and sensors. Protect motor supply with bulk capacitance and an inline fuse.
* Noise: High RPM motors increase EMI — add ferrite beads and snubber networks where needed.

---

## ⚠️ Notes
- Always power off the robot before rewiring.  
- Use a dedicated switch for safe operation.  
- Keep sensor cables short to reduce noise interference.