Para integrar el sistema con ThingSpeak y habilitar el monitoreo remoto de la temperatura, es necesario realizar algunos ajustes en el código y la conexión de hardware, ya que ThingSpeak requiere de una conexión a internet para enviar los datos. Dado que el Arduino Uno no tiene conectividad WiFi nativa, utilizaremos el ESP32 como intermediario para comunicar los datos de temperatura al servicio en la nube.

## Adaptación del código

El Arduino Uno mantendrá su función de lectura de temperatura y envío de datos al ESP32 a través del protocolo I2C.

Por otro lado, En el ESP32, se implementan dos funciones principales recibir la temperatura enviada por el Arduino y luego enviar estos datos a ThingSpeak. Para esto, se utilizó la biblioteca WiFi.h para la conexión WiFi y la biblioteca HTTPClient.h para realizar solicitudes HTTP a la API de ThingSpeak.
El ESP32 se configura para recibir el valor de temperatura a través de I2C y, luego, enviar estos datos a ThingSpeak mediante una solicitud HTTP en intervalos regulares.

Además, se le asigna la llave de escritura de ThingSpeak junto con el usuario y contraseña de la conexión a Internet. De este modo, se conecta WiFi y se envian los datos de la siguiente manera.

´´´
void enviarThingSpeak(int temperatura) {
  if (WiFi.status() == WL_CONNECTED) {  // Asegurarse de que está conectado a WiFi
    HTTPClient http;

    // Crear la URL de la solicitud HTTP
    String url = String(server) + "?api_key=" + apiKey + "&field1=" + String(temperatura);
    http.begin(url);

    // Enviar solicitud y verificar el código de respuesta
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