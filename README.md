# four-wheels-base

```
#include <IRremote.hpp>
#define IR_RECEIVE_PIN 6


int inp1 = 35;
int inp2 = 34;
int inp3 = 37;
int inp4 = 36;
int inp5 = 31;
int inp6 = 30;
int inp7 = 33;
int inp8 = 32;
int enb1 = 2;
int enb2 = 3;
int enb3 = 4;
int enb4 = 5;
int stby1 = 28;
int stby2 = 29;


void setup() {
    for (byte i=28; i<38; i++) {
        pinMode(i, OUTPUT);
    }

    for (byte i=2; i<6; i++) {
        pinMode(i, OUTPUT);
    }

    digitalWrite(stby1, HIGH);
    digitalWrite(stby2, HIGH);

    IrReceiver.begin(IR_RECEIVE_PIN, ENABLE_LED_FEEDBACK); // Start the receive

    Serial.begin(9600);
}

void moveForward() {
    digitalWrite(inp1, HIGH);
    digitalWrite(inp2, LOW); // down right
    digitalWrite(inp3, LOW);
    digitalWrite(inp4, HIGH); // up right
    digitalWrite(inp5, HIGH);
    digitalWrite(inp6, LOW); // up left
    digitalWrite(inp7, HIGH);
    digitalWrite(inp8, LOW); // down left

    analogWrite(enb1, 200);
    analogWrite(enb2, 200);
    analogWrite(enb3, 200);
    analogWrite(enb4, 200);
}

void moveBackward() {
    digitalWrite(inp1, LOW);
    digitalWrite(inp2, HIGH);
    digitalWrite(inp3, HIGH);
    digitalWrite(inp4, LOW);
    digitalWrite(inp5, LOW);
    digitalWrite(inp6, HIGH);
    digitalWrite(inp7, LOW);
    digitalWrite(inp8, HIGH);

    analogWrite(enb1, 200);
    analogWrite(enb2, 200);
    analogWrite(enb3, 200);
    analogWrite(enb4, 200);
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

    analogWrite(enb1, 200);
    analogWrite(enb2, 200);
    analogWrite(enb3, 200);
    analogWrite(enb4, 200);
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

    analogWrite(enb1, 200);
    analogWrite(enb2, 200);
    analogWrite(enb3, 200);
    analogWrite(enb4, 200);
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

    static long lastSignal = 0;   // يخزن آخر إشارة تم ضغطها

    if (IrReceiver.decode()) {

        lastSignal = IrReceiver.decodedIRData.decodedRawData;

        Serial.print("New Signal: ");
        Serial.println(lastSignal, HEX);

        IrReceiver.resume();

    }

    // تنفيذ الحركة بناءً على آخر إشارة محفوظة
    switch(lastSignal) {


        case 0: // Ignore
            
        case 0xE718FF00:
            moveForward();
            break;

        case 0xAD52FF00:
            moveBackward();
            break;

        case 0xF708FF00:
            turnLeft();
            break;

        case 0xA55AFF00:
            turnRight();
            break;

        case 0xE31CFF00:
            stop();
            break;

      
    }
}

```        
