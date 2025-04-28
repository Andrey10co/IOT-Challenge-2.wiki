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
