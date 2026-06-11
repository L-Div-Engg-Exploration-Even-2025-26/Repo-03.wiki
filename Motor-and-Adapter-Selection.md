# 7.1 MOTOR SIZING CALCULATIONS
A. Wheel Drive Motor Calculations (4 × 150 RPM Motors)

Chassis Dimensions

Length = 23 cm

Breadth = 14 cm

Thickness = 5 mm = 0.5 cm


Assuming acrylic chassis density ≈ 1.19 g/cm³

Volume of chassis:

V=23×14×0.5=161cm3

Mass of chassis:

M=1.19×161=191.59g

## Estimated Total Robot Mass
|Component|Mass(g)|
|---------|-------|
|Chassis|192|
|4 DC Motors|280|
|ESP32 DevKit|10|
|ESP32-CAM|10|
|Battery Pack|250|
|Motor Drivers|60|
|Servos + Gripper|150|
|Miscellaneous|150|

Total mass ≈

M
total=1102g≈1.1kg

Weight:

W=mg=1.1×9.81=10.79N

Assuming coefficient of rolling friction:

μ = 0.15

Required tractive force:

F=μW=0.15×10.79=1.62N

Assuming wheel radius = 3 cm = 0.03 m

Required torque:

T=Fr=1.62×0.03=0.0486N⋅m

Applying FOS = 2:

T
design=0.097N⋅m
## Motor Selection
Therefore:

150 RPM DC Geared Motor is selected.

Typical torque:

0.8–1.5 N·m

Required torque:

0.097 N·m

Hence the selected motor is adequate.

# B. Rack and Pinion Motor Calculations (60 RPM Motor)
Assume:

Load lifted/moved by rack = 0.5 kg

Pinion radius = 1 cm = 0.01 m

Load force:

F=mg=0.5×9.81=4.905N

Required torque:

T=Fr=4.905×0.01=0.049N⋅m

Applying FOS = 2:

T
design=0.098N⋅m

## Motor Selection
Selected motor:

60 RPM DC Geared Motor

Typical torque:1–5 N·m

Required torque:0.098 N·m

Hence the selected 60 RPM geared motor is sufficient for rack-and-pinion operation. 

## 7.2 Battery Selection

### Battery 1 (4S Li-ion Battery Pack for Mobile Robot)

**Connected Components:**
- ESP32 Controller
- L298N Motor Driver
- Four DC Geared Motors

**Current Consumption:**
- 4 × DC Geared Motors: 4 × 300 mA = **1.20 A**
- ESP32 Controller: **0.25 A**
- L298N Driver Losses: **0.15 A**

**Total Current:**


\[
I_{total1} = 1.20 + 0.25 + 0.15 = 1.60 \, \text{A}
\]



**Battery Specification:**
- 14.8 V (4S) Li-ion Battery Pack
- 2500 mAh capacity
- 5 A discharge capability

---

### Battery 2 (12 V, 2 Ah Battery for Gripper and Vision System)

**Connected Components:**
- ESP32-CAM
- Rack and Pinion Gear Motor
- Two Servo Motors
- Buck Converter Outputs

**Current Consumption:**
- Rack & Pinion Motor: **0.50 A**
- 2 × Servo Motors: **1.00 A**
- ESP32-CAM: **0.25 A**
- Buck Converter Losses: **0.15 A**

**Total Current:**


\[
I_{total2} = 0.50 + 1.00 + 0.25 + 0.15 = 1.90 \, \text{A}
\]



**Battery Specification:**
- 12 V Battery Pack
- 2 Ah capacity

---

### Estimated Operating Time

**For 4S Battery:**


\[
t_1 = \frac{2500}{1600} = 1.56 \, \text{hours} \approx 94 \, \text{minutes}
\]



**For 12 V Battery:**


\[
t_2 = \frac{2000}{1900} = 1.05 \, \text{hours} \approx 63 \, \text{minutes}
\]



---

### Battery Configuration Summary

| Battery                  | Rating          | Connected Components                          |
|--------------------------|-----------------|----------------------------------------------|
| 4S Li-ion Battery Pack   | 14.8 V, 2500 mAh| ESP32, L298N, Four DC Drive Motors           |
| 12 V Battery Pack        | 12 V, 2 Ah      | ESP32-CAM, Rack Motor, Two Servo Motors, Buck Converters |

---

✅ This configuration provides sufficient current capacity for **simultaneous robot movement, video streaming, and gripper operation**.
