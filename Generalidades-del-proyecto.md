# IOT Proyecto 
## Miembros del Equipo #9
* Santiago Navarro Cuy
* Andrey Esteban Conejo Gómez

## Caso de uso 
Colombia enfrenta crecidas de ríos debido a lluvias intensas, lo que puede causar inundaciones y afectar a comunidades enteras. Este proyecto propone un sistema de detección temprana de crecidas utilizando un microcontrolador ESP32, sensor de ultrasonido, sensor de lluvia, pantalla LCD y un buzzer.

El sistema monitorea en tiempo real el nivel del agua y la presencia de lluvia. Cuando se detectan niveles críticos, se generan alertas visuales en la pantalla y sonoras a través del buzzer, permitiendo una respuesta rápida e inmediata de alerta para poder mitigar riesgos.

## Componentes Requeridos
### Hardware
* ESP32 – Microcontrolador principal.
* Sensor de ultrasonido (HC-SR04) – Mide la distancia del agua.
* Sensor de lluvia – Detecta la presencia de precipitación.
* Pantalla LCD 16x2 – Muestra información en tiempo real.
* Buzzer – Alarma sonora en caso de alerta alta.
* Cables y protoboard – Para las conexiones.
* Fuente de alimentación (5V o batería externa) – Para energizar el sistema.

### Software
* Arduino IDE – Programación del microcontrolador.
* Librerías para la pantalla LCD y sensores (LiquidCrystal, NewPing, Wifi.h etc.).

## Implementación
1. Conexión de sensores y actuadores:
* El sensor de ultrasonido se instala sobre el agua para medir su nivel.
* El sensor de lluvia se coloca en un área expuesta para detectar precipitaciones.
* La pantalla LCD se conecta a Arduino para mostrar los niveles en tiempo real.
* El buzzer se activa si la alerta es alta.
* Permanece activo un panel de control en citio para la administración de todas sensores del prototipo.

2. Configuración de Umbrales:
* Alerta baja: Más de 10 cm de distancia.
* Alerta media: Entre 6 y 10 cm.
* Alerta alta: Menos de 6 cm → Se activa el buzzer.
* Nivel crítico (2 cm o menos): Equivalente a 1 metro en escala real, indicando posible desbordamiento.

1. Lógica de programación en Arduino:
* Lectura continua de sensores.
* Procesamiento de datos y comparación con umbrales.
* Activación del buzzer en caso de alerta. 
* Actualización de data en la pantalla LCD.
* Actualización de data en servidor web.
* Activación del buzzer en caso de alerta.

## Salidas del sistema
### Pantalla LCD y Servidor Web:
* Muestra el nivel del agua en centímetros.
* Indica el estado de alerta: Baja, Media o Alta.
* Si hay lluvia, se muestra en pantalla.
### Buzzer:
* Se activa en alerta alta, advirtiendo sobre posible desbordamiento.
### Datos Procesados:
* Se puede registrar la evolución del nivel del agua en intervalos de tiempo.
* El sistema reacciona dinámicamente ante cambios en el nivel del agua
