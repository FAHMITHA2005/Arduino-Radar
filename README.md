# Arduino-Radar
The Arduino Radar system uses an ultrasonic sensor and a servo motor to detect objects within a specific range . The sensor measures distance using echo time, while the servo rotates to scan different angles. The Arduino processes the data and can display distance or trigger alerts when obstacles are detected.
#include <Servo.h>

const int trigPin = 9;
const int echoPin = 10;
const int servoPin = 11;

Servo myServo;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(9600);
  myServo.attach(servoPin);
}

void loop() {
  // Rotate from 15 to 165 degrees
  for (int i = 15; i <= 165; i++) {
    myServo.write(i);
    delay(30);
    int distance = calculateDistance();
    sendData(i, distance);
  }
  // Rotate back from 165 to 15 degrees
  for (int i = 165; i > 15; i--) {
    myServo.write(i);
    delay(30);
    int distance = calculateDistance();
    sendData(i, distance);
  }
}

int calculateDistance() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  
  long duration = pulseIn(echoPin, HIGH);
  int distance = duration * 0.034 / 2;
  return (distance > 40) ? 40 : distance; // Cap distance at 40cm
}

void sendData(int angle, int dist) {
  Serial.print(angle);
  Serial.print(",");
  Serial.print(dist);
  Serial.print("."); // End marker for Processing
}
