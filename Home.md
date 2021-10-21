**Código del Master** 1234
```C++
#include <Wire.h>

int led=13;
int temperature = 0;
  
void setup()
{
  Wire.begin(4);                
  Wire.onReceive(receiveEvent); 
  Serial.begin(9600);
  pinMode(led,OUTPUT);
}

void loop()
{
  delay(100);
}


void receiveEvent(int howMany)
{
  int x = Wire.read();    
  Serial.println(x); 
 
  digitalWrite(led,x);
  
}

```


## **Código del Slave**
`#include <Wire.h>

int baselineTemp = 0;
int celsius = 0;
int temperature=A0;

void setup()
{
  Wire.begin();
  Serial.begin(9600);
  pinMode(temperature,INPUT);
}

int x = 0;

void loop()
{
  
  baselineTemp = 30;
  
  celsius = map(((analogRead(temperature) - 20) * 3.04), 0, 1023, -40, 125);
 
  Serial.print(celsius);
  Serial.println(" C, ");
  
    
  
  if(celsius < 30){
    Wire.beginTransmission(4); 
    Wire.write(0);                
    Wire.endTransmission(); 
  }
  else{
    Wire.beginTransmission(4); 
    Wire.write(1);                
    Wire.endTransmission(); 
  }
  
  delay(1000); 
  
}

`