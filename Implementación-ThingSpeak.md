Para integrar el sistema con ThingSpeak y habilitar el monitoreo remoto de la temperatura, es necesario realizar algunos ajustes en el código y la conexión de hardware, ya que ThingSpeak requiere de una conexión a internet para enviar los datos. Dado que el Arduino Uno no tiene conectividad WiFi nativa, utilizaremos el ESP32 como intermediario para comunicar los datos de temperatura al servicio en la nube.

## Adaptación del código

El Arduino Uno mantendrá su función de lectura de temperatura y envío de datos al ESP32 a través del protocolo I2C.

Por otro lado, En el ESP32, se implementan dos funciones principales recibir la temperatura enviada por el Arduino y luego enviar estos datos a ThingSpeak. Para esto, se utilizó la biblioteca WiFi.h para la conexión WiFi y la biblioteca HTTPClient.h para realizar solicitudes HTTP a la API de ThingSpeak.
El ESP32 se configura para recibir el valor de temperatura a través de I2C y, luego, enviar estos datos a ThingSpeak mediante una solicitud HTTP en intervalos regulares.

Además, se le asigna la llave de escritura de ThingSpeak junto con el usuario y contraseña de la conexión a Internet. De este modo, se conecta WiFi y se envian los datos de la siguiente manera.

´´´
void enviarThingSpeak(int temperatura) {
  if (WiFi.status() == WL_CONNECTED) {  // Comprobar si esta conectado a WiFi
    HTTPClient http;

    String url = String(server) + "?api_key=" + apiKey + "&field1=" + String(temperatura);
    http.begin(url);

    // Enviar solicitud
    int httpResponseCode = http.GET();
    if (httpResponseCode > 0) {
      Serial.print("Datos enviados a ThingSpeak: ");
      Serial.println(temperatura);
    } else {
      Serial.print("Error al enviar datos: ");
      Serial.println(httpResponseCode);
    }

    http.end();  // Terminar la conexión HTTP
  } else {
    Serial.println("Error: No conectado a WiFi");
  }

´´´

# Visualización ThingSpeak

Se agregan los Widgets para observar la temperatura actual, una luz verde en caso que la temperatura este dentro del rango correcto y una luz naranja en casi de que aumente a mayor de 21 grados Celcius

![image](https://github.com/user-attachments/assets/1bd8188b-e3c8-4d2a-b96f-fdd691b0bba4)
![image](https://github.com/user-attachments/assets/14bc6d81-439a-4348-a3c0-556940accdf4)

[Link a ThingSpeak](https://thingspeak.mathworks.com/channels/2735915)