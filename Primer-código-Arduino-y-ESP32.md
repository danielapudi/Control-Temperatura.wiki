# Código Arduino

En primer lugar, se desarrolló el código para el dispositivo maestro, en este caso un Arduino, de manera que pudiera enviar mensajes a los demás dispositivos conectados en la configuración. Para la comunicación con los dispositivos esclavos, se utilizó la biblioteca Wire.h, requerida para la implementación del protocolo I2C, permitiendo la comunicación entre el Arduino maestro y un ESP32 configurado como esclavo.
`#include <Wire.h>`

El Arduino tiene conectado un sensor de temperatura en el pin analógico A0. El proceso comienza con la lectura del valor analógico del sensor, el cual luego se convierte a voltaje y, finalmente, a grados Celsius. Este valor de temperatura se imprime en el monitor serial.
`int sensorValue = analogRead(sensorPin);  // Leer valor del sensor`
`float voltage = sensorValue * (5.0 / 1023.0);  // Convertir a voltaje`
`float temperature = voltage * 100;  // Calcular la temperatura en grados Celsius`
  
`Serial.print("Temperatura: ");`
`Serial.println(temperature);`

Después de calcular la temperatura, el código verifica si esta supera los 21°C. Si es así, el Arduino envía un valor de 1 al dispositivo esclavo (en este caso, el ESP32) a través de la comunicación I2C, activando un LED en el dispositivo esclavo como señal de alerta. Si la temperatura está por debajo de los 21°C, el Arduino envía un valor de 0 al ESP32, indicando que el LED debe permanecer apagado.

`if (temperature > 30) {`
   ` Wire.beginTransmission(slaveAddress);`
    `Wire.write(1);  // Enviar 1 para encender LED`
    `Wire.endTransmission();`
  `} else {`
    `Wire.beginTransmission(slaveAddress);`
    `Wire.write(0);  // Enviar 0 para apagar LED`
    `Wire.endTransmission();`
`  }`


Para asegurar que el sistema actualice constantemente la lectura de temperatura y la señal de alerta, el ciclo loop incluye una pausa de un segundo entre cada lectura. Con esta configuración, el Arduino maestro realiza el monitoreo de temperatura y la activación del LED en tiempo real, alertando en caso de temperaturas elevadas.


 
