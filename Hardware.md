## Hardware

### What's a L298N?

The L298N is an integrated monolithic circuit in a 15-lead Multiwatt package. It is a high voltage, high current dual full-bridge driver designed to accept standard TTL logic levels and drive inductive loads such as relays, solenoids, DC and stepping motors. Two enable inputs are provided to enable or disable the device independently of the input signals. The emitters of the lower transistors of each bridge are connected together and the corresponding external terminal can be used for the connection of an external sensing resistor. An additional supply input is provided so that the logic works at a lower voltage.

### Specifications

* Driver: L298N
* Driver power supply: +5V~+46V
* Driver Io: 2A
* Logic power output Vss: +5~+7V (internal supply +5V)
* Logic current: 0~36mA
* Controlling level: Low -0.3V~1.5V, high: 2.3V~Vss
* Enable signal level: Low -0.3V~1.5V, high: 2.3V~Vss
* Max power: 25W (Temperature 75 cesus)
* Working temperature: -25C~+130C
* Dimension: 60mm*54mm
* Driver weight: ~48g
* Other extensions: current probe, controlling direction indicator, pull-up resistoer switch, logic part power supply.

### Module Diagram

![alt tag](http://www.geeetech.com/wiki/images/a/a5/L298N_diagram1.jpg)

* CSA: The current test pin for motor A, this pin can be wired a resistor for current testing or tied a jumper to disable it.
* CSB: The current test pin for motor B, this pin can be wired a resistor for current testing or tied a jumper to disable it.
* VMS: VMS is the 5V-35V power source for motor. VMS is positive, GND is negtive.
* 5V: Power input for the logic circuit on the board.
* 5V-EN: 5V source jumper. When the jumper is put on, The 78M05 supplies the 5V power for logic circuit on the board from the VMS port(7V < VMS < 18V). The power of logic circuit of the board is supplied by the 5V port when this jumper put off.
* U1/2/3/4: Pull up resistor for IN1/2/3/4. Putting on the jumper enable the pull up resistor for the microcontroller, putting off it disable it.
* EA/EB: EA/EB is the enable pin for the two motor A/B, the motor speed also can be controlled by the PWM of this pin.
* IN1/2/3/4: IN1/2/3/4 is the pin for the motor control. Motor B is same as Motor A.

### Control Table

|ENA/ENB|IN1/3|IN2/4|Description|
|---|---|---|---|
|LOW|N/A|N/A|Motor off|
|HIGH|LOW|LOW|Motor stopped (brake)|
|HIGH|LOW|HIGH|Motor on (backward)|
|HIGH|HIGH|LOW|Motor on (forward)|
|HIGH|HIGH|HIGH|Motor stopped (brake)|

### Sources

* [L298(N/HN/P) Datasheet](https://www.sparkfun.com/datasheets/Robotics/L298_H_Bridge.pdf)
* [GeeeTech](http://www.geeetech.com/wiki/index.php/L298N_Motor_Driver_Board)
