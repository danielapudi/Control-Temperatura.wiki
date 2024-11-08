# Introducción

## Introducción

En este workshop, se desarrolla un sistema de monitoreo y alerta de temperatura como un prototipo para aplicaciones de hogares inteligentes, con un enfoque en la integración de control con el uso de Internet de las Cosas (IoT) para una supervisión remota efectiva. Como objetivo se busca diseñar un controlador de dos capas que monitorea continuamente los niveles de temperatura y activa alertas cuando se exceden umbrales críticos.

Este sistema se desarrolló usando comunicación I2C, donde un dispositivo registra valores de temperatura cada segundo utilizando un sensor LM35. Cuando la temperatura supera los 21°C para fines de simulación, el controlador responde activando un LED, proporcionando así una alerta visual inmediata.

Además, se integró el sistema en un ecosistema IoT mediante ThingSpeak para visualizar datos en tiempo real y tendencias de temperatura. Se desarrolló un tablero en ThingSpeak para permitir el acceso remoto, mostrando las lecturas de temperatura actuales, gráfico y notificaciones de alerta. 

Autora:
### Daniela Puerto Diaz
