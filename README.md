# Robotics-2
#include <Servo.h>

Servo gate;

int red = 2;
int yellow = 3;
int green = 4;  

int trigPin = 6;
int echoPin = 7;

long duration;
int distance;

void setup() {
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  gate.attach(9);
  gate.write(0); // Gate closed

  Serial.begin(9600);
}

void loop() {
  // Measure distance
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = duration * 0.034 / 2;

  Serial.println(distance);

  if (distance < 20) {
    // Car detected
    digitalWrite(red, LOW);
    digitalWrite(yellow, LOW);
    digitalWrite(green, HIGH);

    gate.write(90); // Open gate
  } else {
    // No car
    digitalWrite(red, HIGH);
    digitalWrite(yellow, LOW);
    digitalWrite(green, LOW);

    gate.write(0); // Close gate
  }

  delay(500);
}
