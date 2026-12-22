# SWYNEX-Automation-problem-statement
Automation Problem Statement - Automated Colour Sorting System

1. Problem Statement
In small manufacturing units, workers manually sort coloured bottles and boxes on a conveyor belt. This process is slow, repetitive, and error-prone. Workers get tired, and wrong colours often end up in the wrong bins, which causes rework and wastage.

2. Process to Automate
1. The conveyor belt moves items one by one towards the colour sensor.
2. The colour sensor detects the colour of the item (Red, Green, or Blue).
3. The microcontroller (ESP32 / Arduino) reads the sensor value and takes a decision based on the colour.
4. A servo motor / diverter arm pushes the item into the correct bin.
5. The system updates the count on the dashboard - how many Red, Green, and Blue items have been sorted.

3. Success Criteria
- Sorting accuracy should be more than 95%.
- Each item should be sorted within 2 seconds.
- The system should sort 50 items continuously without stopping.
- If an unknown colour is detected, the system should not stop. It should send the item to the reject bin.

4. Why Simulation is Appropriate
Buying a real conveyor, motors, and sensors before testing the logic is expensive and risky. Simulation allows us to test the logic, sensor errors, belt jams, and wrong colour cases without damaging any hardware. Once the logic works correctly in simulation, the same logic can be used on real hardware with small changes.

5. Tools for Simulation
Wokwi / Tinkercad for ESP32, colour sensor, and servo motor. MQTT / Web Dashboard for live counting.

6. Future Scope
In the future, we can add camera-based sorting, conveyor speed control, and data logging for production analysis.
