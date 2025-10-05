/*
 * Water Level Monitoring System using HC-SR04 and OLED Display
 * 
 * Description:
 * This Arduino-based system measures the water level in a tank using an HC-SR04 ultrasonic sensor
 * and displays the percentage on an SSD1306 OLED display. The measured distance from the sensor
 * to the water surface is mapped to a percentage value, where 100% represents a full tank and 0%
 * represents an empty tank.
 *
 * Components & Pin Connections:
 * - HC-SR04 Ultrasonic Sensor:
 *   - TRIG -> D9
 *   - ECHO -> D10
 *   - VCC  -> 5V
 *   - GND  -> GND
 *
 * - SSD1306 OLED Display:
 *   - SDA  -> A4 (Arduino Uno)
 *   - SCL  -> A5 (Arduino Uno)
 *   - VCC  -> 3.3V or 5V
 *   - GND  -> GND
 *
 * Code by: kitkraft.in
 */

#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define TRIG_PIN 9   // Ultrasonic Sensor Trigger Pin
#define ECHO_PIN 10  // Ultrasonic Sensor Echo Pin
#define SCREEN_WIDTH 128  // OLED display width
#define SCREEN_HEIGHT 64  // OLED display height
#define OLED_RESET    -1  // Reset pin (not used)

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

// Tank dimensions
const int minDistance = 6;  // Min distance (sensor to full water level) in cm
const int maxDistance = 22; // Max distance (sensor to empty level) in cm

void setup() {
    pinMode(TRIG_PIN, OUTPUT);
    pinMode(ECHO_PIN, INPUT);
    
    Serial.begin(9600);

    if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) { 
        Serial.println("OLED initialization failed!");
        for (;;);
    }

    display.clearDisplay();
    display.setTextSize(1);
    display.setTextColor(WHITE);
}

void loop() {
    int distance = getDistance();
    int waterLevel = map(distance, minDistance, maxDistance, 100, 0);
    waterLevel = constrain(waterLevel, 0, 100); 

    Serial.print("Water Level: ");
    Serial.print(waterLevel);
    Serial.println("%");

    displayWaterLevel(waterLevel);
    delay(1000);
}

// Function to measure distance using HC-SR04
int getDistance() {
    digitalWrite(TRIG_PIN, LOW);
    delayMicroseconds(2);
    digitalWrite(TRIG_PIN, HIGH);
    delayMicroseconds(10);
    digitalWrite(TRIG_PIN, LOW);

    long duration = pulseIn(ECHO_PIN, HIGH);
    int distance = duration * 0.034 / 2;
    return distance;
}

// Function to display water level on OLED
void displayWaterLevel(int level) {
    display.clearDisplay();

    // Display "Water" on one line, "Level" on the next line
    display.setCursor(20, 5);
    display.setTextSize(1);
    display.print("Water");

    display.setCursor(20, 15);
    display.print("Level");

    display.setCursor(0, 30);
    display.setTextSize(3);
    display.print(level);
    display.print("%");

    // Tank Position
    int tankX = 72;  // Shifted to center
    int tankY = 5;
    int tankWidth = 55;  // Increased width
    int tankHeight = 50;

    // Draw tank body with rounded bottom
    display.drawRoundRect(tankX, tankY, tankWidth, tankHeight, 5, WHITE);

    // Draw tank lid
    display.drawLine(tankX + 5, tankY - 3, tankX + tankWidth - 5, tankY - 3, WHITE);
    display.drawLine(tankX + 5, tankY - 3, tankX, tankY, WHITE);
    display.drawLine(tankX + tankWidth - 5, tankY - 3, tankX + tankWidth, tankY, WHITE);

    // Draw inlet pipe on top left
    display.drawLine(tankX + 8, tankY - 6, tankX + 8, tankY - 12, WHITE);
    display.drawLine(tankX + 8, tankY - 12, tankX + 14, tankY - 12, WHITE);
    display.drawLine(tankX + 14, tankY - 12, tankX + 14, tankY - 6, WHITE);

    // Draw water level inside the tank
    int waterHeight = map(level, 0, 100, 0, tankHeight);
    display.fillRoundRect(tankX + 2, tankY + tankHeight - waterHeight, tankWidth - 4, waterHeight, 5, WHITE);

    display.display();
}
