## Two levels controller - IoT Ecosystem

En este workshop, se desarrolló un sistema de monitoreo y alerta de temperatura como un prototipo para aplicaciones de hogares inteligentes, con un enfoque en el Internet de las Cosas (IoT) para una supervisión remota efectiva. El objetivo fue diseñar un controlador de dos capas que monitorea continuamente los niveles de temperatura y activa alertas cuando se exceden umbrales críticos.

El proyecto consistió en crear una configuración de controlador de dos capas, en la que un dispositivo captura datos de temperatura y los envía a un controlador principal. Este sistema se desarrolló usando comunicación I2C entre dos microcontroladores, donde el dispositivo registra valores de temperatura cada segundo utilizando un sensor LM35. Cuando la temperatura supera los 21°C (este valor se define para fines de simulación), el controlador responde activando un LED, proporcionando así una alerta visual inmediata.

Además, se integró el sistema en un ecosistema IoT mediante ThingSpeak para visualizar datos en tiempo real y tendencias de temperatura. Se desarrolló un tablero personalizado en ThingSpeak para permitir el acceso remoto, mostrando las lecturas de temperatura actuales, gráfico y notificaciones de alerta. 

### Daniela Puerto Diaz