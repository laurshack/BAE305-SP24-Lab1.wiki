# Lab 1 Report - Knowing Your Instruments

Group members:
* Lauren Shackleford
* Anastasia Myers
* Rebecca Stacy
>
Date: 1/18/2024

## Summary
The purpose of this lab is to learn how to use various important pieces of electronic test equipment, which will be used in future labs. These instruments include a digital multimeter, oscilloscope, function generator, and DC power supply. This lab is also an introduction to the online platform GitHub, which will be an important resource used throughout this class and will be used to submit lab reports.

Within this lab, values were measured and compared to the expected values of resistance, capacitance, and voltage, and different methods of observing function generator output were compared. The results of the lab showed whether our components fell within the tolerance range, and we were reminded of the use of each piece of equipment as well as the importance of verifying component values. 

## Laboratory Procedure

### Task 1 - Measure and verify the resistance of various resistors.
1. Determine and record the ideal resistance of the resistors given
2. Using the ideal resistance find the tolerance
3. Measure and record the actual resistance
4. Check to see if actual resistances fall within the found tolerance
5. Repeat for each resistor

### Task 2 - Measure and verify the capacitance of various capacitors.
1. Determine and record the ideal capacitance of the capacitors given
2. Using the ideal capacitance find the tolerance
3. Measure and record the actual capacitance
4. Check to see if actual capacitances fall within the found tolerance
5. Repeat for each capacitor

### Task 3 - Measure and verify the voltage output of the DCPS.
1. Set power source to required voltage(s)
2. Measure, record and compare ideal output voltage and actual output voltage. Measure the main output values, and also measure the value of the 3.3/5.0V and 12V outputs.
3. Repeat for each required voltage

### Task 4 - Measure and verify the function generator output.
1. Set the function generator to its maximum amplitude and a frequency of 2kHz
2. Connect the Oscope and adjust the parameters to observe the produced voltage
3. Using the Oscope, first measure the sine wave by counting the squares on the screen and using the metric they are measuring
4. Again using the Oscope, use the cursor function to measure period and amplitude
5. Again using the Oscope, utilize the measurement function to find period and amplitude
6. Finally, switch to the DMM and measure the voltage, as well as the frequency
7. Compare results from each measurement method


## Results

### Task 1 - Resistors
| Resistor | Color code | Expected Resistance (Ω) | Min allowable value (Ω) | Max allowable  value (Ω) | Measured Resistance (Ω) |
|:--------:|------------|:-----------------------:|-------------------------|:------------------------:|-------------------------|
|   R1     | Red, black, orange, gold    | 20000 +/- 5%   | 19000   | 21000   | 19770   |          
|   R2     | Brown, black, orange, gold  | 10000 +/- 5%   | 9500    | 10500   | 9950    |
|   R3     | Red, red, black, gold       | 22 +/- 5%      | 20.9    | 23.1    | 21.9    |
|   R4     | Orange, orange, green, gold | 3300000 +/- 5% | 3135000 | 3465000 | 3378000 |


### Task 2 - Capacitors
| Capacitor | Expected Capacitance (Ω) | Tolerance | Measured Capacitance (μF) | Polar? |
|:---------:|--------------------------|:---------:|---------------------------|:------:|
|    C1     | 100     | +/- 2%  | 97.4    | Yes  |          
|    C2     | 100     | +/- 2%  | 106.4   | Yes  | 
|    C3     | 0.01    | +/- 10% | 0.0103  | No   | 
|    C4     | 0.001   | +/- 10% | 0.00129 | No   | 

> 
Do the instruments agree with the expected value?
* The instruments agree with the expected values for our capacitors and out resistance measurements, as the measured value falls within the tolerance range.

Does the polarity affect the measurement of the eletrolutic capacitor?
* The polarity or direction that the capacitors are oriented in when being measured does not affect the measured value of capacitance.


### Task 3 - DC Power Supply
**Main Output**
| Provided Voltage (V) | Measured Voltage (V) |
|:--------------------:|----------------------|
|   1.5                |  1.484               |
|   7.0                |  7.01                |
|   12.0               |  12.02               |

**3.3/5.0V and 12.0V Outputs**
| Provided Voltage (V) | Measured Voltage (V) |
|:--------------------:|----------------------|
|   3.3                |  3.416               |
|   5.0                |  5.197               |
|   12.0               |  11.94               |


### Task 4 - Function Generator
| Method of Measurement | Amplitude (V) | Frequency (Hz) |
|:---------------------:|---------------|:--------------:|
| Counting Squares             | 10   | 2000 |
| Using cursors                | 10   | 2000 |
| Oscope measurement features  | 10.5 | 2001 |
| DMM                          | 7.09 | 2006 |

## Discussion
***Discussion Question 1:*** Do the instruments agree with each other? Why?
>
The instruments do not agree with each other, as they display different voltage measurements. The measurements taken from the outputs that only put out 3.3V, 5V, and 12V experience a larger voltage difference. The difference in ideal voltage compared to actual voltage may be because of unmeasured internal resistance or errors within the power supply.


***Discussion Question 2:*** Do the instruments agree? Why?
> 
The DMM measurement differs from the other methods, as the DMM measures true RMS (root mean squared) which equals the peak voltage divided by the square root of 2 while the other methods measure only the peak voltage. 
Reducing the amplitude of the function generator causes the measured voltage to be reduced. Decreasing the number of hertz that the function generator is outputting causes the period of the output wave to increase. The Oscope and DMM respond. Each of the devices has its limit that will eventually be reached. 


## Conclusion
This lab helped to refamiliarize students with common measuring and testing equipment used for DC circuits. These pieces of equipment will be important for labs throughout the semester, so the processes from this lab will provide helpful background knowledge when completing future labs. This lab also served as a reminder that it is important to verify the values of components like resistors, so that you can ensure that the circuit will behave as expected.


