# CODE USED IN TINKERCAD PLATFORM:

const int pingPin = 7;

int red=11;

int blue=10;

int green=9;

#include <Adafruit_NeoPixel.h>
 
#define PIN      6

#define N_LEDS 6
 
Adafruit_NeoPixel strip = Adafruit_NeoPixel(N_LEDS, PIN, NEO_GRB + NEO_KHZ800);
 
int motorPin1 = 3;

int motorPin2 = 4;

const int c = 261;

const int d = 294;

const int e = 329;

const int f = 349;

const int g = 391;

const int gS = 415;

const int a = 440;

const int aS = 455;

const int b = 466;

const int cH = 523;

const int cSH = 554;

const int dH = 587;

const int dSH = 622;

const int eH = 659;

const int fH = 698;

const int fSH = 740;

const int gH = 784;

const int gSH = 830;

const int aH = 880;


const int buzzerPin = 8; // Digital Pin 8

const int ledPin1 = 12;  // Digital Pin 12

const int ledPin2 = 13;  // Digital Pin 13 Built In Led can Change it if you want

int counter = 0;

// include the library code:

#include <LiquidCrystal.h>

// initialize the library with the numbers of the interface pins

LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

void setup() 

{
  
 digitalWrite(motorPin1, HIGH);

   digitalWrite(motorPin2, HIGH);

 Serial.begin(9600);

 pinMode(red,OUTPUT);

pinMode(blue,OUTPUT);

pinMode(green,OUTPUT);

  strip.begin();

// set up the LCD's number of columns and rows:

  lcd.begin(16, 2);

  // Print a message to the LCD.

  lcd.print("GROUP SEVEN");

  //Setup pin modes

  pinMode(buzzerPin, OUTPUT); // Digital Pin 8

  pinMode(ledPin1, OUTPUT);  // Digital Pin 12

  pinMode(ledPin2, OUTPUT); // Digital Pin 13 Built In Led can Change it if you want

}

void loop()

{

  pinMode(pingPin, OUTPUT);

  digitalWrite(pingPin, LOW);

  delayMicroseconds(2);

  digitalWrite(pingPin, HIGH);

  delayMicroseconds(5);

  digitalWrite(pingPin, LOW);

  // establish variables for duration of the ping, and the distance result

  // in inches and centimeters:

  long duration, inches, cm;

  // The PING))) is triggered by a HIGH pulse of 2 or more microseconds.

  // Give a short LOW pulse beforehand to ensure a clean HIGH pulse:

  pinMode(pingPin, OUTPUT);

  digitalWrite(pingPin, LOW);

  delayMicroseconds(2);

  digitalWrite(pingPin, HIGH);

  delayMicroseconds(5);

  digitalWrite(pingPin, LOW);


  // The same pin is used to read the signal from the PING))): a HIGH pulse

  // whose duration is the time (in microseconds) from the sending of the ping

  // to the reception of its echo off of an object.

  pinMode(pingPin, INPUT);

  duration = pulseIn(pingPin, HIGH);

  inches = microsecondsToInches(duration);

  cm = microsecondsToCentimeters(duration);

if(inches<10)

{

  digitalWrite(red,HIGH);

  digitalWrite(blue,LOW);

  digitalWrite(green,LOW);

}

  if(inches>50)

{

  digitalWrite(red,LOW);

  digitalWrite(blue,LOW);

  digitalWrite(green,HIGH);

}

  if(inches>10 && inches<50)

{

  digitalWrite(red,LOW);

  digitalWrite(blue,HIGH);

  digitalWrite(green,LOW);

}

  chase(strip.Color(255, 0, 0)); // Red

  chase(strip.Color(0, 255, 0)); // Green

  chase(strip.Color(0, 0, 255)); // Blue

  Serial.print(inches);

  Serial.print("in, ");

  Serial.print(cm);

  Serial.print("cm");

  Serial.println();

  delay(100);

 // set the cursor to column 0, line 1

  // (note: line 1 is the second row, since counting begins with 0):

  lcd.setCursor(0, 1);

  // print the number of seconds since reset:

  lcd.print(millis() / 1000);
  
  //Play first section

  firstSection();

  //Play second section

  secondSection();

  //Variant 1

  beep(f, 250);  

  beep(gS, 500);  

  beep(f, 350);  

  beep(a, 125);

  beep(cH, 500);

  beep(a, 375);  

  beep(cH, 125);

  beep(eH, 650);

  delay(500);

  //Repeat second section

  secondSection();

  //Variant 2

  beep(f, 250);  

  beep(gS, 500);  

  beep(f, 375);  

  beep(cH, 125);

  beep(a, 500);  

  beep(f, 375);  

  beep(cH, 125);

  beep(a, 650);  

  delay(650);

}
 
long microsecondsToInches(long microseconds) 

{

  // According to Parallax's datasheet for the PING))), there are 73.746

  // microseconds per inch (i.e. sound travels at 1130 feet per second).

  // This gives the distance travelled by the ping, outbound and return,

  // so we divide by 2 to get the distance of the obstacle.


  return microseconds / 74 / 2;

}

long microsecondsToCentimeters(long microseconds) 

{

  // The speed of sound is 340 m/s or 29 microseconds per centimeter.

  // The ping travels out and back, so to find the distance of the object we

  // take half of the distance travelled.

  return microseconds / 29 / 2;

}

static void chase(uint32_t c) 

{

  for(uint16_t i=0; i<strip.numPixels()+4; i++)

 {

      strip.setPixelColor(i  , c); // Draw new pixel

      strip.setPixelColor(i-4, 0); // Erase pixel a few steps back

      strip.show();

      delay(25);

  }

}

 void beep(int note, int duration)

{

  //Play tone on buzzerPin

  tone(buzzerPin, note, duration);

  //Play different LED depending on value of 'counter'

  if(counter % 2 == 0)

  {

    digitalWrite(ledPin1, HIGH);

    delay(duration);

    digitalWrite(ledPin1, LOW);

  }

else

  {

    digitalWrite(ledPin2, HIGH);

    delay(duration);

    digitalWrite(ledPin2, LOW);

  }

  //Stop tone on buzzerPin

  noTone(buzzerPin);

  delay(50);

  //Increment counter

  counter++;
}

void firstSection()

{

  beep(a, 500);

  beep(a, 500);    

  beep(a, 500);

  beep(f, 350);

  beep(cH, 150);  

  beep(a, 500);

  beep(f, 350);

  beep(cH, 150);

  beep(a, 650);

  delay(500);

  beep(eH, 500);

  beep(eH, 500);

  beep(eH, 500);

  beep(fH, 350);

  beep(cH, 150);

  beep(gS, 500);

  beep(f, 350);

  beep(cH, 150);

  beep(a, 650);

  delay(500);

}

void secondSection()

{

  beep(aH, 500);

  beep(a, 300);

  beep(a, 150);

  beep(aH, 500);

  beep(gSH, 325);

  beep(gH, 175);

  beep(fSH, 125);

  beep(fH, 125);  
  
  beep(fSH, 250);

  delay(325);

  beep(aS, 250);

  beep(dSH, 500);

  beep(dH, 325);  

  beep(cSH, 175); 
 
  beep(cH, 125);  

  beep(b, 125);  

  beep(cH, 250);  

  delay(350);

} 
