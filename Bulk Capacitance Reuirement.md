## PMIC Simulation and Bulk capacitance
- In order to simulate Power management unit in LTSpice, we did not find the exact part number
- Combination of boost circuitry and LT8604 was used to simulate as these parts were matching with bq25570 specs.
Figure 16 Calculating Bulk capacitor value
Below simulation showed that there is need of 100uF bulk capacitor.
<p align="center">
  <img src="https://github.com/rajatchaple/ecen5833_s22_lpedt_project/blob/main/images/ltspice.png" alt="simulation circuit" width="500"/>
</p>

- Addition of bulk capacitor restricts minimum voltage of the system at 3.15v. This satisfies requirements for all peripherals and the controller.

<p align="center">
  <img src="https://github.com/rajatchaple/ecen5833_s22_lpedt_project/blob/main/images/ltspice_graph.png" alt="simulation" width="500"/>
</p>


## Handling DC bias
- As per our bulk capacitor calculations, Cubit board requires 100uF capacitor.
- In order to find out equivalent capacitance that would give 100uF, [simsurfing tool](https://ds.murata.co.jp/simsurfing/mlcc.html?lcid=en-us&jis=false&md5=5f242d800992593fcc24f15a095886ca) from murata was used. 

- 220uF ([GRM32ER60J227ME05L](https://www.digikey.com/en/products/detail/murata-electronics/GRM32ER60J227ME05L/7363052)) was selected based on following DC bias characteristic.
    - 3.2v is our operational voltage for the entire circuit
    - Effective bulk capacitor value @ 3.2v = 220 – 52.6% = 104.28uF
- Addition of bulk capacitor restricts minimum voltage of the system at 3.15v. This satisfies requirements for all peripherals and the controller

<p align="center">
  <img src="https://github.com/rajatchaple/ecen5833_s22_lpedt_project/blob/main/images/bulk_cap.png" alt="Bulk Capacitor" width="400"/>
</p>
