# STM32-Automotive-Seat-Belt-Reminder

Project Overview

This project simulates an automotive seatbelt reminder system using the STM32 Nucleo-C031C6 microcontroller on Wokwi. It models a car's seatbelt warning system, alerting the driver with both visual and audio warnings if the seatbelt is not fastened while the car is in motion.

The system uses:

SW1 (Slide Switch) as the seatbelt sensor (ON = fastened, OFF = not fastened).

PA0 potentiometer to simulate car speed (0-1023, with values > 500 indicating the car is moving).

A Red LED to indicate a warning when the seatbelt is not fastened.

A Buzzer to produce an audible warning.

Serial output for a dashboard-like message.

Features

Real-time simulation of a seatbelt warning system.

Alerts via LED, Buzzer, and Console Message.

Simulates a moving vehicle using the potentiometer.

Works on the Wokwi STM32 Nucleo platform.

Components Used

STM32 Nucleo-C031C6: Microcontroller used for simulation.

SW1 (Slide Switch): Simulates the seatbelt switch.

PA0 Potentiometer: Simulates car speed.

PA6 (LED): Seatbelt warning light.

PA7 (Buzzer): Seatbelt warning audio alert.

How It Works

The potentiometer (PA0) represents the car's speed.

When the car is moving (value > 500), if the seatbelt is not fastened (SW1 OFF), the system will activate the LED and Buzzer.

When the SW1 is ON, indicating the seatbelt is fastened, both the LED and Buzzer will turn off.

The Serial Monitor prints a warning message ("⚠️ Fasten Seatbelt!") when the seatbelt is not fastened and the car is moving.

Code Example
#define SEATBELT_SENSOR PA1  // SW1 (Slide Switch for seatbelt)
#define CAR_SPEED PA0         // Potentiometer simulating car speed
#define SEATBELT_LED PA6      // LED warning
#define BUZZER PA7            // Buzzer warning

void setup() {
  pinMode(SEATBELT_SENSOR, INPUT);
  pinMode(CAR_SPEED, INPUT);
  pinMode(SEATBELT_LED, OUTPUT);
  pinMode(BUZZER, OUTPUT);
  digitalWrite(SEATBELT_LED, LOW);
  digitalWrite(BUZZER, LOW);
  Serial.begin(9600);
}

void loop() {
  int speed = analogRead(CAR_SPEED);                 // 0-1023
  bool seatbeltFastened = digitalRead(SEATBELT_SENSOR); // HIGH = fastened, LOW = not fastened

  // Trigger warning if car is "moving" and seatbelt not fastened
  if (speed > 500 && !seatbeltFastened) {           
    digitalWrite(SEATBELT_LED, HIGH);              
    digitalWrite(BUZZER, HIGH);                    
    Serial.println("⚠️ Fasten Seatbelt!");         
  } else {
    digitalWrite(SEATBELT_LED, LOW);               
    digitalWrite(BUZZER, LOW);                     
  }

  delay(100);  
}

How to Use

Install Wokwi: Open the Wokwi STM32 Nucleo Simulator
.

Create a new project: Copy the code above into the editor.

Connect the components:

Attach SW1 (slide switch) to PA1.

Attach the potentiometer to PA0 for car speed simulation.

Attach PA6 for the LED and PA7 for the buzzer.

Run the simulation:

Toggle the SW1 slide switch to simulate fastening or unfastening the seatbelt.

Adjust the potentiometer to simulate car speed.

Watch the LED light up and hear the buzzer sound when the seatbelt is unfastened and the car is moving.

How to Improve/Extend

Multiple Seatbelts: Use additional switches for each seat to simulate a multi-passenger car.

Display: Integrate an LCD or OLED display to show warnings more clearly.

More Sensors: Add more advanced sensors like Ultrasonic sensors for detecting objects when the car is reversing.

GitHub Link

Feel free to clone or fork this project to experiment and build upon it!
🔗 [GitHub Repository Link]: https://github.com/vinayagamoorthy05/STM32-Automotive-Seat-Belt-Reminder

Next Steps/Ideas:

Incorporate CAN Protocol: Add communication with other car systems using CAN bus for more realistic simulation.

Car Speed Measurement: Integrate a real speed sensor if available.

Extended Alerts: Add more advanced alarm patterns (e.g., increasing buzzer frequency based on car speed).

Conclusion:

This project is a simple yet innovative automotive simulation project that demonstrates basic embedded systems concepts, including digital inputs, output control, and sensor simulation. It’s great for learning about automotive safety systems and could be expanded with more features for a complete simulation of a real-world system.
