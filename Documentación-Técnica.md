# 1. Resumen General

## Motivación del proyecto

Los ríos son un pilar fundamental de la riqueza natural de Colombia, desempeñando un papel clave en la biodiversidad, el equilibrio ecológico y el desarrollo económico del país. Representan una fuente invaluable de recursos, no solo en términos de abastecimiento de agua, sino también en actividades como la **pesca, el turismo y el transporte de mercancías**.  

Gracias a su importancia, muchas poblaciones y asentamientos han surgido a lo largo de sus riberas, estableciendo una estrecha relación entre las comunidades y estos cuerpos de agua.  

Sin embargo, esta cercanía también conlleva **riesgos significativos**, especialmente debido a las frecuentes lluvias que afectan diversas regiones del país. Las **precipitaciones constantes** pueden provocar el aumento del caudal de los ríos, generando **desbordamientos e inundaciones** que ponen en peligro la vida de las personas y sus viviendas.  

A lo largo de los años, estos eventos han causado **pérdidas humanas y materiales considerables**, evidenciando la necesidad de contar con mecanismos efectivos de **monitoreo y prevención**.  


## Justificación

* Para abordar este problema, se ha desarrollado un sistema  funcional que permite la monitorización y detección en tiempo real de crecidas en ríos. El sistema emplea sensores de ultrasonido y de lluvia, junto con un buzzer para alertar sobre el aumento crítico del nivel del agua. Se prioriza una notificación in situ mediante alarmas físicas y una visualización en tiempo real, sin depender de redes de telecomunicaciones.

Adicionalmente, en esta segunda versión del proyecto, se ha incorporado una web embebida dentro del microcontrolador para visualizar los datos de los sensores en tiempo real y gestionar los actuadores. Esto permite a los usuarios monitorear el sistema de manera remota sin la necesidad de hardware adicional.

## Estructura de la documentación

* Esta documentación presenta el proceso de diseño, desarrollo, implementación y validación del sistema, incluyendo su arquitectura, restricciones de diseño, configuración experimental, resultados y posibles mejoras futuras.

# 2. Solución Propuesta
## Restricciones de Diseño

* **Técnicas:** El sistema debía ser autónomo y no depender de internet o redes de comunicación para su funcionamiento.

* **Económicas:** Se buscó utilizar componentes accesibles como Arduino, sensores de ultrasonido y de lluvia, y un buzzer para alertas.


* **Espacio:** El prototipo debía ser compacto y resistente a condiciones de humedad y exposición prolongada.

* **Escalabilidad:** Si bien el prototipo funciona para un área específica, el diseño permite adaptaciones para monitorear múltiples ríos.

* **Temporales:** Dado que se requería un desarrollo rápido, se priorizó una arquitectura simple pero efectiva.

## Arquitectura Propuesta

El sistema consta de los siguientes módulos:

1.Módulo de Censado:

- * Sensor de ultrasonido: Mide la distancia entre el sensor y el nivel del agua.

- * Sensor de lluvia: Detecta la presencia y cantidad de precipitación.

2. Módulo de Procesamiento:

- * ESP32: Recibe y procesa las señales de los sensores, comparándolas con umbrales críticos predefinidos.
3. Módulo de Alerta:

- * Buzzer: Activa una alarma sonora en caso de crecida del agua.

4. Módulo WEB Embebido:

- * Se ha incorporado una web embebida en el microcontrolador que permite visualizar el estado de los sensores en tiempo real y activar o desactivar los actuadores según sea necesario.
- * Esta interfaz se desarrolla con HTML, CSS y JavaScript básico, y se aloja en el microcontrolador para garantizar su funcionamiento sin necesidad de conexión externa.

*  Diagrama de bloques (hardware y software)

![image](https://github.com/user-attachments/assets/45ad5ea7-fc98-4727-bb80-001a8ba7d972)


* Arquitectura IoT
![Mapa conceptual](https://github.com/user-attachments/assets/30f3746a-b09f-4628-9e51-201b70dc2ec7)


## Desarrollo Teórico Modular

###  Criterios de diseño establecidos
* Niveles de Alerta según la Medición del Sensor
* * Alerta alta 🚨: Si la distancia detectada por el sensor es menor a 6 cm, se activa una señal de emergencia.
* * Alerta media ⚠️: Si la distancia está entre 6 cm y 10 cm, se activa una alerta preventiva.
Alerta baja 🟢: Si la distancia es mayor a 10 cm, no se activa ninguna alarma.
* Escalado del modelo
* * El sensor de ultrasonido se colocó a 2 cm del tope del contenedor.
* * A escala del modelo, 2 cm representan 1 metro en la realidad, por lo que el umbral de desbordamiento en la simulación equivaldría a un incremento de 1 metro en un río real.
 * Ubicacion de sensores
* * El sensor de ultrasonido debía estar ubicado en una zona estable y protegida contra interferencias externas como el viento o reflejos de la superficie del agua.
* * El sensor de lluvia debía estar expuesto a la intemperie para captar de manera precisa la cantidad de precipitación.

* Activacion del buzzer
* * Si el nivel del agua alcanza el umbral de alerta alta (menos de 6 cm), se activa el buzzer para emitir una señal sonora de advertencia.
* * La duración de la alarma y la repetición de las alertas dependen del tiempo en que se mantenga el nivel crítico.


* Diagrama esquematico 
![Sensor de nivel de Agua](https://github.com/user-attachments/assets/80bc2616-d414-46e5-82fd-ec1a4eaee8ed)



# 3. Configuración Experimental, Resultados y Análisis
## Entornos de Pruebas

Las pruebas se desarrollaron en un **entorno controlado**, donde se simuló el aumento del nivel de los ríos virtiendo agua en un **recipiente** que permitió replicar, a escala, las crecidas. El sensor ultrasonico se ubico en la parte superior de este recipiente para poder calcular la distancia de este respecto al agua. El sensor de lluvia se ubico en una posicion que le permitiera estar en contacto con el agua al momento de hacer las pruebas.

Este enfoque permitió:  
- Evaluar la **efectividad** de la solución propuesta  
- Realizar **ajustes** necesarios para mejorar su precisión  
- Validar el sistema de **alertas** en diferentes escenarios  

Gracias a este método, se pudo comprobar el funcionamiento del sistema antes de su implementación en un entorno real.

## Descripción de pruebas realizadas  
Para las pruebas de funcionamiento, se elaboró un prototipo que permitió aumentar progresivamente el nivel del agua y comprobar la precisión del sensor ultrasónico. Las mediciones obtenidas fueron correctas, con un pequeño margen de error. En una protoboard se montaron un display LCD y un buzzer, los cuales generaron alertas cuando se detectó un cambio considerable en el nivel del agua o la presencia de lluvia, adicionalmente toda la data que obtuvimos se representa satisfactoriamente en la web alojada dentro del microcontrolador.  

## Comparación de resultados esperados vs. obtenidos  
- Durante el período de prueba, los resultados fueron acertados, logrando medir correctamente la distancia entre el agua y el sensor y, con base en ello, mostrar las alertas apropiadas, además de detectar la presencia de lluvia. La combinación de ambos sensores permitió reconocer el nivel de amenaza y su causa, ya sea lluvia u otro elemento externo.  
- Se identificó un fallo en el sensor de lluvia, que enviaba señales cuando estaba mojado, aunque no estuviera lloviendo. Para solucionar este problema, se ajustó la resistencia del sensor, logrando una mejor precisión en la detección.  

# 4. Autoevaluación del Protocolo de Pruebas  

### Análisis crítico del protocolo de pruebas  
Para estas pruebas, se llenó el recipiente lentamente con agua y se observaron las mediciones obtenidas y las alertas correspondientes. Además, se verificó que el sensor de lluvia tuviera contacto con el agua vertida, asegurando el correcto funcionamiento de ambos sensores de forma síncrona.  

### Hallazgos relevantes  
Las pruebas en un ambiente controlado fueron exitosas; sin embargo, en un entorno real se deben considerar factores externos que puedan afectar las mediciones, como animales o partes de árboles que puedan entrar en contacto con los sensores.  

# 5. Conclusiones  
- La implementación del sistema de monitoreo ha sido efectiva, permitiendo la detección temprana de crecidas.

- La integración de la web embebida mejoró la visualización y control de los actuadores.

- Se identificó la necesidad de optimizar el sensor de lluvia para evitar falsas alarmas.

# 6. Trabajo futuro  
Para mejorar el sistema, se plantean las siguientes mejoras:  
- **Optimización del sensor de lluvia**: Implementar un sistema de filtrado de señales para evitar falsas alarmas cuando el sensor esté húmedo pero no haya precipitación.   
- **Optimización en sistema WEB**: que incluya funcionalidades adicionales como registro de datos históricos, mejora visual de los diferentes apartados.
- **Consumo energético**: Optimizar el consumo energético del sistema para que pueda operar de manera autónoma con energía solar o baterías de larga duración.  

# 7. Anexos
* Código Fuente

```cmp
#include <LiquidCrystal.h>

// Definición de pines de conexión para sensores y actuadores
const int PinTrig = 7;        // Pin de activación del sensor ultrasónico
const int PinEcho = 6;        // Pin de recepción del eco del sensor ultrasónico
const int PinBuzzer = 8;      // Pin del buzzer para alertas sonoras
const int PinLluvia = 9;      // Pin de entrada digital para el sensor de lluvia (D0)
const float VelSon = 34000.0; // Velocidad del sonido en cm/s para calcular la distancia

// Configuración de la pantalla LCD con los pines correspondientes
LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

// Variables de control para la alerta de lluvia
bool alertaLluviaMostrada = false;
unsigned long tiempoUltimaAlerta = 0;
const int tiempoEsperaLluvia = 100000; // Intervalo de espera entre alertas (100s)

void setup()
{
  Serial.begin(9600); // Inicializa la comunicación serial a 9600 baudios
  pinMode(PinTrig, OUTPUT);
  pinMode(PinEcho, INPUT);
  pinMode(PinBuzzer, OUTPUT);
  pinMode(PinLluvia, INPUT); // Configurar el sensor de lluvia como entrada digital

  lcd.begin(16, 2); // Configura la pantalla LCD con 16 columnas y 2 filas
  lcd.clear();      // Limpia la pantalla LCD
}

void loop()
{
  // Leer el estado del sensor de lluvia (0 = lluvia detectada, 1 = sin lluvia)
  int estadoLluvia = digitalRead(PinLluvia);
  String mensajeLluvia = (estadoLluvia == 0) ? "Alerta de Lluvia" : "Sin Lluvia";

  Serial.print("Estado de lluvia: ");
  Serial.println(mensajeLluvia);

  // Si se detecta lluvia y ha pasado el tiempo de espera, mostrar alerta en la pantalla LCD
  if (estadoLluvia == 0 && millis() - tiempoUltimaAlerta >= tiempoEsperaLluvia)
  {
    mostrarAlertaLluvia(mensajeLluvia);
    tiempoUltimaAlerta = millis(); // Registrar el tiempo de la última alerta
    alertaLluviaMostrada = true;
  }
  else
  {
    alertaLluviaMostrada = false;
  }

  // Si no se está mostrando una alerta de lluvia, medir el nivel del agua
  if (!alertaLluviaMostrada)
  {
    float distancia = medirDistancia(); // Obtener la distancia del agua al sensor
    Serial.print("Nivel de Agua: ");
    Serial.print(distancia);
    Serial.println(" cm");

    // Mostrar la distancia en la pantalla LCD
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("Agua: ");
    lcd.print(distancia);
    lcd.print(" cm");

    lcd.setCursor(0, 1);

    // Evaluar el nivel del agua y activar alertas en caso necesario
    if (distancia < 6) // Nivel de agua muy alto (peligro de inundación)
    {
      lcd.print("ALERTA: INUNDACION");
      digitalWrite(PinBuzzer, HIGH); // Activar buzzer
    }
    else if (distancia < 10) // Nivel de agua elevado (precaución)
    {
      lcd.print("ALERTA: Precaucion");
      digitalWrite(PinBuzzer, LOW); // Buzzer apagado
    }
    else // Nivel de agua dentro del rango seguro
    {
      lcd.print("Estado: Normal");
      digitalWrite(PinBuzzer, LOW); // Buzzer apagado
    }
  }

  delay(500); // Pequeña pausa antes de repetir el ciclo
}

// Función para mostrar la alerta de lluvia en la pantalla LCD con animación de desplazamiento
void mostrarAlertaLluvia(String mensaje)
{
  for (int i = 15; i >= -14; i--)
  {
    lcd.clear();
    lcd.setCursor(i, 0);
    lcd.print(mensaje);
    delay(200); // Retardo para el efecto de desplazamiento
  }
  lcd.clear();
}

// Función para medir la distancia con el sensor ultrasónico
float medirDistancia()
{
  digitalWrite(PinTrig, LOW);
  delayMicroseconds(2);
  digitalWrite(PinTrig, HIGH);
  delayMicroseconds(10);
  digitalWrite(PinTrig, LOW);

  unsigned long tiempo = pulseIn(PinEcho, HIGH); // Medir duración del pulso de eco
  return tiempo * 0.000001 * VelSon / 2.0; // Convertir tiempo a distancia en cm
}
```

# 8. Tabla de Responsabilidades

| Tarea                          | Responsable  |
|--------------------------------|-------------|
| Diseño del hardware           | Integrante 1 |
| Implementación de sensores     | Integrante 2 |
| Programación del Arduino       | Integrante 1 |
| Desarrollo de la web embebida  | Integrante 2|
| Pruebas experimentales        | Integrante 1 |
| Análisis de resultados        | Integrante 2 |
| Redacción de documentación    | Integrante 1 |
| Optimización y mejoras        | Integrante 2 |


* Material complementario
# 9. Video de Validación

