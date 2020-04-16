#include<Servo.h>

Servo myservo;

int pos=0;

void setup() {

  // put your setup code here, to run once:

    Serial.begin(9600);
    pinMode(1,OUTPUT);
    pinMode(2,OUTPUT);
    pinMode(3,OUTPUT);
    pinMode(4,OUTPUT);
    myservo.attach(5);
  
    pinMode(8,INPUT);//sensor inside the container
    pinMode(9,INPUT);
}

void loop()
 
{

   int c=digitalRead(8);

   int x=digitalRead(9);

   if(c==1)

   {

      digitalWrite(1,1);
     
      digitalWrite(2,0);

      digitalWrite(3,0);

      digitalWrite(4,1);

      for(pos=0;pos<=360;pos+=1)
      {
         myservo.write(pos);
         delay(15);
      }
      for(pos=360;pos>=0;pos-=1)
      {
         myservo.write(pos);
         delay(15);
      }
   }

   else

   if(c==0 || x==1)

   {

      digitalWrite(1,0);

      digitalWrite(2,0);

      digitalWrite(3,0);

      digitalWrite(4,0);

   }

}