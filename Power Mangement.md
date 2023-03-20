## Deciding on desired power IC
### Determining the required voltage range for the product
- To decide the operating voltage range for the product, we looked at the input voltage range of the peripherals utilized in the system. The below table shows the minimum and maximum input voltage range of the sensors and MCU.

    | Peripherals | Minimum Input Voltage | Maximum Input Voltage | Current Consumption |
    | ----------- | --------------------- | --------------------- | ------------------- |
    | Blue Gecko  | 1.8V                  | 3.8V                  | 4uA                 |
    | IMU         | 2.4V                  | 3.6V                  | 12.3mA              |
    | Rotary encoder | 3V                | 3.6V                  | 22mA                |
    | LCD Display | 3V                   | 5V                    | 4uA                 |


* Based on the above calculations, we decided to operate all the peripherals at 3.15V as to utilize maximum possible battery capacity and increase the operating time of the system.
* The approximate range of the supply voltage will be from 3.0-3.6V.

### Determining the Power Management IC

- The primary criteria for selecting a PMIC were low minimum input voltage limit to support very low voltage from energy harvesting element (solar cell) and efficient boost converter. A simple and efficient circuitry for energy harvester is required which were available in PMIC BQ25570.
- The input voltage supported in this IC is 0.1-5.1V. Also, many typical solar cells have an output voltage of 0.1V.
- Another important criterion is to have a wide range of input voltage from battery to support lower battery power which is 2-5.5V in case of BQ25570.
- This IC also has higher charging current capacity (maximum 285mA) for fast charging from external charger or a USB charging port.
- BQ25570 also has internal Programmable Maximum Power Point Tracking (MPPT) circuitry for optimal energy extraction from energy harvester like solar panel.
- Moreover, BQ25570 has internal boost as well as buck converter to boost low input voltage from the energy harvester and simultaneously regulate the output voltage.

### Calculations for PMIC IC
- Studied reference design in [bq25570 user guide](https://www.ti.com/lit/ug/sluuaa7a/sluuaa7a.pdf?ts=1644694996855&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FBQ25570) in order to understand PMIC circuitry for our application.

- Also, used [calculator](https://www.ti.com/product/BQ25570#design-tools-simulation) provided by TI on BQ25570 data sheet, product information and support | TI.com to calculate Resistor values.


### PMIC Simulation and Bulk capacitance
- In order to simulate Power management unit in LTSpice, we did not find the exact part number
- Combination of boost circuitry and LT8604 was used to simulate as these parts were matching with bq25570 specs.
Figure 16 Calculating Bulk capacitor value
Below simulation showed that there is need of 100uF bulk capacitor.
<p align="center">
  <img src="https://github.com/rajatchaple/ecen5833_s22_lpedt_project/blob/main/images/ltspice.png" alt="simulation circuit" width="200"/>
</p>
- Addition of bulk capacitor restricts minimum voltage of the system at 3.15v. This satisfies requirements for all peripherals and the controller.

<p align="center">
  <img src="https://github.com/rajatchaple/ecen5833_s22_lpedt_project/blob/main/images/ltspice_graph.png" alt="simulation" width="200"/>
</p>