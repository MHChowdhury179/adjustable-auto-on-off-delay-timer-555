# **Adjustable Auto On/Off Delay Timer Circuit using 555 Timer**

## **Project Overview**

This project presents the design and implementation of an adjustable auto on/off delay timer circuit using a 555 timer IC. The circuit is designed to turn an output device on or off automatically after a predefined time delay.

The delay duration can be adjusted using a potentiometer. This makes the circuit useful for applications such as automatically turning off mobile chargers, reading lights, relay-based switching circuits, and sequential control of output devices.

The project was first tested on a breadboard, then designed using Proteus 8.0 Professional, and finally implemented on a CCB/PCB board.

## **Objectives**

* To automatically turn off mobile chargers to help prevent battery overcharging.
* To turn off reading lights automatically after a set duration.
* To control output devices one after another after regular or irregular time periods.
* To use the 555 timer IC in an auto power on/off circuit.
* To understand the effect of resistance and capacitance on time delay.
* To design and test a practical adjustable timer circuit.

## **Theory**

The 555 timer IC is widely used in timing, delay, pulse generation, and oscillator applications. In this project, the 555 timer is used to create an adjustable delay circuit.

The delay time mainly depends on the resistor and capacitor values connected to the timer circuit. By replacing the fixed timing resistor with a potentiometer, the delay time can be changed manually.

The time delay is calculated using the formula:

```text
T = 1.1 × R × C
```

Where:

```text
T = Time delay in seconds
R = Resistance in ohms
C = Capacitance in farads
```

The resistance can also be calculated as:

```text
R = T / (1.1 × C)
```

## **Required Apparatus**

| No. | Component Name     | Description     | Quantity |
| --- | ------------------ | --------------- | -------- |
| 1   | 555 Timer IC       | CHN NE555N K128 | 1        |
| 2   | LED                | Green           | 1        |
| 3   | Push Button Switch | 4 pin           | 1        |
| 4   | Capacitor          | 470 µF          | 1        |
| 5   | Resistor           | 10kΩ, 220Ω      | 2        |
| 6   | Potentiometer      | 10kΩ            | 1        |
| 7   | DC Power Supply    | 9V Battery      | 1        |



## **Circuit Diagram**

### **Figure 1: Schematic Diagram of Adjustable Auto On/Off Delay Timer Circuit**

![Figure 1: Schematic Diagram of Adjustable Auto On/Off Delay Timer Circuit](assets/circuit-diagram/schematic_diagram_555_timer.png)

**Description:**
This figure shows the schematic diagram of the adjustable auto on/off delay timer circuit using a 555 timer IC, resistor, potentiometer, capacitor, push button switch, LED, and 9V DC supply.

## **Hardware Implementation**

### **Figure 2: Circuit View with Components on CCB**

![Figure 2: Circuit View with Components on CCB](assets/hardware/circuit_view_components_ccb.png)

**Description:**
This figure shows the completed circuit after placing and soldering the components on the CCB board. The circuit includes the 555 timer IC, LED indicator, capacitor, resistors, push button switch, potentiometer, and 9V battery.

## **Working Procedure**

1. The components were first connected on a breadboard for testing.
2. The circuit was tested successfully on the breadboard.
3. The circuit was designed using Proteus 8.0 Professional.
4. The PCB/CCB layout was printed on photo paper.
5. The layout was transferred onto the CCB board by heating with an iron for 15–20 minutes.
6. Etching was completed using ferric chloride and hexahydrate.
7. After drilling, the components were placed in their proper positions.
8. The components were soldered carefully.
9. The circuit was tested by varying the potentiometer resistance.
10. The delay time was observed through the lighting of the green LED.

## **Time Delay Calculation**

The time delay of the circuit is calculated using:

```text
T = 1.1 × R × C
```

For the capacitor value:

```text
C = 470 µF
```

The calculated resistance values for different time delays are shown below:

| Capacitor, C (µF) | Resistor, R (Ω) | Time Delay, T (sec) |
| ----------------- | --------------: | ------------------: |
| 470               |            1934 |                   1 |
| 470               |            3868 |                   2 |
| 470               |            5802 |                   3 |
| 470               |            7736 |                   4 |
| 470               |            9671 |                   5 |
| 470               |           11605 |                   6 |

## **Result**

The project was successfully completed. The exact time delay was observed through the lighting of the green LED by changing the resistance using the potentiometer.

## **Discussion**

The adjustable auto on/off delay timer circuit was tested using simulation software before making the PCB layout. The PCB layout was designed carefully, and all components were soldered onto the board.

By changing the resistance of the potentiometer, different time delays were obtained. It was observed that the practical resistance value was slightly lower than the calculated value. This difference occurred due to capacitor leakage and practical component tolerance.

## **Applications**

* Automatic mobile charger turn-off circuit
* Reading light auto-off timer
* Relay-based auto power on/off control
* Delay-based switching system
* Sequential output device control
* Simple electronics timing project

## **Documentation**

The full project report is available in:

```text
docs/adjustable-auto-on-off-delay-timer-report.pdf
```

## **License**

This project is licensed under the MIT License. See the `LICENSE` file for details.

## **Author**

Prepared as an academic electronics project based on an adjustable auto on/off delay timer circuit using the 555 timer IC.
