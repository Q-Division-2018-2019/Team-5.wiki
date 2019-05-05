# Subsystem 
## storing 
# Fabrication plan
# Interaction aspect details
# program
void setup() {

  Serial.begin(9600);

  pinMode(2,OUTPUT);

  pinMode(3,OUTPUT);

  pinMode(4,OUTPUT);

  pinMode(5,OUTPUT);

  pinMode(6,OUTPUT);

  pinMode(7,OUTPUT);

  pinMode(8,OUTPUT);

  pinMode(9,OUTPUT);

  pinMode(10,OUTPUT);

  pinMode(11,OUTPUT);


}

void loop() {


  char data;


  data=Serial.read();


  if(data=='1')          //forward//

    {

    digitalWrite(2,LOW);

    digitalWrite(3,HIGH);

    digitalWrite(4,LOW);

    digitalWrite(5,HIGH);

    digitalWrite(6,HIGH);

    digitalWrite(7,HIGH);

    digitalWrite(8,HIGH);

    digitalWrite(9,HIGH);

    digitalWrite(10,HIGH);

    digitalWrite(11,HIGH);

    delay(500);

    }

    else if(data=='2') //Backward//


    {

       digitalWrite(2,HIGH);

    digitalWrite(3,LOW);

    digitalWrite(4,HIGH);

    digitalWrite(5,LOW);

    digitalWrite(6,HIGH);

    digitalWrite(7,HIGH);

    digitalWrite(8,HIGH);

    digitalWrite(9,HIGH);

    digitalWrite(10,HIGH);

    digitalWrite(11,HIGH);

    delay(500);

    }

  else if(data=='3')   //DIG//

    {

    digitalWrite(2,HIGH);

    digitalWrite(3,HIGH);

    digitalWrite(4,HIGH);

    digitalWrite(5,HIGH);

    digitalWrite(6,HIGH);

    digitalWrite(7,LOW);

    digitalWrite(8,HIGH);

    digitalWrite(9,HIGH);

     digitalWrite(10,HIGH);

    digitalWrite(11,HIGH);

    delay(1000);

    digitalWrite(6,LOW);

    digitalWrite(7,HIGH);

    delay(1000);

     digitalWrite(6,HIGH);

    digitalWrite(7,HIGH);

    }

     else if(data=='4')  //SEEDS RIGHT//

    {

    digitalWrite(2,HIGH);

    digitalWrite(3,HIGH);

    digitalWrite(4,HIGH);

    digitalWrite(5,HIGH);

    digitalWrite(6,HIGH);

    digitalWrite(7,HIGH);

    digitalWrite(8,HIGH);

    digitalWrite(9,LOW);

     digitalWrite(10,HIGH);

    digitalWrite(11,HIGH);

    delay(4000);

     digitalWrite(8,HIGH);

    digitalWrite(9,HIGH);

    } 

    else if(data=='5')//SEED LEFT//

    {

      digitalWrite(2,HIGH);

    digitalWrite(3,HIGH);

    digitalWrite(4,HIGH);

    digitalWrite(5,HIGH);

    digitalWrite(6,HIGH);

    digitalWrite(7,HIGH);

    digitalWrite(8,HIGH);

    digitalWrite(9,HIGH);

    digitalWrite(10,LOW);

    digitalWrite(11,HIGH);

    delay(4000);

        digitalWrite(10,HIGH);

    digitalWrite(11,HIGH);

    }

     else if(data=='6')//STOP//

    {

      digitalWrite(2,HIGH);

    digitalWrite(3,HIGH);

    digitalWrite(4,HIGH);

    digitalWrite(5,HIGH);

    digitalWrite(6,HIGH);

    digitalWrite(7,HIGH);

    digitalWrite(8,HIGH);

    digitalWrite(9,HIGH);

    digitalWrite(10,HIGH);

    digitalWrite(11,HIGH);

    delay(500);

    }



 
}
# built sub system photo
![IMG_20190505_154745](https://user-images.githubusercontent.com/46931837/57197037-06acdd80-6f80-11e9-9820-d03eada801c5.jpg)
 