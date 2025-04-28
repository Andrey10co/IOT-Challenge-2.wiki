# **IOT Proyecto**

## **Miembros del Equipo #9**
- Santiago Navarro Cuy  
- Andrey Esteban Conejo Gómez  

## **Caso de Uso**
Colombia enfrenta crecidas de ríos debido a lluvias intensas, lo que puede causar inundaciones y afectar a comunidades enteras. Este proyecto propone un sistema de detección temprana de crecidas utilizando un microcontrolador ESP32, sensor de ultrasonido, sensor de lluvia, pantalla LCD y un buzzer.

El sistema monitorea en tiempo real el nivel del agua y la presencia de lluvia. Cuando se detectan niveles críticos, se generan alertas visuales en la pantalla y sonoras a través del buzzer, permitiendo una respuesta rápida e inmediata para mitigar riesgos.

## **Componentes Requeridos**

### **Hardware**
- **ESP32** – Microcontrolador principal.
- **Sensor de ultrasonido (HC-SR04)** – Mide la distancia del agua.
- **Sensor de lluvia** – Detecta la presencia de precipitación.
- **Pantalla LCD 16x2** – Muestra información en tiempo real.
- **Buzzer** – Alarma sonora en caso de alerta alta.
- **Cables y protoboard** – Para las conexiones.
- **Fuente de alimentación (ARDUINO UNO)** – Para energizar el sistema.

### **Software Utilizado Para la ESP32**

#### **Entorno de Desarrollo**
- **Arduino IDE**: Entorno de desarrollo para programar y cargar código en el ESP32.

#### **Librerías**
- **LiquidCrystal** → Controla pantallas LCD (HD44780).
- **WiFi** → Conecta el ESP32 a redes WiFi.
- **ArduinoJson** → Maneja datos en formato JSON.
- **ESPAsyncWebServer** → Servidor web asíncrono para mejor rendimiento.
- **SPIFFS** → Almacena archivos web (HTML, CSS, JS) en la memoria del ESP32.

#### **Plugin ESP32FS**
- Permite subir archivos al SPIFFS desde Arduino IDE.

### **Software Utilizado Para la Raspberry Pi**

#### **Entorno de Desarrollo**
Python ejecutándose en una Raspberry Pi (o cualquier Linux que soporte Mosquitto, SQLite, y librerías Python).

#### **Software Adicional**
- **Mosquitto**: Servidor/broker MQTT instalado localmente en la Raspberry Pi.
- **SQLite**: Motor de base de datos ligera, usado para almacenar datos históricos.

#### **Librerías de Python**
- **paho-mqtt**: Permite conectarse a brokers MQTT (como Mosquitto o Ubidots) para enviar y recibir mensajes.
- **sqlite3**: Maneja bases de datos SQLite de forma local (inserciones, consultas, creación de tablas).
- **json**: Codifica y decodifica datos en formato JSON (útil para comunicación con Ubidots y MQTT).
- **time**: Gestiona tiempos, fechas, y pausas (sleep) en el programa.
- **os**: Maneja directorios y archivos (verifica si existe la carpeta de la base de datos).
- **threading**: Permite ejecutar tareas en paralelo (como enviar datos periódicamente sin detener la recepción MQTT).

#### **Servicios en la Nube**
- **Ubidots**: Plataforma IoT que recibe los datos enviados desde el ESP32/Raspberry y permite visualizar niveles, alarmas, etc.

---

## **Implementación**

### **Conexión de Sensores y Actuadores**
1. **Sensor de ultrasonido**: Instalado sobre el agua para medir su nivel.
2. **Sensor de lluvia**: Colocado en un área expuesta para detectar precipitaciones.
3. **Pantalla LCD**: Conectada al ESP32 para mostrar los niveles en tiempo real.
4. **Buzzer**: Se activa si la alerta es alta.
5. **Configuración WiFi**: El sistema se conecta a una red WiFi específica.
6. **Servidor Web**: Se inicia un servidor para mostrar una página web con los datos de los sensores.

### **Configuración de Umbrales**
Dado que el contenedor del prototipo tiene una altura de **20 cm**, se establece que **2 cm de nivel de agua representan 1 metro en la realidad**. Por lo tanto, cuando el agua alcance los **20 cm**, esto equivaldrá a **10 metros reales**, lo que indica un posible desbordamiento.

#### **Niveles de Alerta:**
- **Estado Normal** → Menos de **10 cm** de agua.
- **Alerta Baja** → Entre **10 cm y 14 cm** (precaución).
- **Alerta Alta** → Más de **14 cm** → Se activa el buzzer.
- **Nivel Crítico** → **20 cm (equivalente a 10 m reales)** → Indica posible desbordamiento.

---

## **Lógica de Programación en ESP32**
1. Lectura continua de sensores.
2. Procesamiento de datos y comparación con umbrales.
3. Activación del buzzer en caso de alerta.
4. Actualización de datos en la pantalla LCD.
5. Actualización de datos en servidor web.
6. Activación del buzzer en caso de alerta.

---

## **Salidas del Sistema**

### **Pantalla LCD y Servidor Web:**
- Muestra el nivel del agua en centímetros.
- Indica el estado de alerta: Baja, Media o Alta.
- Si hay lluvia, se muestra en pantalla.

### **Buzzer:**
- Se activa en alerta alta, advirtiendo sobre posible desbordamiento.

### **Datos Procesados:**
- Se puede registrar la evolución del nivel del agua en intervalos de tiempo.
- El sistema reacciona dinámicamente ante cambios en el nivel del agua.
