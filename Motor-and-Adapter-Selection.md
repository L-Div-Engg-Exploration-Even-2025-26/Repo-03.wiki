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

# 7.2 Battery Selection
## Motor Current Requirement
|Device|Current|
|------|-------|
|4 × 150 RPM Motors|4 × 300 mA = 1.2 A|
|60 RPM Rack Motor|500 mA|
|2 Servos|1.0 A|
|ESP32 + ESP32-CAM|400 mA|

Total current:

I
total=1.2+0.5+1.0+0.4=3.1A

Therefore a:

7.4 V (2S) Li-ion Battery, 2500 mAh with 5 A discharge capability is suitable for the robot.