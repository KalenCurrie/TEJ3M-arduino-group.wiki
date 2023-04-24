Welcome to the TEJ3M-arduino-group wiki!
https://mail.google.com/mail/u/0?ui=2&ik=773d13d59a&attid=0.1&permmsgid=msg-f:1764078305271410834&th=187b43df45acf092&view=fimg&fur=ip&sz=s0-l75-ft&attbid=ANGjdJ8XcArWO1pjmsU9qVs3ZfiBUpPnUvQo-i376SjXSE_P2JDhWMyaBSopBoQkO8eC88NSbr1rzmLXGFw_LWjiHPZOwZA59BmJg_4WVYIsTDCSjLgsN82ND2u2SXg&disp=emb&realattid=187b43d9cacae602f601

.....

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