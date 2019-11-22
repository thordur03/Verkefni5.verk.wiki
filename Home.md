# Verkefni 5

## 5.1 Pushbutton (Digital Input)

<a href="youtube.com/watch?v=53QuGf-Fnsk&feature=youtu.be" target="_blank"><img src="https://i.imgur.com/dEPSzc1.png" 
alt="youtube video" width="240" height="180" /></a> 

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
<a href="https://www.youtube.com/watch?v=BqHdm97uwBE&feature=youtu.be" target="_blank"><img src="https://i.imgur.com/Gx0WQjN.png" 
alt="youtube video" width="240" height="180" /></a>

1. ADC breytir voltum frá 0 upp í 5 í númer frá 0 til 1023
2. með analog höfum við range frá 0 og til 1023 en ef við notum digital ertu bara með annað hvor 0 eða 1 þannig peran blikkar annaðhvort hægt eða hratt ekkert á milli
```c++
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
## 5.3 Using the Serial Monitor

1. baud númerið breytir hversu hratt talvan sendir bita yfir á arduino 
## 5.4 Photoresistor (Analog Input)
1. Því að photoresistorinn maælir frá 0-1023 en LED ljós tekur bara inn 0-255 þannig við notum map til að breyta því
## 5.5 Ultra sonic distance sensor

<a href="https://www.youtube.com/watch?v=53QuGf-Fnsk&feature=youtu.be" target="_blank"><img src="https://i.imgur.com/iIvLViX.png" 
alt="youtube video" width="240" height="180" /></a>

2. Pulsein mælir í millasekúndum hversu lengi það tekur að ljós fari frá HIGH til LOW eða öfugt

```c++
int distanceThreshold = 0;

int cm = 0;



long readUltrasonicDistance(int triggerPin, int echoPin)
{
  pinMode(triggerPin, OUTPUT);  // Clear the trigger
  digitalWrite(triggerPin, LOW);
  delayMicroseconds(2);
  // Sets the trigger pin to HIGH state for 10 microseconds
  digitalWrite(triggerPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(triggerPin, LOW);
  pinMode(echoPin, INPUT);
  // Reads the echo pin, and returns the sound wave travel time in microseconds
  return pulseIn(echoPin, HIGH);
}

void setup()
{
  Serial.begin(9600);

  pinMode(2, OUTPUT);
  pinMode(3, OUTPUT);
  pinMode(4, OUTPUT);
}

void loop()
{
  // set threshold distance to activate LEDs
  distanceThreshold = 350;
  // measure the ping time in cm
  cm = 0.01723 * readUltrasonicDistance(7, 6);
  // convert to inches by dividing by 2.54
  inches = (cm / 2.54);
  Serial.print(cm);
  Serial.print("cm, ");

  
  if (cm > distanceThreshold) {
    digitalWrite(2, LOW);
    digitalWrite(3, LOW);
    digitalWrite(4, LOW);
  }
  if (cm <= distanceThreshold && cm > distanceThreshold - 100) {
    digitalWrite(2, HIGH);
    digitalWrite(3, LOW);
    digitalWrite(4, LOW);
  }
  if (cm <= distanceThreshold - 100 && cm > distanceThreshold - 250) {
    digitalWrite(2, HIGH);
    digitalWrite(3, HIGH);
    digitalWrite(4, LOW);
  }
  if (cm <= distanceThreshold - 250 && cm > distanceThreshold - 350) {
    digitalWrite(2, HIGH);
    digitalWrite(3, HIGH);
    digitalWrite(4, HIGH);
  }
  if (cm <= distanceThreshold - 350) {
    digitalWrite(2, HIGH);
    digitalWrite(3, HIGH);
    digitalWrite(4, HIGH);
  }
  delay(100); // Wait for 100 millisecond(s)
}
```


## 5.6 Project 5: Mood Cue (servo motor)
1. capasitor hjálpar við að slétta spennubreytinganar þegar servoinn hreyfist
2.því þeir eru oft notaðir fyrir hendur á robot eða stýri á RC bíl og það þarf ekki meiri snúning fyrir það
## 5.7
1. Duty cycle er hversu lengi það gefur og það frecency er hversu oft það gefur rafmagn
2.Frequency er mæld með því að skoða hversu margar bylgjur af rafmagni koma á sekúndu.