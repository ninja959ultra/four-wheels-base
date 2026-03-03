# four-wheels-base

```
#include <Arduino.h>

int inp1 = 36;
int inp2 = 37;
int inp3 = 38;
int inp4 = 39;
int inp5 = 40;
int inp6 = 41;
int inp7 = 42;
int inp8 = 43;
int enb1 = 2;
int enb2 = 3;
int enb3 = 4;
int enb4 = 5;


void setup() {
    pinMode(inp1, OUTPUT);
    pinMode(inp2, OUTPUT);
    pinMode(inp3, OUTPUT);
    pinMode(inp4, OUTPUT);
    pinMode(inp5, OUTPUT);
    pinMode(inp6, OUTPUT);
    pinMode(inp7, OUTPUT);
    pinMode(inp8, OUTPUT);
    pinMode(enb1, OUTPUT);
    pinMode(enb2, OUTPUT);
    pinMode(enb3, OUTPUT);
    pinMode(enb4, OUTPUT);
}

void moveForward() {
    digitalWrite(inp1, HIGH);
    digitalWrite(inp2, LOW);
    digitalWrite(inp3, HIGH);
    digitalWrite(inp4, LOW);
    digitalWrite(inp5, HIGH);
    digitalWrite(inp6, LOW);
    digitalWrite(inp7, LOW);
    digitalWrite(inp8, HIGH);

    analogWrite(enb1, 100);
    analogWrite(enb2, 100);
    analogWrite(enb3, 100);
    analogWrite(enb4, 100);
}

void moveBackward() {
    digitalWrite(inp1, LOW);
    digitalWrite(inp2, HIGH);
    digitalWrite(inp3, LOW);
    digitalWrite(inp4, HIGH);
    digitalWrite(inp5, LOW);
    digitalWrite(inp6, HIGH);
    digitalWrite(inp7, HIGH);
    digitalWrite(inp8, LOW);

    analogWrite(enb1, 100);
    analogWrite(enb2, 100);
    analogWrite(enb3, 100);
    analogWrite(enb4, 100);
}

void turnLeft() {
    digitalWrite(inp1, HIGH);
    digitalWrite(inp2, LOW);
    digitalWrite(inp3, LOW);
    digitalWrite(inp4, HIGH);
    digitalWrite(inp5, LOW);
    digitalWrite(inp6, HIGH);
    digitalWrite(inp7, LOW);
    digitalWrite(inp8, HIGH);

    analogWrite(enb1, 100);
    analogWrite(enb2, 100);
    analogWrite(enb3, 100);
    analogWrite(enb4, 100);
}

void turnRight() {
    digitalWrite(inp1, LOW);
    digitalWrite(inp2, HIGH);
    digitalWrite(inp3, HIGH);
    digitalWrite(inp4, LOW);
    digitalWrite(inp5, HIGH);
    digitalWrite(inp6, LOW);
    digitalWrite(inp7, HIGH);
    digitalWrite(inp8, LOW);

    analogWrite(enb1, 100);
    analogWrite(enb2, 100);
    analogWrite(enb3, 100);
    analogWrite(enb4, 100);
}

void stop() {
    digitalWrite(inp1, LOW);
    digitalWrite(inp2, LOW);
    digitalWrite(inp3, LOW);
    digitalWrite(inp4, LOW);
    digitalWrite(inp5, LOW);
    digitalWrite(inp6, LOW);

    analogWrite(enb1, 0);
    analogWrite(enb2, 0);
    analogWrite(enb3, 0);
    analogWrite(enb4, 0);
}

void loop() {
    
}
```
