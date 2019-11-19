# Verkefni 6

## 6.1 Pushbutton (Digital Input)
1. Ljósið slekkur ekki á sér
2. Því takkinn mælir gnd
```arduino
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
2. 