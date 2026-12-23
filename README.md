# autonomous-industrial-transport-rover
An Autonomous Industrial Transport Rover is a smart robotic vehicle designed to transport materials and goods within industries and warehouses without human intervention. It uses sensors for navigation, obstacle detection, and collision avoidance, improving safety, reducing manual labor, and increasing operational efficiency.

#include <Servo.h>

// Motor driver pins
#define IN1 22
#define IN2 23
#define IN3 24
#define IN4 25
#define ENA 5
#define ENB 6

// Ultrasonic sensor pins
#define TRIG 30
#define ECHO 31

// Servo motor
Servo scanServo;
#define SERVO_PIN 9

int motorSpeed = 150;
int safeDistance = 25;

long duration;
int distance;

void setup() {
  Serial.begin(9600);

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

  pinMode(ENA, OUTPUT);
  pinMode(ENB, OUTPUT);

  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);

  scanServo.attach(SERVO_PIN);
  scanServo.write(90);

  stopRobot();
  delay(1000);
}

void loop() {

  scanServo.write(90);
  delay(300);

  distance = getDistance();

  Serial.print("Distance: ");
  Serial.println(distance);

  if (distance > safeDistance) {
    moveForward();
  }
  else {
    stopRobot();
    delay(300);

    moveBackward();
    delay(400);

    stopRobot();
    delay(300);

    int rightDistance = lookRight();
    int leftDistance = lookLeft();

    scanServo.write(90);
    delay(300);

    if (rightDistance > leftDistance) {
      turnRight();
      delay(500);
    }
    else {
      turnLeft();
      delay(500);
    }

    stopRobot();
    delay(200);
  }
}

// Measure distance
int getDistance() {
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);

  duration = pulseIn(ECHO, HIGH, 30000);

  if (duration == 0) {
    return 0;
  }

  return duration * 0.034 / 2;
}

// Look right
int lookRight() {
  scanServo.write(30);
  delay(500);
  return getDistance();
}

// Look left
int lookLeft() {
  scanServo.write(150);
  delay(500);
  return getDistance();
}

// Move forward
void moveForward() {
  analogWrite(ENA, motorSpeed);
  analogWrite(ENB, motorSpeed);

  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

// Move backward
void moveBackward() {
  analogWrite(ENA, motorSpeed);
  analogWrite(ENB, motorSpeed);

  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

// Turn right
void turnRight() {
  analogWrite(ENA, motorSpeed);
  analogWrite(ENB, motorSpeed);

  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

// Turn left
void turnLeft() {
  analogWrite(ENA, motorSpeed);
  analogWrite(ENB, motorSpeed);

  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

// Stop robot
void stopRobot() {
  analogWrite(ENA, 0);
  analogWrite(ENB, 0);

  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}
