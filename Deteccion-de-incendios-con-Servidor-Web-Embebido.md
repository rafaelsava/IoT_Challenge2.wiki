## Resumen general
 **motivación:**
 
**Justificacion:**
 
**estructura documentación:**

## Solución Propuesta

###  Objetivos 

Para garantizar que el diseño del sistema IoT cumpla con los requisitos establecidos, se han definido los siguientes objetivos bajo la metodología SMART:

- **Específico:**  
  Desarrollar un sistema IoT que monitorice en tiempo real la presencia de incendios en los cerros orientales de Bogotá, utilizando sensores de temperatura, gas/humo y detección de llamas, e incluya un “tablero de control” web embebido en el ESP32, accesible a través de la WLAN local para visualizar datos actuales y un historial reciente, así como para gestionar alarmas.

- **Medible:**  
  - El sistema activará una alerta cuando se detecte un incremento persistente en al menos dos de los tres factores (temperatura, gas/humo, llama) durante 3 segundos continuos.  
  - Las mediciones se actualizarán cada 1 segundo para la temperatura y una respuesta adecuada para la detección de gases.

- **Alcanzable:**  
  Se utilizarán componentes de bajo costo (ESP32, DS18B20, MQ-2 y sensor de llama) y se implementará un servidor web embebido, asi como FreeRTOS para gestionar tareas concurrentes de forma efectiva.

- **Relevante:**  
  La detección temprana de incendios mejora el tiempo de respuesta ante emergencias y contribuye a la seguridad de las comunidades y la preservación de los ecosistemas. La interfaz web facilita la toma de decisiones en tiempo real por parte de las autoridades.

- **Limitado en el Tiempo:**  
  El prototipo debe ser funcional y validado en un plazo predefinido, con pruebas iniciales en laboratorio que confirmen su correcto funcionamiento.

###  Requisitos del Sistema 

Los siguientes requisitos fueron definidos usando el estándar ISO/IEC/IEEE 29148:2011 [3].

#### Requisitos Funcionales
- El sistema debe leer y procesar los datos de los sensores de temperatura, gas/humo y detección de llamas.
-  Activar una alerta cuando al menos dos de los tres sensores registren valores superiores a sus umbrales durante 3 segundos continuos.
- Mostrar en un “tablero de control” web los datos actuales y un historial reciente de mediciones.
- Permitir la desactivación remota de alarmas a través del servidor web.

#### Requisitos No Funcionales
-  Precisión en la medición de temperatura y respuesta adecuada en la detección de gases.
-  Tiempo de respuesta inferior a 3 segundos para la activación de alertas.
-  Consumo energético eficiente.
-  Actualización de la información en el tablero de control.

#### Requisitos de Interfaz
-  Comunicación entre el ESP32 y los sensores a través de protocolos analógicos/digitales y OneWire para el DS18B20.
-  Interfaz de usuario basada en HTML/CSS/JavaScript, con endpoints para datos actuales, historial y reset de alarmas.

### Restricciones de Diseño 
Las siguientes restricciones fueron definidas haciendo uso del estándar ISO/IEC/IEEE 29148:2011 [3].

####  Restricciones Técnicas
- **Plataforma:** Utilización del ESP32.
- **Sensores:**  
  - **DS18B20**
  - **MQ-2**   
  - **Sensor de Llama** 
- **Detección Persistente** 

#### Restricciones Económicas
- Uso de componentes de bajo costo que permitan la escalabilidad sin comprometer la precisión y fiabilidad del sistema.

#### Restricciones de Espacio
- El sistema debe ser compacto y de fácil instalación, utilizando sensores y módulos con dimensiones reducidas.

#### Restricciones de Escalabilidad
- Diseño modular que permita la incorporación de más sensores o nodos en el futuro sin una reestructuración mayor del sistema.
- Capacidad de ampliar el historial y la funcionalidad de la interfaz web.


### Arquitectura Propuesta

La solución se divide en dos bloques principales: **Hardware** y **Software**.

####  Arquitectura Hardware
- **DS18B20 (Sensor de Temperatura):**
Este sensor se utiliza para medir la temperatura ambiente. Se ha ajustado un umbral de 27°C para la activación de alarmas, considerando que las condiciones de laboratorio presentan una temperatura ambiente cercana a 24°C. El proceso de calibración implica escalar las lecturas, en caso de observar valores en el rango de 8.4°C a 13°C, a fin de garantizar que la medición corresponda al entorno real de operación.

- **MQ-2 (Sensor de Gases/Humo):**
El MQ-2 detecta la presencia de gases inflamables y humo. Su umbral se ha configurado en 700 ppm, basándose en mediciones realizadas en laboratorio donde se observaban valores ambientales alrededor de 500 a 600 ppm. Se recomienda realizar una calibración adicional en campo para ajustar el umbral a las condiciones específicas del entorno operativo.

- **Sensor de Llama:**
Este sensor está diseñado para detectar la presencia de llamas mediante la medición de la radiación infrarroja o ultravioleta. Su umbral se determinó experimentalmente.

- **Actuadores:**  
  - **LEDs:**  
    - Verde: Condiciones normales.  
    - Amarillo: Alarma de 2 factores (posible incendio).  
    - Rojo: Alarma de 3 factores (incendio confirmado).  
  - **Buzzer:** Emite alertas sonoras.  
  - **Pantalla LCD I2C:** Muestra datos in situ en tiempo real.
- **Interconexión:**  
  - Conexiones digitales y analógicas entre el ESP32 y los sensores/actuadores.  

![Diagrama_Bloques_Ch2](https://github.com/user-attachments/assets/ed858336-b14a-4bd7-b6ca-5f5e2ea71073)


####  Arquitectura Software
- **Servidor Web Embebido:**  
  - Permite el acceso a un “tablero de control” desde navegadores (PC o dispositivos móviles) mediante la WLAN.  
  - Endpoints disponibles: raíz (dashboard), datos actuales, historial y reinicio de alarmas.
- **Módulo de Adquisición de Datos:**  
  - Implementado como una tarea independiente en FreeRTOS, que realiza lecturas de los sensores cada 1 segundo.  
  - Almacena un historial circular de mediciones para su posterior visualización.
- **Módulo de Alerta:**  
  - Evalúa las condiciones críticas de los sensores.  
  - Se activan dos niveles de alerta:
    - **Alarma de 2 factores ("Posible Incendio"):** Se activa cuando dos sensores (por ejemplo, temperatura y gas) superan sus umbrales durante 3 segundos; se enciende el LED amarillo y se emite un tono de alerta.
    - **Alarma de 3 factores ("Incendio Seguro"):** Se activa cuando los tres sensores superan sus umbrales persistentemente; se enciende el LED rojo y se emite un tono de alerta.
- **Detección Persistente:**  
  - Las alarmas solo se activan si los valores críticos se mantienen de forma continua durante 3 segundos.
- **Manejo del Historial y Control Remoto:**  
  - El sistema almacena un historial de las últimas mediciones y permite reiniciar manualmente las alarmas desde la interfaz web.


![Diagrama_Bloques_Sw_Ch2](https://github.com/user-attachments/assets/c81136f5-e3a8-4a42-bfa6-8a2a9ae8f744)

La solución se estructura en tres niveles principales: **Percepción, Computación y Conectividad**.

#### Percepción  
  Este componente se encarga de la adquisición de datos, es decir, de capturar las cantidades físicas (temperatura, gas/humo y presencia de llamas) del entorno, por medio de los sensores de gas, temperatura y llama y convertirlas en señales eléctricas para mostrar los datos en la LCD y generar alarmas con el buzzer y los LEDs.

#### Computación
  Este nivel es responsable de proporcionar una interfaz a los sensores y actuadores, procesar los datos adquiridos y transferirlos al componente de conectividad. Para esto se utilizó el ESP32 en el que se gestiona las tareas haciendo uso de FreeRTOS.

#### Conectividad
  Este componente se encarga de transmitir los datos procesados hacia el exterior, permitiendo el monitoreo remoto mediante El ESP32 que utiliza su conectividad WiFi para conectarse a la WLAN proporcionada por la alcaldía, asi como el servidor web con los siguientes endpoints disponibles:  
    - **Dashboard (/)**
    - **Datos actuales (/data)**
    - **Historial (/history)**
    - **Reinicio de alarmas (/reset)**


### Desarrollo Teórico Modular

#### Criterios de Diseño Establecidos
- **Modularidad y Separación de Funciones:**  
  - Dividir la funcionalidad en módulos independientes: adquisición de datos, procesamiento de alertas, y gestión de la interfaz web.
- **Eficiencia y Confiabilidad:**  
  - Utilizar FreeRTOS para garantizar la ejecución concurrente de tareas, lo que evita que la lectura de sensores bloquee la actualización de la interfaz web.
- **Persistencia y Estabilidad:**  
  - Implementar una detección persistente (3 segundos) para minimizar falsos positivos.
- **Escalabilidad:**  
  - Diseño modular que permita agregar nuevos sensores o funciones sin alterar la arquitectura principal.

#### Estándares Aplicados
- **ISO/IEC/IEEE 29148:2011:**  
  Utilizado para la definición de los requisitos del sistema (funcionales, no funcionales y de interfaz) y para establecer las restricciones de diseño.
- **IEEE 802.11:**  
  Asegura la compatibilidad e interoperabilidad en la comunicación WiFi.
- **Buenas Prácticas en Ingeniería de Software y Programación:**  
  Uso de patrones de diseño, modularidad y optimización en C para sistemas embebidos.


####  Diagramas 
- **Diagrama de Actividades:**  


![activi](https://github.com/user-attachments/assets/5aaad342-9a0b-4c44-a37d-b492922ec53e)

El diagrama de actividades representa el flujo del sistema IoT para detección de incendios, dividido en tres secciones:

- Sistema: Inicia el sistema, conecta a WiFi, configura periféricos y lanza la tarea de sensores con FreeRTOS.

- Sensado: Mide temperatura, gas y llama, guarda datos, evalúa alarmas y activa alertas si es necesario.

- Servidor Web: Atiende solicitudes HTTP, envía datos en JSON, historial almacenado y permite resetear alarmas.

El sistema garantiza monitoreo en tiempo real y respuesta rápida ante incendios.

#### Esquemático de Hardware
- Representa la interconexión física entre el ESP32, los sensores (DS18B20, MQ-2, sensor de llama) y los actuadores (LEDs, buzzer, LCD I2C).  
- Se especifican los pines utilizados, conexiones de alimentación y protocolos (OneWire para DS18B20, I2C para LCD).

![WhatsApp Image 2025-03-24 at 12 56 12 PM](https://github.com/user-attachments/assets/c33267e0-dbae-4d04-a1e1-4e47064396a5)

## Conexión Física

### Buzzer (GPIO27)
- Conectar el pin positivo del buzzer a `GPIO27`.
- Conectar el pin negativo a `GND`.

### Sensor de Gas (GPIO35 - ADC1)
- Salida analógica del sensor → `GPIO35`.
- `VCC` → `3.3V` o `5V` (según el sensor).
- `GND` → `GND`.

### Botón de Flama (GPIO15 - Entrada Digital con Pull-up)
- Un extremo del botón a `GPIO15`.
- Otro extremo a `GND`. (Usa la resistencia pull-up interna del ESP32).

### LEDs (GPIO19, GPIO18, GPIO5 - Salidas Digitales)
- **LED Rojo**: Ánodo a `GPIO19`, cátodo a `GND` (usa una resistencia de `220Ω`).
- **LED Verde**: Ánodo a `GPIO18`, cátodo a `GND`.
- **LED Amarillo**: Ánodo a `GPIO5`, cátodo a `GND`.

### Sensor de Temperatura DS18B20 (GPIO4 - OneWire)
- Cable de datos a `GPIO4`.
- `VCC` a `3.3V` o `5V`.
- `GND` a `GND`.
- *(Coloca una resistencia de `4.7kΩ` entre el pin de datos y `VCC` para el correcto funcionamiento del OneWire).*

### Pantalla LCD I2C (SDA -> GPIO21, SCL -> GPIO22)
- `SDA` → `GPIO21`.
- `SCL` → `GPIO22`.
- `VCC` → `5V`.
- `GND` → `GND`.


### Implementación de FreeRTOS vs. ISR

#### Justificación del Uso de FreeRTOS
- **Limitaciones de los ISR:**  
  - Los ISR tienen limitaciones en el procesamiento y en la ejecución de tareas complejas, lo que puede causar bloqueos o interferencias si se utilizan para múltiples lecturas o para procesar grandes volúmenes de datos [1].
- **Ventajas de FreeRTOS en este Caso:**  
  - Permite la creación de tareas concurrentes que se ejecutan en hilos separados, lo que es esencial para:
    - **Adquisición de Datos:** Una tarea dedicada (por ejemplo, `sensorTask`) se encarga de leer los sensores cada 1 segundo sin interrumpir la ejecución de otras funciones.
    - **Actualización del Servidor Web:** El servidor web puede seguir respondiendo a las peticiones de los usuarios sin retrasos causados por la lectura de sensores.
  - FreeRTOS proporciona mecanismos de sincronización (colas, semáforos) que garantizan el acceso seguro a variables compartidas, lo que es crítico en un sistema donde la consistencia y la integridad de los datos son fundamentales [2].
  - La implementación con FreeRTOS mejora la escalabilidad y robustez del sistema, permitiendo añadir nuevas tareas en el futuro sin afectar el rendimiento global [2].

####  Implementación de FreeRTOS
- **Creación de la Tarea `sensorTask`:**
  - **Inicialización:**  
    Se inicia la tarea `sensorTask` en el arranque del sistema, donde se llama a `sensors.begin()` para inicializar el sensor DS18B20 y se configura la resolución del ADC para el sensor de gas.
  - **Ciclo de Ejecución:**  
    La tarea realiza lo siguiente en cada ciclo (cada 1 segundo):
    - Lee los valores de temperatura, gas y llama.
    - Actualiza variables globales `volatile` para que otros módulos (por ejemplo, el servidor web) tengan acceso a los datos más recientes.
    - Almacena cada medición en un buffer circular para mantener un historial de datos.
    - Evalúa si los valores críticos se mantienen de forma continua durante 3 segundos (detección persistente) para activar una alerta.
    - Diferencia entre dos niveles de alarma:
      - **Alarma de 2 factores ("Posible Incendio")**: Se activa si dos sensores superan sus umbrales.
      - **Alarma de 3 factores ("Incendio Seguro")**: Se activa si los tres sensores están por encima de sus umbrales.
  - **Sincronización:**  
    Se emplean mecanismos de FreeRTOS para asegurar que la tarea `sensorTask` no interfiera con la ejecución del servidor web ni con otras tareas, garantizando una operación fluida y en tiempo real.

## Configuración Experimental, Resultados y Análisis

### Configuración Experimental

#### Objetivos de la Prueba
- Validar la detección temprana de incendios mediante la monitorización en tiempo real de los sensores de temperatura, gas/humo y sensor de llama.
- Verificar la precisión y el tiempo de respuesta del sistema para activar alertas basadas en la detección persistente (3 segundos).
- Evaluar la funcionalidad del servidor web embebido para la visualización de datos actuales e históricos, así como para el control remoto (reset de alarmas).

#### Ambiente de Pruebas
- **Laboratorio controlado:** Se realizaron pruebas iniciales en un entorno de laboratorio donde se controlaron las condiciones ambientales.
- **Simulación de condiciones de incendio:** Se utilizaron fuentes de calor controladas y dispositivos generadores de humo/gases para simular escenarios de incendio.
- **Configuración de umbrales:**
  - **Temperatura:** Umbral establecido en 27°C (con base en pruebas preliminares con una temperatura ambiente promedio de 24°C).
  - **Gas/humo:** Umbral configurado en 700 ppm (ajustado a partir de niveles normales de 500-600 ppm en el laboratorio).
  - **Sensor de llama:** Se estableció la sensibilidad para detectar la presencia de una llama directa.
- **Software:**
  - Se implementó un servidor web embebido en el ESP32 para mostrar datos en tiempo real y almacenar un historial de mediciones.
  - La gestión de tareas se realizó utilizando FreeRTOS, con una tarea dedicada para la adquisición de datos (`sensorTask`) y otra para el manejo del servidor web.

#### Procedimiento Experimental
1. **Inicialización del Sistema:**
   - Configuración de sensores y calibración inicial.
   - Conexión del ESP32 a la WLAN de pruebas.
   - Verificación de la correcta visualización de datos en la pantalla LCD y acceso al "tablero de control" web.
2. **Simulación de Eventos:**
   - **Evento 1:** Incremento controlado de la temperatura utilizando una fuente de calor, simulando una elevación de 24°C a 30°C en un período progresivo.
   - **Evento 2:** Introducción de gas mediante mechero para elevar la concentración de gases por encima del umbral (700 ppm).
   - **Evento 3:** Emisión de una luz intensa a través de un mechero que genera llama.
   - **Eventos combinados:** Se realizaron pruebas en las que dos o tres condiciones críticas se activaron de manera simultánea y persistente durante más de 3 segundos.
3. **Recopilación de Datos:**
   - Se registraron los valores de los sensores cada 1 segundo.
   - Se monitoreó la activación de los LED (amarillo para dos factores, rojo para tres factores) y la emisión de alertas sonoras.
   - Se almacenó el historial de mediciones en un buffer circular y se verificó la correcta actualización del "tablero de control" web.

### Resultados Obtenidos

#### Detección y Respuesta
- **Detección de Incrementos:**
  - Los sensores registraron incrementos de temperatura, gas y activación del sensor de llama de forma precisa.
  - En pruebas con dos factores críticos (por ejemplo, temperatura y gas) mantenidos por más de 3 segundos, se activó la alerta de "Posible Incendio" (LED amarillo y tono de alerta), cumpliendo con el criterio establecido.
- **Alerta de Incendio Seguro:**
  - Cuando los tres sensores superaron sus umbrales de forma persistente, se activó la alerta crítica (LED rojo y tono de alerta), indicando un incendio confirmado.
- **Tiempo de Respuesta:**
  - El sistema registró un tiempo de respuesta inferior a 3 segundos en la activación de alertas, validando la eficiencia del procesamiento en tiempo real.

#### Visualización y Control Remoto
- **Tablero de Control Web:**
  - Se comprobó que los datos actuales e históricos se mostraban correctamente en el dashboard.
  - Los endpoints configurados (`/data`, `/history`, `/reset`) funcionaron de manera adecuada, permitiendo la visualización en tiempo real y la gestión remota de las alarmas.
- **Interfaz de Usuario:**
  - La interfaz web mostró información clara y actualizada, facilitando la interpretación de los datos por parte de los operadores.

#### Análisis de Resultados
- **Eficacia de la Detección:**
  - La combinación de sensores permitió una detección robusta, reduciendo la probabilidad de falsos positivos mediante la verificación de condiciones persistentes.
- **Fiabilidad del Sistema:**
  - La utilización de FreeRTOS aseguró que las tareas de adquisición de datos y actualización de la interfaz web se ejecutaran concurrentemente sin interferencias, lo que se reflejó en una operación estable.

---

## Autoevaluación del Protocolo de Pruebas

### Fortalezas del Protocolo
- **Metodología Sistemática:**
  - El protocolo sigue un enfoque estructurado (inicialización, simulación, recopilación y análisis), lo que facilita la identificación de fallas y el ajuste de parámetros.
- **Uso de Escenarios Reales:**
  - La simulación de condiciones reales de incendio (incremento de temperatura, generación de humo y detección de llama) permite evaluar la respuesta del sistema en situaciones representativas.
- **Medición en Tiempo Real:**
  - La adquisición de datos cada 1 segundo y la respuesta inmediata del sistema validan la efectividad de la integración de hardware y software.
- **Flexibilidad y Escalabilidad:**
  - La configuración modular y el uso de FreeRTOS permiten adaptar el protocolo a futuras actualizaciones, como la incorporación de nuevos sensores o algoritmos de detección.

### Debilidades y Retos Encontrados
- **Condiciones Ambientales Controladas:**
  - Las pruebas realizadas en laboratorio pueden no reflejar completamente las condiciones variables y adversas que se pueden encontrar en campo (por ejemplo, cambios bruscos de temperatura, humedad, etc.).
- **Limitación en la Simulación de Humo/Gases:**
  - El uso de dispositivos generadores de vapor o gases inofensivos puede no reproducir con exactitud la dinámica de un incendio real, afectando la validación de los umbrales establecidos.

### Propuestas de Mejora
- **Validación en Campo:**
  - Realizar pruebas en escenarios reales (por ejemplo, en una zona de prueba controlada al aire libre) para ajustar y validar los umbrales en condiciones ambientales variables.
- **Mejora de la Calibración Dinámica:**
  - Implementar algoritmos que permitan ajustar de forma dinámica los umbrales de detección en función de las condiciones ambientales actuales, reduciendo falsos positivos o negativos.
- **Optimización de la Sincronización:**
  - Revisar y mejorar la gestión de tareas concurrentes en FreeRTOS, específicamente en el manejo de interrupciones y la sincronización de datos, para minimizar posibles interferencias entre sensores.
- **Redundancia y Seguridad:**
  - Incorporar mecanismos de redundancia en la adquisición de datos y la comunicación, así como pruebas de robustez en escenarios de fallo, para aumentar la fiabilidad del sistema en situaciones críticas.


## Referencias
[1] H. Njoroge, Arquitectura Avanzada de Organización de Computadoras, African Virtual University, LibreTexts Español. [En línea]. Disponible en: https://espanol.libretexts.org/Vocacional/Vocacional/Aplicaciones_informaticas_y_tecnologia_de_la_informacion/Hardware_de_Tecnologia_de_la_Informacion/Arquitectura_Avanzada_de_Organizaci%C3%B3n_de_Computadoras_(Njoroge)/04%3A_Estrategias_y_E/S_de_interfaz/4.02%3A_Mecanismos_de_interrupci%C3%B3n-_reconocimiento_de_vector%2C_y_prioridad_de_interrupci%C3%B3n. [Accedido: 24-mar-2025].

[2] FreeRTOS, "FreeRTOS Documentation Overview," FreeRTOS.org. [En línea]. Disponible en: https://www.freertos.org/Documentation/00-Overview. [Accedido: 24-mar-2025].

[3] ISO/IEC/IEEE, ISO/IEC/IEEE 29148:2011 - Systems and software engineering — Life cycle processes — Requirements engineering, ISO, Geneva, Switzerland, 2011.


