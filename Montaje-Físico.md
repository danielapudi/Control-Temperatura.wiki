### Materiales usados
* Arduino UNO
* Sensor de temperatura LM35
* ESP32
* LED rojo

## Montaje

La conexión se realizó de la siguiente fora, en el Arduino, el pin SCL corresponde al pin A5 y el pin SDA al A4, que se conectan respectivamente a los pines SCL (pin 22) y SDA (pin 21) del ESP32 para la comunicación I2C entre ambos dispositivos. Además, el LED se conecta al pin digital 2 del ESP32, mientras que el sensor de temperatura se conecta al pin analógico A0 del Arduino.

De este modo, el Arduino maestro lee continuamente los datos del sensor de temperatura y, cuando detecta que la temperatura supera los 21°C, envía un comando a través del bus I2C para activar el LED conectado al ESP32 esclavo.

![image](https://github.com/user-attachments/assets/6c2c963a-3651-48b0-b4ba-6a1521d15c05)
