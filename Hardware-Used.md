### This project uses carefully selected components to optimize performance, affordability, and ease of integration. Below is a breakdown of the hardware used and key considerations for setup.

> ### Raspberry Pi Zero 2W
* https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/
* Handles sensor input, LED matrix control, Wifi and Bluetooth communication..
* Lightweight tasks, no need for high computational power.
![image](https://github.com/user-attachments/assets/376042e3-1ef0-4a20-927f-6e1954f5b1dd)

> ### 5 × Digital Vibration sensors
* DFROBOT DFR0027 https://wiki.dfrobot.com/DFRobot_Digital_Vibration_Sensor_V2_SKU_DFR0027
* note: for DFR0027 sensors the wires connecting to the PI need their order be switched to 
Red - Green - Black where red is the positive and black is the ground
* These vibration sensors have a very small active window and require a fast compiled programming language like C to be detectable by the GPIO pins

![image](https://github.com/user-attachments/assets/e4fddff0-eeb3-4d14-bf47-7819f140f823)
![image](https://github.com/user-attachments/assets/a5a7f2fe-b6e4-42c1-9c9c-62462bd9de78)

> ### LED Matrix display
* Resolution: 32 × 64 pixels
* Scan Rate: 1/16
* Dimensions: 320mm × 160mm × 15mm <- Must fit within the LED enclosure
* https://www.amazon.de/Waveshare-Full-Colour-Matrix-Adjustable-Brightness/dp/B0CLV5MHPX/ref=mp_s_a_1_7_mod_primary_new?crid=278GNERI56BS7&dib=eyJ2IjoiMSJ9.UJ1I6dzT-rFAjLuHk-gqkOnFdt1JFaiIuive7_
* We're in the process of transitioning to a panel with a Scan Rate of 1/10, which is not yet supported by the current source code

> ### Micro SD Card
* any micro sd card with 16GB or more
* Higher read/write speeds improve performance — benefits taper off around 90MB/s write speed

> ### USB power supply
* Power Bank with strict 5V
* For the development of the project we used 10,000mAh power bank but 2000 would suffice

> ### Modified USB wire
* Basic USB cable cut to expose wire
* Stripped insulation to expose inner wires
![image](https://github.com/user-attachments/assets/6fb2e9a0-4049-45d9-a220-246544944e14)

> ### RGB Matrix Bonnet
* Initially used a custom matrix bonnet
* Now replaced with off-the-shelf Adafruit RGB Matrix Bonnet, Requires AdaHat mapping updates in display.c
* https://www.digikey.ie/en/products/detail/adafruit-industries-llc/3211/8535237?srsltid=AfmBOooLG8nVw0lswkEwQbvPcLqpCKkhMEi57N57swr6zHigmHh0R1h2
![image](https://github.com/user-attachments/assets/2ec96eec-0c0f-4907-9039-e7995ff3ae1e)
