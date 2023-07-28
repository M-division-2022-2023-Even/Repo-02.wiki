#include <Adafruit_Fingerprint.h>

#include <LiquidCrystal_I2C.h>

#include<Servo.h>

#if (defined(__AVR__) || defined(ESP8266)) && !defined(__AVR_ATmega2560__)

SoftwareSerial mySerial(2, 3);

#else
#define mySerial Serial1

#endif

LiquidCrystal_I2C lcd(0x27, 20,4);

Adafruit_Fingerprint finger = Adafruit_Fingerprint(&mySerial);

int buzzer = 11;

Servo S1;

void setup()

{

lcd.init();                      // initialize the lcd 
 
   lcd.init();
 
   // Print a message to the LCD.
  

  lcd.backlight();
  
   lcd.setCursor(3,0);
 
   lcd.print("Scan finger");

   Serial.begin(9600);
 
   pinMode(4,OUTPUT);
 
   pinMode(5,OUTPUT);

   pinMode(6,OUTPUT);
 
   pinMode(7,OUTPUT);
 
   S1.attach(8);

   
  while (!Serial);  // For Yun/Leo/Micro/Zero/...
  
  delay(100);
  
  Serial.println("\n\nAdafruit finger detect test");

   
 // set the data rate for the sensor serial port

   finger.begin(57600);
  
  delay(5);
 
   if (finger.verifyPassword())
  
  {
      Serial.println("Found fingerprint sensor!");
  } 

 else

 {
    Serial.println("Did not find fingerprint sensor :(");
  
   while (1)

 {

 delay(1); 

  }
  
  }

 
 Serial.println(F("Reading sensor parameters"));

  finger.getParameters();
 
 Serial.print(F("Status: 0x"));

 Serial.println(finger.status_reg, HEX);

  Serial.print(F("Sys ID: 0x"));

 Serial.println(finger.system_id, HEX);

  Serial.print(F("Capacity: ")); 

Serial.println(finger.capacity);

  Serial.print(F("Security level: "));
 
Serial.println(finger.security_level);

  Serial.print(F("Device address: "));

 Serial.println(finger.device_addr, HEX);

  Serial.print(F("Packet len: "));

 Serial.println(finger.packet_len);

  Serial.print(F("Baud rate: "));

 Serial.println(finger.baud_rate);

  finger.getTemplateCount();

  if (finger.templateCount == 0)
 {
   
 Serial.print("Sensor doesn't contain any fingerprint data. Please run the 'enroll' example.");
 
 }
 
 else

  {
    Serial.println("Waiting for valid finger...");
  
   Serial.print("Sensor contains "); 
 
   Serial.print(finger.templateCount);

   Serial.println(" templates");

  }

  }

void loop()                     // run over and over again

 {
  getFingerprintID();
 
  delay(50);            //don't ned to run this at full speed.

  }


  uint8_t getFingerprintID()

 {

  uint8_t p = finger.getImage();
  
  switch (p) 

  {
  case FINGERPRINT_OK:
    
  Serial.println("Image taken");
  
   break;
  
   case FINGERPRINT_NOFINGER:

   Serial.println("No finger detected");

   return p;

   case FINGERPRINT_PACKETRECIEVEERR:

   Serial.println("Communication error");

   return p;

   case FINGERPRINT_IMAGEFAIL:

   Serial.println("Imaging error");

   return p;

   default:

   Serial.println("Unknown error");

   return p;

  }

  // OK success!

  p = finger.image2Tz();

  switch (p)

 {

   case FINGERPRINT_OK:

   Serial.println("Image converted");

   break;

   case FINGERPRINT_IMAGEMESS:

   Serial.println("Image too messy");

   return p;

   case FINGERPRINT_PACKETRECIEVEERR:

   Serial.println("Communication error");

   return p;

   case FINGERPRINT_FEATUREFAIL:

   Serial.println("Could not find fingerprint features");

   return p;

   case FINGERPRINT_INVALIDIMAGE:

   Serial.println("Could not find fingerprint features");

   return p;

   default:

   Serial.println("Unknown error");

   return p;
  
  }

  // OK converted!

  p = finger.fingerSearch();
  
  if (p == FINGERPRINT_OK)

 {
  
  Serial.println("Found a print match!");
  
  lcd.clear();
  
  lcd.print("WELCOME");

  for(int i=0;i<270;i++)

  {
   
  digitalWrite(4,LOW);

  digitalWrite(5,LOW);

  digitalWrite(6,LOW);

  digitalWrite(7,HIGH);
   
  delay(2);
    
  digitalWrite(4,LOW);

  digitalWrite(5,LOW);

  digitalWrite(6,HIGH);

  digitalWrite(7,LOW);

  delay(2);

  digitalWrite(4,LOW);

  digitalWrite(5,HIGH);

  digitalWrite(6,LOW);

  digitalWrite(7,LOW);
   
  delay(2);   

  digitalWrite(4,HIGH);

  digitalWrite(5,LOW);

  digitalWrite(6,LOW);

  digitalWrite(7,LOW);    

  delay(2);
    
  }

  for(int i=0;i<=105;i++)
  
  {

  S1.write(i);

  delay(20);}

  delay(5000);

  for(int i=105;i>=0;i--)

  {

  S1.write(i);

  delay(20);}

  for(int i=0;i<270;i++)

  {
 
  digitalWrite(4,HIGH);
 
  digitalWrite(5,LOW);

  digitalWrite(6,LOW);

  digitalWrite(7,LOW);
   
  delay(2);
    
  digitalWrite(4,LOW);
 
  digitalWrite(5,HIGH);
 
  digitalWrite(6,LOW);
 
  digitalWrite(7,LOW);
 
  delay(2);

  digitalWrite(4,LOW);
 
  digitalWrite(5,LOW);
 
  digitalWrite(6,HIGH);
 
  digitalWrite(7,LOW);
   
  delay(2);   

  digitalWrite(4,LOW);
 
  digitalWrite(5,LOW);
 
  digitalWrite(6,LOW);
 
  digitalWrite(7,HIGH);    
 
  delay(2);   
    
  }
 
  lcd.clear();
 
  lcd.print("Scan Finger");
       
  }

  else if (p == FINGERPRINT_PACKETRECIEVEERR)
 
  {
  
  Serial.println("Communication error");
 
  return p;
 
  }
 
  else if (p == FINGERPRINT_NOTFOUND)
  
  {

  Serial.println("Did not find a match");
  
  lcd.clear();

  lcd.print("NOT RECOGNISED");

  tone(buzzer,450);

  delay(1000);

  noTone(buzzer);
 
  delay(1000);
 
  lcd.clear();
 
  lcd.print("Scan Finger");

  return p;

  }

  else
 
  {

  Serial.println("Unknown error");
  
  return p;
 
  }

  // found a match!
 
  Serial.print("Found ID #");
 
  Serial.print(finger.fingerID);

  Serial.print(" with confidence of ");

  Serial.println(finger.confidence);

  return finger.fingerID;

  }

 // returns -1 if failed, otherwise returns ID #

 int getFingerprintIDez()

 {
 
 uint8_t p = finger.getImage();
 
 if (p != FINGERPRINT_OK)  return -1;

 
 p = finger.image2Tz();

 if (p != FINGERPRINT_OK)  return -1;

 p = finger.fingerFastSearch();
 
 if (p != FINGERPRINT_OK)  return -1;

 // found a match!

 Serial.print("Found ID #");

 Serial.print(finger.fingerID);

 Serial.print(" with confidence of "); 

 Serial.println(finger.confidence);
 
 return finger.fingerID;

 }

