## Sensor selection:
### IMU Sensor: BNO005
- Major criterion for IMU sensor selection was that it should provide absolute orientation of the axis with low drift and high accuracy. Also, it should consume less power. 
- The sensor should work on I2C or UART and should be easily available in the market.
- BNO055 has integrating sensors and sensor fusion in a single device. We interfaced the sensor using I2C as data transfer over UART communication takes longer and even though it consumes less energy, overall efficiency of UART decreases. Moreover, for transfer of larger data bytes I2C consumes the same amount of energy. (These assumptions were made using this reference.)
- This sensor will require external load switch as after start-up it only enters low power mode and suspend mode. (Even in suspend mode it consumes 40uA of current).
### Rotary encoder
- Encoders shall provide displacement information of the axis. The encoder should be able to provide accurate number of pulses for the given rpm of the axis.
- One easy choice of encoder is the optical encoder. It is easy to use and can be interfaced with the controller using 2 digital pins. This is easily found in mouse scroll wheel.
<p align="center">
  <img src="https://github.com/rajatchaple/ecen5833_s22_lpedt_project/blob/main/images/Optical%20Rotary%20encoder%203.jpg" alt="rotary encoder" width="400">
</p>

- However, the encoder has a drawback that it can only provide accurate number of pulses upto 120 rpm. The requirement for the application was 720 rpm. So, we decided to use a magnetic encoder. Which can support accurate number of pulses upto 28000 rpm.

<p align="center">
  <img src="https://github.com/rajatchaple/ecen5833_s22_lpedt_project/blob/main/images/magnetIc_encoder.png" alt="magnetic encoder" width="200">
</p>


### Ultrasonic sensor
LV-EZ4 Maxbotix Ultrasonic Rangefinder provides very short to long-range detection and ranging, in an incredibly small package. It can detect objects from 0-inches to 254-inches (6.45-meters) and provides sonar range information from 6-inches out to 254-inches with 1-inch resolution. (Objects from 0 inches to 6-inches range as 6-inches.) The interface output formats included are pulse width output (PWM), analog voltage output (Vcc/512 volts per inch), and serial digital output (9600 baud). [ultrasonic sensor](https://www.adafruit.com/product/982)


<p align="center">
  <img src="https://github.com/rajatchaple/ecen5833_s22_lpedt_project/blob/main/images/ultrasonic.jpg" alt="ultrasonic" width="200">
</p>


--------------------------------------

### MCU selection:
- The MCU should be able to support the sensors and should be able to communicate with the sensors. Also, it should have BLE support along with energy efficient sleep modes.
- The MCU, we went ahead with Silicon lab's EFR32BG13P732F512
- The MCU has 512KB of flash memory and 64KB of RAM. It has 2.4GHz radio and supports BLE 5.0. 
- Also, Silicon Labs has a very good support for the EFR32BG13P732F512. It has a very good documentation and has a very good support for the community.

--------------------------------------

### LCD selection:
- The LCD should be able to display the data from the sensors. It should be easily available in the market. It should consume less power.
- There are very few LCDs in the market which support these requirements. SHARP memory LCDs are cross of e-ink display and traditional LCDs hence consume less power.
[display module](https://www.adafruit.com/product/3502)

<p align="center">
  <img src="https://github.com/rajatchaple/ecen5833_s22_lpedt_project/blob/main/images/lcd.jpg" alt="LCD" width="200"/>
</p>