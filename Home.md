Welcome to the TEJ3M-arduino-group wiki!
![](https://i.ibb.co/gj3M10w/unnamed.jpg)

```
int red = 10;
int yellow = 9;
int green = 8;
int button = 12;

void setup(){
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(button, INPUT);
  digitalWrite(green, HIGH);
}

void loop(){
  if (digitalRead(button)==HIGH){
    delay(15);
    if (digitalRead(button)==HIGH){
      changeLights();
      delay(13000);
    }
  }
}
void changeLights(){
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  delay(3000);

  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(3000);

  digitalWrite(yellow, HIGH);
  digitalWrite(red, LOW);
  delay(3000);
  
  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  delay(3000);
}

```
April 26

![](https://i.ibb.co/JcFN8fV/IMG-3395.jpg)

```
/*
  Showing number 0-9 on a Common Anode 7-segment LED display
  Displays the numbers 0-9 on the display, with one second inbetween.
    A
   ---
F |   | B
  | G |
   ---
E |   | C
  |   |
   ---
    D
  This example code is in the public domain.
 */
 
// Pin 2-8 is connected  to the 7 segments of the display.

int pinA = 2;
int pinB = 3;
int pinC  = 4;
int pinD = 5;
int pinE = 6;
int pinF = 7;
int pinG = 8;
int  D1 = 9;
int D2 = 10;
int D3 = 11;
int D4 = 12;

// the setup routine  runs once when you press reset:
void setup() {                
  // initialize  the digital pins as outputs.
  pinMode(pinA, OUTPUT);     
  pinMode(pinB,  OUTPUT);     
  pinMode(pinC, OUTPUT);     
  pinMode(pinD, OUTPUT);     
  pinMode(pinE, OUTPUT);     
  pinMode(pinF, OUTPUT);     
  pinMode(pinG,  OUTPUT);   
  pinMode(D1, OUTPUT);  
  pinMode(D2, OUTPUT);  
  pinMode(D3,  OUTPUT);  
  pinMode(D4, OUTPUT);  
}

// the loop routine runs over  and over again forever:
void loop() {
  digitalWrite(D1, HIGH);
  digitalWrite(D2,  LOW);
  digitalWrite(D3, LOW);
  digitalWrite(D4, LOW); 
  //0
  digitalWrite(pinA,  LOW);   
  digitalWrite(pinB, HIGH);   
  digitalWrite(pinC, LOW);   
  digitalWrite(pinD, LOW);   
  digitalWrite(pinE, HIGH);   
  digitalWrite(pinF,  LOW);   
  digitalWrite(pinG, LOW);   
  delay(1000);               // wait for  a second
  
  digitalWrite(D1, LOW);
  digitalWrite(D2, HIGH);
  digitalWrite(D3,  LOW);
  digitalWrite(D4, LOW); 
  //1
  digitalWrite(pinA, LOW);   
  digitalWrite(pinB, LOW);   
  digitalWrite(pinC, LOW);   
  digitalWrite(pinD,  HIGH);   
  digitalWrite(pinE, LOW);   
  digitalWrite(pinF, LOW);   
  digitalWrite(pinG, LOW);   
  delay(1000);               // wait for a second
  
  digitalWrite(D1, LOW);
  digitalWrite(D2, LOW);
  digitalWrite(D3,  HIGH);
  digitalWrite(D4, LOW); 
  //2
  digitalWrite(pinA, HIGH);   
  digitalWrite(pinB, HIGH);   
  digitalWrite(pinC, LOW);   
  digitalWrite(pinD,  HIGH);   
  digitalWrite(pinE, LOW);   
  digitalWrite(pinF, HIGH);   
  digitalWrite(pinG, LOW);     
  delay(1000);               // wait for a second

  digitalWrite(D1, LOW);
  digitalWrite(D2, LOW);
  digitalWrite(D3, LOW);
  digitalWrite(D4, HIGH); 
  //3
  digitalWrite(pinA, LOW);   
  digitalWrite(pinB,  HIGH);   
  digitalWrite(pinC, LOW);   
  digitalWrite(pinD, HIGH);   
  digitalWrite(pinE, LOW);   
  digitalWrite(pinF, LOW);   
  digitalWrite(pinG,  HIGH);     
  delay(1000);               // wait for a second
/*  
  //4
  digitalWrite(pinA, HIGH);   
  digitalWrite(pinB, LOW);   
  digitalWrite(pinC,  LOW);   
  digitalWrite(pinD, HIGH);   
  digitalWrite(pinE, HIGH);   
  digitalWrite(pinF, LOW);   
  digitalWrite(pinG, LOW);     
  delay(1000);               // wait for a second
  
  //5
  digitalWrite(pinA, LOW);   
  digitalWrite(pinB, HIGH);   
  digitalWrite(pinC, LOW);   
  digitalWrite(pinD,  LOW);   
  digitalWrite(pinE, HIGH);   
  digitalWrite(pinF, LOW);   
  digitalWrite(pinG, LOW);     
  delay(1000);               // wait for a second
  
  //6
  digitalWrite(pinA, LOW);   
  digitalWrite(pinB, HIGH);   
  digitalWrite(pinC, LOW);   
  digitalWrite(pinD, LOW);   
  digitalWrite(pinE,  LOW);   
  digitalWrite(pinF, LOW);   
  digitalWrite(pinG, LOW);     
  delay(1000);               // wait for a second
  
  //7
  digitalWrite(pinA,  LOW);   
  digitalWrite(pinB, LOW);   
  digitalWrite(pinC, LOW);   
  digitalWrite(pinD,  HIGH);   
  digitalWrite(pinE, HIGH);   
  digitalWrite(pinF, HIGH);   
  digitalWrite(pinG, HIGH);     
  delay(1000);               // wait for a second
  
  //8
  digitalWrite(pinA, LOW);   
  digitalWrite(pinB, LOW);   
  digitalWrite(pinC, LOW);   
  digitalWrite(pinD, LOW);   
  digitalWrite(pinE,  LOW);   
  digitalWrite(pinF, LOW);   
  digitalWrite(pinG, LOW);     
  delay(1000);               // wait for a second

  //9
  digitalWrite(pinA,  LOW);   
  digitalWrite(pinB, LOW);   
  digitalWrite(pinC, LOW);   
  digitalWrite(pinD,  HIGH);   
  digitalWrite(pinE, HIGH);   
  digitalWrite(pinF, LOW);   
  digitalWrite(pinG, LOW);     
  delay(1000);               // wait for a second
  */
}
```
![](https://i.ibb.co/nfWVfJh/unnamed-1.jpg)

April 27
```
///*
//  Showing number 0-9 on a Common Anode 7-segment LED display
//  Displays the numbers 0-9 on the display, with one second inbetween.
//    A
//   ---
//F |   | B
//  | G |
//   ---
//E |   | C
//  |   |
//   ---
//    D
//  */
//
//
const int zero[7] = {HIGH, HIGH, HIGH, HIGH, HIGH, HIGH, LOW};
const int one[7] = {LOW, HIGH, HIGH, LOW, LOW, LOW, LOW};
const int two[7] = {HIGH, HIGH, LOW, HIGH, HIGH, LOW, HIGH};
const int three[7] = {HIGH, HIGH, HIGH, HIGH, LOW, LOW, HIGH};
const int four[7] = {LOW, HIGH, HIGH, LOW, LOW, HIGH, HIGH};
const int five[7] = {HIGH, LOW, HIGH, HIGH, LOW, HIGH, HIGH};
const int six[7] = {HIGH, LOW, HIGH, HIGH, HIGH, HIGH, HIGH};
const int seven[7] = {HIGH, HIGH, HIGH, LOW, LOW, LOW, LOW};
const int eight[7] = {HIGH, HIGH, HIGH, HIGH, HIGH, HIGH, HIGH};
const int nine[7] = {HIGH, HIGH, HIGH, LOW, LOW, HIGH, HIGH};

const int* digits[10] = {zero, one, two, three, four, five, six, seven, eight, nine};

const int firstSegmentPin = 2;
const int lastSegmentPin = 8;

const int firstMuxPin = 9;
const int lastMuxPin = 12;

const int displayDigitCount = 4;

void resetDisplay()
{
for (int i = firstMuxPin; i <= lastMuxPin; ++i)
{
digitalWrite(i, HIGH);
}
}

void writeDisplayDigit(int value, int index)
{
for (int i = 0; i < 7; ++i)
{
digitalWrite(i + firstSegmentPin, digits[value][i]);
}

digitalWrite(index + firstMuxPin, LOW);
}

void writeDisplay(int values[displayDigitCount])
{
for (int i = 0; i < displayDigitCount; ++i)
{
resetDisplay();
writeDisplayDigit(values[i], i);
delay(1);
}
}

// the setup routine runs once when you press reset:
void setup()
{
for (int i = firstSegmentPin; i <= lastMuxPin; ++i)
{
pinMode(i, OUTPUT); // initialize the digital pins as outputs.
}

resetDisplay();
}

// the loop routine runs over and over again forever:
void loop()
{
  int values[4] = {0,0,1,0};
  writeDisplay(values);
  delay(1000);

  values[3] = 9;
  writeDisplay(values);
  delay(1000);

  values[3] = 8;
  writeDisplay(values);
  delay(1000);

  values[3] = 7;
  writeDisplay(values);
  delay(1000);

  values[3] = 6;
  writeDisplay(values);
  delay(1000);

  values[3] = 5;
  writeDisplay(values);
  delay(1000);

  values[3] = 4;
  writeDisplay(values);
  delay(1000);

  values[3] = 3;
  writeDisplay(values);
  delay(1000);

  values[3] = 2;
  writeDisplay(values);
  delay(1000);

  values[3] = 1;
  writeDisplay(values);
  delay(1000);

  values[3] = 0;
  writeDisplay(values);
  delay(1000);
}
```

![](https://i.postimg.cc/fbztpSNF/PXL-20230428-174427997.jpg)


April 28

```
///*
//  Showing number 0-9 on a Common Anode 7-segment LED display
//  Displays the numbers 0-9 on the display, with one second inbetween.
//    A
//   ---
//F |   | B
//  | G |
//   ---
//E |   | C
//  |   |
//   ---
//    D
//  */
//
//
const int zero[7] = {HIGH, HIGH, HIGH, HIGH, HIGH, HIGH, LOW};
const int one[7] = {LOW, HIGH, HIGH, LOW, LOW, LOW, LOW};
const int two[7] = {HIGH, HIGH, LOW, HIGH, HIGH, LOW, HIGH};
const int three[7] = {HIGH, HIGH, HIGH, HIGH, LOW, LOW, HIGH};
const int four[7] = {LOW, HIGH, HIGH, LOW, LOW, HIGH, HIGH};
const int five[7] = {HIGH, LOW, HIGH, HIGH, LOW, HIGH, HIGH};
const int six[7] = {HIGH, LOW, HIGH, HIGH, HIGH, HIGH, HIGH};
const int seven[7] = {HIGH, HIGH, HIGH, LOW, LOW, LOW, LOW};
const int eight[7] = {HIGH, HIGH, HIGH, HIGH, HIGH, HIGH, HIGH};
const int nine[7] = {HIGH, HIGH, HIGH, LOW, LOW, HIGH, HIGH};

// Set up an array of pointers to the digits, so that we can easily index them later
const int* digits[10] = {zero, one, two, three, four, five, six, seven, eight, nine};

// Set up the pin numbers for the first and last segment pins
const int firstSegmentPin = 2;
const int lastSegmentPin = 8;

// Set up the pin numbers for the first and last multiplexor pins
const int firstMuxPin = 9;
const int lastMuxPin = 12;

// Set the number of digits to display
const int displayDigitCount = 4;

// Set up the button pin number
int button = 13;



// Function to reset the display by turning off all the multiplexor pins
void resetDisplay()
{
  for (int i = firstMuxPin; i <= lastMuxPin; ++i)
  {
    digitalWrite(i, HIGH);
  }
}



// Function to light up the segments of a specific digit based on its value
void writeDisplayDigit(int value, int index)
{
  for (int i = 0; i < 7; ++i)
  {
    // Set the segment pin to the appropriate value (HIGH or LOW) based on the digit's array
    digitalWrite(i + firstSegmentPin, digits[value][i]);
  }
  // Turn on the specific multiplexor pin to display the digit
  digitalWrite(index + firstMuxPin, LOW);
}


// Function to display an array of values on the LED display, one digit at a time
void writeDisplay(int values[displayDigitCount])
{
  for (int i = 0; i < displayDigitCount; ++i)
  {
    // Reset the display by turning off all the multiplexor pins
    resetDisplay();
    // Light up the segments of the current digit
    writeDisplayDigit(values[i], i);
    // Delay for a short period to allow the segment to be displayed
    delay(1);
  }
}



// the setup routine runs once when you press reset:
void setup()
{
  // Initialize all the digital pins as outputs
  for (int i = firstSegmentPin; i <= lastMuxPin; ++i)
  {
    pinMode(i, OUTPUT); // initialize the digital pins as outputs.
  }
  //turn off all pins in the multiplexer
  resetDisplay();
}



void loop()
{
  if (digitalRead(button) == HIGH) {
    delay(15);
    if (digitalRead(button) == HIGH) {
      countdown();
      delay(11000);
    }
  }
}



void countdown ()
{
  int values[4] = {0, 0, 1, 0};
  writeDisplay(values);
  delay(1000);

  values[3] = 9;
  writeDisplay(values);
  delay(1000);

  values[3] = 8;
  writeDisplay(values);
  delay(1000);

  values[3] = 7;
  writeDisplay(values);
  delay(1000);

  values[3] = 6;
  writeDisplay(values);
  delay(1000);

  values[3] = 5;
  writeDisplay(values);
  delay(1000);

  values[3] = 4;
  writeDisplay(values);
  delay(1000);

  values[3] = 3;
  writeDisplay(values);
  delay(1000);

  values[3] = 2;
  writeDisplay(values);
  delay(1000);

  values[3] = 1;
  writeDisplay(values);
  delay(1000);

  values[3] = 0;
  writeDisplay(values);
  delay(1000);
}
```
May 1st:

![](https://i.ibb.co/rFHKFGw/PXL-20230501-190616080.jpg)

```
///*
//  Showing number 0-9 on a Common Anode 7-segment LED display
//  Displays the numbers 0-9 on the display, with one second inbetween.
//    A
//   ---
//F |   | B
//  | G |
//   ---
//E |   | C
//  |   |
//   ---
//    D
//  */
//
//
const int zero[7] = {HIGH, HIGH, HIGH, HIGH, HIGH, HIGH, LOW};
const int one[7] = {LOW, HIGH, HIGH, LOW, LOW, LOW, LOW};
const int two[7] = {HIGH, HIGH, LOW, HIGH, HIGH, LOW, HIGH};
const int three[7] = {HIGH, HIGH, HIGH, HIGH, LOW, LOW, HIGH};
const int four[7] = {LOW, HIGH, HIGH, LOW, LOW, HIGH, HIGH};
const int five[7] = {HIGH, LOW, HIGH, HIGH, LOW, HIGH, HIGH};
const int six[7] = {HIGH, LOW, HIGH, HIGH, HIGH, HIGH, HIGH};
const int seven[7] = {HIGH, HIGH, HIGH, LOW, LOW, LOW, LOW};
const int eight[7] = {HIGH, HIGH, HIGH, HIGH, HIGH, HIGH, HIGH};
const int nine[7] = {HIGH, HIGH, HIGH, LOW, LOW, HIGH, HIGH};

// Set up an array of pointers to the digits, so that we can easily index them later
const int* digits[10] = {zero, one, two, three, four, five, six, seven, eight, nine};

// Set up the pin numbers for the first and last segment pins
const int firstSegmentPin = 2;
const int lastSegmentPin = 8;

// Set up the pin numbers for the first and last multiplexor pins
const int firstMuxPin = 9;
const int lastMuxPin = 12;

// Set the number of digits to display
const int displayDigitCount = 4;

// Set up the button pin number
int button = 13;



// Function to reset the display by turning off all the multiplexor pins
void resetDisplay()
{
  for (int i = firstMuxPin; i <= lastMuxPin; ++i)
  {
    digitalWrite(i, HIGH);
  }
}



// Function to light up the segments of a specific digit based on its value
void writeDisplayDigit(int value, int index)
{
  for (int i = 0; i < 7; ++i)
  {
    // Set the segment pin to the appropriate value (HIGH or LOW) based on the digit's array
    digitalWrite(i + firstSegmentPin, digits[value][i]);
  }
  // Turn on the specific multiplexor pin to display the digit
  digitalWrite(index + firstMuxPin, LOW);
}


// Function to display an array of values on the LED display, one digit at a time
void writeDisplay(int values[displayDigitCount])
{
  for (int i = 0; i < displayDigitCount; ++i)
  {
    // Reset the display by turning off all the multiplexor pins
    resetDisplay();
    // Light up the segments of the current digit
    writeDisplayDigit(values[i], i);
    // Delay for a short period to allow the segment to be displayed
    delay(1);
  }
}



// the setup routine runs once when you press reset:
void setup()
{
  // Initialize all the digital pins as outputs
  for (int i = firstSegmentPin; i <= lastMuxPin; ++i)
  {
    pinMode(i, OUTPUT); // initialize the digital pins as outputs.
  }
  //turn off all pins in the multiplexer
  resetDisplay();
}



void loop()
{
  if (digitalRead(button) == HIGH) {
    delay(15);
    if (digitalRead(button) == HIGH) {
      countdown();
      lights();
      delay(11000);
    }
  }
}



void countdown ()
{
  int values[4] = {0, 0, 1, 0};
  writeDisplay(values);
  delay(1000);

  values[3] = 9;
  writeDisplay(values);
  delay(1000);

  values[3] = 8;
  writeDisplay(values);
  delay(1000);

  values[3] = 7;
  writeDisplay(values);
  delay(1000);

  values[3] = 6;
  writeDisplay(values);
  delay(1000);

  values[3] = 5;
  writeDisplay(values);
  delay(1000);

  values[3] = 4;
  writeDisplay(values);
  delay(1000);

  values[3] = 3;
  writeDisplay(values);
  delay(1000);

  values[3] = 2;
  writeDisplay(values);
  delay(1000);

  values[3] = 1;
  writeDisplay(values);
  delay(1000);

  values[3] = 0;
  writeDisplay(values);
  delay(1000);
}


void lights()
{






  
}
```
![](https://camo.githubusercontent.com/ea3fc70fe0944c997a05b0f0da958e10821f09ff6757ddf225dd57d2df788ce0/68747470733a2f2f692e6962622e636f2f7246484b4647772f50584c2d32303233303530312d3139303631363038302e6a7067)

May 3rd

```
///*
//  Showing number 0-9 on a Common Anode 7-segment LED display
//  Displays the numbers 0-9 on the display, with one second inbetween.
//    A
//   ---
//F |   | B
//  | G |
//   ---
//E |   | C
//  |   |
//   ---
//    D
//  */
//
//
const int zero[7] = {HIGH, HIGH, HIGH, HIGH, HIGH, HIGH, LOW};
const int one[7] = {LOW, HIGH, HIGH, LOW, LOW, LOW, LOW};
const int two[7] = {HIGH, HIGH, LOW, HIGH, HIGH, LOW, HIGH};
const int three[7] = {HIGH, HIGH, HIGH, HIGH, LOW, LOW, HIGH};
const int four[7] = {LOW, HIGH, HIGH, LOW, LOW, HIGH, HIGH};
const int five[7] = {HIGH, LOW, HIGH, HIGH, LOW, HIGH, HIGH};
const int six[7] = {HIGH, LOW, HIGH, HIGH, HIGH, HIGH, HIGH};
const int seven[7] = {HIGH, HIGH, HIGH, LOW, LOW, LOW, LOW};
const int eight[7] = {HIGH, HIGH, HIGH, HIGH, HIGH, HIGH, HIGH};
const int nine[7] = {HIGH, HIGH, HIGH, LOW, LOW, HIGH, HIGH};

// Set up an array of pointers to the digits, so that we can easily index them later
const int* digits[10] = {zero, one, two, three, four, five, six, seven, eight, nine};

// Set up the pin numbers for the first and last segment pins
const int firstSegmentPin = 2;
const int lastSegmentPin = 8;

// Set up the pin numbers for the first and last multiplexor pins
const int firstMuxPin = 9;
const int lastMuxPin = 12;

// Set the number of digits to display
const int displayDigitCount = 4;

// Set up the button pin number
int button = 13;



// Function to reset the display by turning off all the multiplexor pins
void resetDisplay()
{
  for (int i = firstMuxPin; i <= lastMuxPin; ++i)
  {
    digitalWrite(i, HIGH);
  }
}



// Function to light up the segments of a specific digit based on its value
void writeDisplayDigit(int value, int index)
{
  for (int i = 0; i < 7; ++i)
  {
    // Set the segment pin to the appropriate value (HIGH or LOW) based on the digit's array
    digitalWrite(i + firstSegmentPin, digits[value][i]);
  }
  // Turn on the specific multiplexor pin to display the digit
  digitalWrite(index + firstMuxPin, LOW);
}


// Function to display an array of values on the LED display, one digit at a time
void writeDisplay(int values[displayDigitCount])
{
  for (int i = 0; i < displayDigitCount; ++i)
  {
    // Reset the display by turning off all the multiplexor pins
    resetDisplay();
    // Light up the segments of the current digit
    writeDisplayDigit(values[i], i);
    // Delay for a short period to allow the segment to be displayed
    delay(1);
  }
}



// the setup routine runs once when you press reset:
void setup()
{
  // Initialize all the digital pins as outputs
  for (int i = firstSegmentPin; i <= lastMuxPin; ++i)
  {
    pinMode(i, OUTPUT); // initialize the digital pins as outputs.
  }
  //turn off all pins in the multiplexer
  resetDisplay();
}



void loop()
{
  if (digitalRead(button) == HIGH) {
    delay(15);
    if (digitalRead(button) == HIGH) {
      countdown();
      lights();
      delay(11000);
    }
  }
}



void countdown ()
{
  int values[4] = {0, 0, 1, 0};
  writeDisplay(values);
  delay(1000);

  values[3] = 9;
  writeDisplay(values);
  delay(1000);

  values[3] = 8;
  writeDisplay(values);
  delay(1000);

  values[3] = 7;
  writeDisplay(values);
  delay(1000);

  values[3] = 6;
  writeDisplay(values);
  delay(1000);

  values[3] = 5;
  writeDisplay(values);
  delay(1000);

  values[3] = 4;
  writeDisplay(values);
  delay(1000);

  values[3] = 3;
  writeDisplay(values);
  delay(1000);

  values[3] = 2;
  writeDisplay(values);
  delay(1000);

  values[3] = 1;
  writeDisplay(values);
  delay(1000);

  values[3] = 0;
  writeDisplay(values);
  delay(1000);
}


void lights()
{






  
}
```
May 4th

![](https://i.ibb.co/TmKQDV1/unnamed-2.jpg)

```
///*
//  Showing number 0-9 on a Common Anode 7-segment LED display
//  Displays the numbers 0-9 on the display, with one second inbetween.
//    A
//   ---
//F |   | B
//  | G |
//   ---
//E |   | C
//  |   |
//   ---
//    D
//  */
//
//
const int zero[7] = {HIGH, HIGH, HIGH, HIGH, HIGH, HIGH, LOW};
const int one[7] = {LOW, HIGH, HIGH, LOW, LOW, LOW, LOW};
const int two[7] = {HIGH, HIGH, LOW, HIGH, HIGH, LOW, HIGH};
const int three[7] = {HIGH, HIGH, HIGH, HIGH, LOW, LOW, HIGH};
const int four[7] = {LOW, HIGH, HIGH, LOW, LOW, HIGH, HIGH};
const int five[7] = {HIGH, LOW, HIGH, HIGH, LOW, HIGH, HIGH};
const int six[7] = {HIGH, LOW, HIGH, HIGH, HIGH, HIGH, HIGH};
const int seven[7] = {HIGH, HIGH, HIGH, LOW, LOW, LOW, LOW};
const int eight[7] = {HIGH, HIGH, HIGH, HIGH, HIGH, HIGH, HIGH};
const int nine[7] = {HIGH, HIGH, HIGH, LOW, LOW, HIGH, HIGH};

// Set up an array of pointers to the digits, so that we can easily index them later
const int* digits[10] = {zero, one, two, three, four, five, six, seven, eight, nine};

// Set up the pin numbers for the first and last segment pins
const int firstSegmentPin = 2;
const int lastSegmentPin = 8;

// Set up the pin numbers for the first and last multiplexor pins
const int firstMuxPin = 15;
const int lastMuxPin = 18;

// Set the number of digits to display
const int displayDigitCount = 4;

// Set up the button pin number
int button = 13;

// lights
int red = 11;
int yellow = 10;
int green = 9;

// Function to reset the display by turning off all the multiplexor pins
void resetDisplay()
{
  for (int i = firstMuxPin; i <= lastMuxPin; ++i)
  {
    digitalWrite(i, HIGH);
  }
}



// Function to light up the segments of a specific digit based on its value
void writeDisplayDigit(int value, int index)
{
  for (int i = 0; i < 7; ++i)
  {
    // Set the segment pin to the appropriate value (HIGH or LOW) based on the digit's array
    digitalWrite(i + firstSegmentPin, digits[value][i]);
  }
  // Turn on the specific multiplexor pin to display the digit
  digitalWrite(index + firstMuxPin, LOW);
}


// Function to display an array of values on the LED display, one digit at a time
void writeDisplay(int values[displayDigitCount])
{
  for (int i = 0; i < displayDigitCount; ++i)
  {
    // Reset the display by turning off all the multiplexor pins
    resetDisplay();
    // Light up the segments of the current digit
    writeDisplayDigit(values[i], i);
    // Delay for a short period to allow the segment to be displayed
    delay(1);
  }
}



// the setup routine runs once when you press reset:
void setup()
{
  // Initialize all the digital pins as outputs
  for (int i = firstSegmentPin; i <= lastMuxPin; ++i)
  {
    pinMode(i, OUTPUT); // initialize the digital pins as outputs.
  }
  //turn off all pins in the multiplexer
  resetDisplay();
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);

  digitalWrite(green, HIGH);
  digitalWrite(yellow,HIGH);
  digitalWrite(red,LOW);
}



void loop()
{
  if (digitalRead(button) == HIGH) {
    delay(15);
    if (digitalRead(button) == HIGH) {
      countdown();
      lights();
    }
  }
}



void countdown ()
{
  int values[4] = {0, 0, 1, 0};
  writeDisplay(values);
  delay(1000);

  values[3] = 9;
  writeDisplay(values);
  delay(1000);

  values[3] = 8;
  writeDisplay(values);
  delay(1000);

  values[3] = 7;
  writeDisplay(values);
  delay(1000);

  values[3] = 6;
  writeDisplay(values);
  delay(1000);

  values[3] = 5;
  writeDisplay(values);
  delay(1000);

  values[3] = 4;
  writeDisplay(values);
  delay(1000);

  values[3] = 3;
  writeDisplay(values);
  delay(1000);

  values[3] = 2;
  writeDisplay(values);
  delay(1000);

  values[3] = 1;
  writeDisplay(values);
  delay(1000);

  values[3] = 0;
  writeDisplay(values);
  delay(1000);
}


void lights()
{
  digitalWrite(red, HIGH); 
  digitalWrite(yellow, LOW); 
  digitalWrite(green, HIGH); 
  delay(3000);
  
  digitalWrite(red, HIGH); 
  digitalWrite(yellow, HIGH); 
  digitalWrite(green, LOW); 
  delay(10000); 
  
  digitalWrite(red, LOW); 
  digitalWrite(yellow, HIGH); 
  digitalWrite(green, HIGH); 
  delay(3000); 
  
  digitalWrite(red, LOW); 
  digitalWrite(yellow, HIGH); 
  digitalWrite(green, HIGH);
  delay(3000);
}
```
![](https://i.ibb.co/Msf49rT/unnamed-3.jpg)

```
///*
//  Showing number 0-9 on a Common Anode 7-segment LED display
//  Displays the numbers 0-9 on the display, with one second inbetween.
//    A
//   ---
//F |   | B
//  | G |
//   ---
//E |   | C
//  |   |
//   ---
//    D
//  */
//
//

//every high and low represent the pins A,B,C,D,E,F,G)
const int zero[7] = {HIGH, HIGH, HIGH, HIGH, HIGH, HIGH, LOW};
const int one[7] = {LOW, HIGH, HIGH, LOW, LOW, LOW, LOW};
const int two[7] = {HIGH, HIGH, LOW, HIGH, HIGH, LOW, HIGH};
const int three[7] = {HIGH, HIGH, HIGH, HIGH, LOW, LOW, HIGH};
const int four[7] = {LOW, HIGH, HIGH, LOW, LOW, HIGH, HIGH};
const int five[7] = {HIGH, LOW, HIGH, HIGH, LOW, HIGH, HIGH};
const int six[7] = {HIGH, LOW, HIGH, HIGH, HIGH, HIGH, HIGH};
const int seven[7] = {HIGH, HIGH, HIGH, LOW, LOW, LOW, LOW};
const int eight[7] = {HIGH, HIGH, HIGH, HIGH, HIGH, HIGH, HIGH};
const int nine[7] = {HIGH, HIGH, HIGH, LOW, LOW, HIGH, HIGH};

// Set up an array of pointers to the digits, so that we can easily index them later
const int* digits[10] = {zero, one, two, three, four, five, six, seven, eight, nine};

// Set up the pin numbers for the first and last segment pins
const int firstSegmentPin = 2;
const int lastSegmentPin = 8;

// Set up the pin numbers for the first and last multiplexor pins
const int firstMuxPin = 15;
const int lastMuxPin = 18;

// Set the number of digits to display
const int displayDigitCount = 4;

// Set up the button pin number
int button = 13;

// lights
int red = 11;
int yellow = 10;
int green = 9;

// Function to reset the display by turning off all the multiplexor pins
void resetDisplay()
{
  for (int i = firstMuxPin; i <= lastMuxPin; ++i)
  {
    digitalWrite(i, HIGH);
  }
}



// Function to light up the segments of a specific digit based on its value
void writeDisplayDigit(int value, int index)
{
  for (int i = 0; i < 7; ++i)
  {
    // Set the segment pin to the appropriate value (HIGH or LOW) based on the digit's array
    digitalWrite(i + firstSegmentPin, digits[value][i]);
  }
  // Turn on the specific multiplexor pin to display the digit
  digitalWrite(index + firstMuxPin, LOW);
}


// Function to display an array of values on the LED display, one digit at a time
void writeDisplay(int values[displayDigitCount])
{
  for (int i = 0; i < displayDigitCount; ++i)
  {
    // Reset the display by turning off all the multiplexor pins
    resetDisplay();
    // Light up the segments of the current digit
    writeDisplayDigit(values[i], i);
    // Delay for a short period to allow the segment to be displayed
    delay(1);
  }
}



// the setup routine runs once when you press reset:
void setup()
{
  // Initialize all the digital pins as outputs
  for (int i = firstSegmentPin; i <= lastMuxPin; ++i)
  {
    pinMode(i, OUTPUT); // initialize the digital pins as outputs.
  }
  //turn off all pins in the multiplexer
  resetDisplay();
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);

  digitalWrite(green, HIGH);
  digitalWrite(yellow,HIGH);
  digitalWrite(red,LOW);
}



void loop()
{
  if (digitalRead(button) == HIGH) {
    delay(15);
    if (digitalRead(button) == HIGH) {
      countdown();
      lights();
      countdown();
      lights_2();
    }
  }
}



void countdown ()
{
  int values[4] = {0, 0, 0, 0};
  writeDisplay(values);
  delay(1000);

  values[3] = 9;
  writeDisplay(values);
  delay(1000);

  values[3] = 8;
  writeDisplay(values);
  delay(1000);

  values[3] = 7;
  writeDisplay(values);
  delay(1000);

  values[3] = 6;
  writeDisplay(values);
  delay(1000);

  values[3] = 5;
  writeDisplay(values);
  delay(1000);

  values[3] = 4;
  writeDisplay(values);
  delay(1000);

  values[3] = 3;
  writeDisplay(values);
  delay(1000);

  values[3] = 2;
  writeDisplay(values);
  delay(1000);

  values[3] = 1;
  writeDisplay(values);
  delay(1000);

  values[3] = 0;
  writeDisplay(values);
  delay(1000);
}


void lights()
{
  digitalWrite(red, HIGH); 
  digitalWrite(yellow, LOW); 
  digitalWrite(green, HIGH); 
  delay(3000);
  
  digitalWrite(red, HIGH); 
  digitalWrite(yellow, HIGH); 
  digitalWrite(green, LOW); 
  delay(15000); 
}

void lights_2()
{
  digitalWrite(red, HIGH); 
  digitalWrite(yellow, LOW); 
  digitalWrite(green, HIGH); 
  delay(3000);
  digitalWrite(red, LOW); 
  digitalWrite(yellow, HIGH); 
  digitalWrite(green, HIGH); 
  delay(3000); 
}






// how it works:

// This code displays numbers 0-9 on a Common Anode 7-segment LED display.

// The LED display is made of segments A through G, which are arranged in the shape of a digit. The pin numbers for the first and last segment are defined as firstSegmentPin and lastSegmentPin respectively. The pin numbers for the first and last multiplexor pins are defined as firstMuxPin and lastMuxPin respectively. The number of digits to be displayed is defined as displayDigitCount.

// Each digit (0-9) is defined as an array of 7 integers. The integers represent the status of each segment (HIGH or LOW) for that digit. For example, the array for digit zero would be {HIGH, HIGH, HIGH, HIGH, HIGH, HIGH, LOW}, as all segments except G are turned on for the digit zero.

// An array of pointers to the digits is set up for easy indexing later on.

// The resetDisplay() function is used to turn off all the multiplexor pins, resetting the display.

// The writeDisplayDigit() function takes in two arguments: a value and an index. It lights up the segments of a specific digit based on its value (i.e. which digit it is) and turns on the specific multiplexor pin to display the digit.

// The writeDisplay() function takes in an array of values and displays each digit of the array on the LED display one at a time. It does this by resetting the display, lighting up the segments of the current digit, and then delaying for a short period to allow the segment to be displayed.

// In the setup() function, all the digital pins are initialized as outputs, the multiplexor pins are turned off, and the pins for the red, yellow, and green lights are set up.

// The loop() function listens for a button press. If the button is pressed, the countdown() and lights() functions are called.

// The countdown() function displays a countdown from 10 to 0 on the LED display by calling the writeDisplay() function with the appropriate values for each digit.

// The lights() function turns on the red light and turns off the green light.
```
