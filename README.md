# AI-smart-blind-stick
const int trigPin = 6;
const int echoPin = 7;
const int ledPin = 4;
const int buzzer1 = 5;
const int buzzer2 = 3;
long duration;
int distance;
void setup() {
  Serial.begin(9600);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(ledPin, OUTPUT);
  pinMode(buzzer1, OUTPUT);
  pinMode(buzzer2, OUTPUT);
}
void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  duration = pulseIn(echoPin, HIGH);
  distance = duration * 0.034 / 2;
  if (distance > 0 && distance < 40) {
    digitalWrite(ledPin, HIGH);
    digitalWrite(buzzer1, HIGH);
    digitalWrite(buzzer2, HIGH);
  } 
  else {
    digitalWrite(ledPin, LOW);
    digitalWrite(buzzer1, LOW);
    digitalWrite(buzzer2, LOW);
  }
  delay(200);
}
