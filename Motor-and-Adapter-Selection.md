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