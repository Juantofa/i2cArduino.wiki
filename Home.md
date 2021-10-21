# Diagrama de Actividades

![Conexión](https://i.ibb.co/W6ghZ9s/imagen-2021-10-20-204220.png)

# Conexión

![Conexión](https://i.ibb.co/W6ghZ9s/imagen-2021-10-20-204220.png)

El Arduino de la izquierda es el Master y se encarga de recibir la señal sobre si la temperatura es mayor o menor a 30°C, que la envía el Arduino de la derecha que es el Slave. Los pines GND, A4 y A5 se conectan entre sí respectivamente en ambos Arduino. El LED va conectado al pin 13 del Master y el sensor de temperatura TMP36 va conectado a A0 del Slave. Finalmente, la protoboard se alimenta del Arduino Slave.

* La conexión i2c se realizó en base al siguiente código: https://www.tinkercad.com/things/cQb2Xox0qC9-comunicacion-12c

## Master
Este Arduino se encarga de recibir los datos del Slave y, en este caso, si recibe 1 enciende el LED y si recibe 0 apaga el LED. 1 significa que la temperatura es mayor a 30°C y 0 significa que esta es menor a 30°C. Esta lógica se hace desde el Slave. Se conecta al canal 4 (mismo canal que comienza la transmisión el otro Arduino).

### **Código del Master**
```C++
#include <Wire.h>

int led=13;
  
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
## Slave
Este Arduino se encarga de enviar los datos al Master. Mediante analogRead analiza la temperatura que devuelve el sensor y luego la convierte a °C. Si la variable que almacena este dato es menor a 30 inicia una transmisión mediante el canal 4 y escribe o envía 0 para luego finalizar la transmisión. Si la variable celsius es mayor a 30 inicia una transmisión mediante este mismo canal y escribe o envía 1 para que Master encienda el LED todo esto cada segundo.

## **Código del Slave**

```C++
#include <Wire.h>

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
```