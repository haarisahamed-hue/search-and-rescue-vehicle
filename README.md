// Search and Rescue Vehicle (rebuilt version)
#include <SoftwareSerial.h>

SoftwareSerial bluetooth(2, 3);   // RX, TX

const int PIR = 4;
const int IN1 = 5, IN2 = 6, IN3 = 7, IN4 = 8;  // L298N
const int TRIG = 9, ECHO = 10;
const int GAS = A0;

const int SAFE_CM = 20;
const int GAS_LIMIT = 400;        // adjust after testing

char command = 'S';
unsigned long lastReport = 0;

void drive(int a, int b, int c, int d) {
  digitalWrite(IN1, a);
  digitalWrite(IN2, b);
  digitalWrite(IN3, c);
  digitalWrite(IN4, d);
}

float readDistance() {
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);
  long duration = pulseIn(ECHO, HIGH, 30000);
  if (duration == 0) return 999;  // no echo
  return duration * 0.0343 / 2;
}

void readCommand(Stream &port) {
  if (!port.available()) return;
  char c = toupper(port.read());
  if (c == 'F' || c == 'B' || c == 'L' || c == 'R' || c == 'S') command = c;
}

void setup() {
  Serial.begin(9600);
  bluetooth.begin(9600);
  pinMode(PIR, INPUT);
  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);
  for (int pin = IN1; pin <= IN4; pin++) pinMode(pin, OUTPUT);
}

void loop() {
  readCommand(bluetooth);
  readCommand(Serial);            // for testing over USB

  float distance = readDistance();
  if (command == 'F' && distance < SAFE_CM) command = 'S';

  if (command == 'F')      drive(HIGH, LOW, HIGH, LOW);
  else if (command == 'B') drive(LOW, HIGH, LOW, HIGH);
  else if (command == 'L') drive(LOW, HIGH, HIGH, LOW);
  else if (command == 'R') drive(HIGH, LOW, LOW, HIGH);
  else                     drive(LOW, LOW, LOW, LOW);

  if (millis() - lastReport >= 1000) {
    lastReport = millis();
    String report = "Distance: " + String(distance) + " cm";
    report += " | Motion: " + String(digitalRead(PIR) ? "YES" : "no");
    int gas = analogRead(GAS);
    report += " | Gas: " + String(gas);
    if (gas > GAS_LIMIT) report += " WARNING";
    Serial.println(report);
    bluetooth.println(report);
  }
  delay(50);
}
