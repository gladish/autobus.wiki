# Hardware Layout
This is a sketch of the hardware configuration.

1. Official Raspberry Pi v3 camera module connected vis CSI to Pi5.
1. Pi5 powered by Anker USB batter back.
1. PCA9685 attached to Pi5 via i2c for servo control. This board can control up to 16 servos.
1. PCA9685 is connected to the steering servo and the electronic speed control (ESC)
1. The NiMH that normally powered the entire truck is connected to the ESC and powers the ESC, drive motor, and steering servo.
![Hardware_Layout](https://github.com/gladish/autobus/blob/main/docs/images/rpi5_rc_car_power_and_camera_diagram.png "Hardware Layout")

## Battery

Nothing special Anker 5200 mAh USB batter pack. How long will it power Pi5? No idea. We'll see.

![Batter_Pack](https://github.com/gladish/autobus/blob/main/docs/images/battery_powered_pi.png)

## Camera

This is the standard Pi v3 camera.

![Camera_Front](https://github.com/gladish/autobus/blob/main/docs/images/rpi_mounted_camera.png)

## Servo Driver

The PCA9685 servo driver is double-sided taped to the back of the rpi5 case. This is what I mean an Arduino would likely have been cleaner. I'd like to add a GPS module, which will be more wiring and another small board to install somewhere. 

![Servo_Driver](https://github.com/gladish/autobus/blob/main/docs/images/servo_driver.png)