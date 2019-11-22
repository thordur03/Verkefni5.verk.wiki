# Verkefni 6

## 6.1 Pushbutton (Digital Input)
1. Ljósið slekkur ekki á sér
2. Því takkinn mælir gnd
```c++
int buttonState = 0;

void setup()
{
  pinMode(2, INPUT);
  pinMode(13, OUTPUT);
}

void loop()
{

  buttonState = digitalRead(2);

  if (buttonState == LOW) {
    digitalWrite(13, HIGH);
  } else {
    digitalWrite(13, LOW);
  }
  delay(10); 
}
```
## 5.2 Potentiometer (Analog Input)
1. ADC breytir voltum frá 0 upp í 5 í númer frá 0 til 1023
2. með analog höfum við range frá 0 og til 1023 en ef við notum digital ertu bara með annað hvor 0 eða 1 þannig peran blikkar annaðhvort hægt eða hratt ekkert á milli
```c++´
int sensorValue = 0;

void setup()
{
  pinMode(A0, INPUT);
  pinMode(13, OUTPUT);
}

void loop()
{
  
  sensorValue = analogRead(A0);
  
  digitalWrite(13, HIGH);
  
  delay(sensorValue); 
  
  digitalWrite(13, LOW);
  
  delay(sensorValue); 
}
```