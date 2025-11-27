# 🔆 Arduino Potentiometer LED Brightness Control (PWM)
A simple Arduino project demonstrating analog input and PWM output to control LED brightness using a potentiometer.

## 🎯 Introduction / Objective

This project shows how a potentiometer (variable resistor) can be used to control the brightness of an LED.  
The Arduino reads the analog value from the potentiometer and uses PWM (Pulse Width Modulation) to adjust the LED brightness smoothly.

🌀 **Turn the knob → LED gets brighter or dimmer**

This is a beginner-friendly project that teaches:

- How a potentiometer works  
- How Arduino converts knob rotation into numbers  
- How LED brightness can be controlled smoothly  

---

## ⚙️ Components Used

| Component | Qty | Description |
|----------|-----|-------------|
| Arduino UNO | 1 | Main microcontroller |
| Breadboard | 1 | Used for wiring |
| LED | 1 | Output device |
| 470Ω Resistor | 1 | Protects the LED from high current |
| Potentiometer (47kΩ or 50kΩ) | 1 | Used to adjust LED brightness |
| Jumper Wires | As needed | For making connections |

> 💡 **Note:**  
> I used a **47 kΩ potentiometer** instead of a **50 kΩ**.  
> It works exactly the same — only brightness change speed becomes slightly different which is not noticeable.

## 🔌 Circuit Diagram / Wiring

### Connections:

**LED:**
- Arduino Pin 9 → 470Ω Resistor → LED Anode (+)
- LED Cathode (–) → GND

**Potentiometer:**
- Center pin → A0
- Left pin → +5V
- Right pin → GND

---

### Breadboard View
![Breadboard View](images/Breadboard.png)

### Schematic View
![Schematic Diagram](images/Schematic.png)

## ⚙️ How It Works

- The **potentiometer** acts like a variable resistor that changes voltage between **0–5V**.
- Arduino reads this voltage using the **A0 analog input**.
- The analog value ranges from **0 to 1023**.
- The **LED** is connected to **Pin 9**, which supports **PWM** (Pulse Width Modulation).
- The analog value is converted to a PWM value (0–255) using:
- PWM value = potValue / 4
- Arduino sends this **PWM signal** to the LED to simulate the corresponding brightness level.

### Step-by-Step Explanation:

1. **Turn the potentiometer knob**  
   - The potentiometer acts as a **variable resistor**, changing the voltage at its center pin from **0V to 5V**.

2. **Arduino reads the analog voltage**  
   - The center pin of the potentiometer is connected to **A0**.  
   - Arduino uses `analogRead(A0)` to get a value between **0 and 1023**.

3. **Convert analog value to PWM**  
   - Pin 9 on Arduino supports **PWM** (Pulse Width Modulation).  
   - To map the analog value (0–1023) to PWM (0–255), the value is divided by 4:  

4. **Send PWM to LED**  
- Arduino outputs the PWM signal on **Pin 9** using `analogWrite()`.  
- PWM simulates different brightness levels by **turning the LED on and off very fast**.

5. **Observe LED brightness change**  
- Turning the knob changes the voltage → Arduino reads the new value → LED brightness **smoothly adjusts**.

**In short:**  
🔁 Turn knob → Arduino reads new value → LED brightness changes smoothly using PWM

---

## 🔄 Simple Logic Flow
Start
->
Read Potentiometer Value
->
Convert Value to PWM
->
Send PWM to LED
->
Repeat

## 💻 Code Explanation

```cpp
int potPin = A0;        // Potentiometer center pin
int potValue = 0;       // Stores the analog value
int led = 9;            // LED connected to PWM pin 9

void setup() {
  pinMode(led, OUTPUT);   // Set LED pin as output
}

void loop() {
  potValue = analogRead(potPin);   // Read analog value (0–1023)

  analogWrite(led, potValue / 4);  // Convert to 0–255 PWM and send to LED

  delay(10);   // Small delay to prevent flicker/noise
}
```

### 🎬 Demo / Result  
[▶️ Watch Demo Video](videos/output 1.mp4)

## 🧩 Challenges and Learning

### 🔹 Challenges Faced:
- **Understanding PWM:**  
  Learning how the LED looks dim/bright even though it turns ON/OFF very fast.
- **Low brightness flicker:**  
  Understanding how at very low PWM values, the LED flickered slightly (normal in real hardware, not in Tinkercad).


### 🔹 What I Learned:
- How **analog inputs (0–1023)** work in Arduino.
- How **PWM outputs (0–255)** control brightness.
- How **mapping values** lets you control different devices.

---
💡 **Learning Outcome:**  
This project builds a strong understanding of **analog input, PWM, and real-world electronics** — a foundation for sensors, motors, and dimmable lighting systems.


## 🚀 Next Steps / Enhancements

### 🔹 Future Improvements:
- **Add an OLED or LCD Display:**  
  Show the current brightness value on screen.
- **Smooth the brightness transitions:**  
  Add averaging to remove noise from the potentiometer.
- **Use multiple LEDs:**  
  Create a bar graph brightness indicator.
- **Add EEPROM storage:**  
  Save the last brightness value.

