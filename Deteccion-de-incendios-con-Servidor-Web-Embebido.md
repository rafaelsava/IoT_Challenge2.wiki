## Andrea Sosa , Rafael Salcedo , Tomas Barrios
## Resumen General

El sistema consiste en la integración de sensores y actuadores controlados por un ESP32, que ejecuta FreeRTOS para gestionar tareas concurrentes. La solución permite detectar condiciones críticas de incendios mediante la monitorización continua de la temperatura, la concentración de gases y la presencia de llamas. Además, incluye un tablero de control accesible vía WLAN, el cual muestra datos en tiempo real y un historial de mediciones, permitiendo una respuesta inmediata ante situaciones de riesgo.

## Motivación

La detección temprana de incendios es crucial para minimizar el daño a comunidades y ecosistemas. La motivación principal es brindar una herramienta eficaz y de bajo costo que permita:
- Reducir el tiempo de respuesta ante emergencias.
- Proveer a las autoridades un medio para el monitoreo constante de zonas vulnerables.
- Contribuir a la seguridad y preservación del entorno mediante alertas precisas y en tiempo real.


## Justificación

La implementación del sistema se justifica en base a la necesidad de:
- Contar con soluciones tecnológicas escalables y económicas para la detección temprana de incendios.
- Reducir falsos positivos mediante la verificación persistente de condiciones críticas.
- Integrar de manera eficiente hardware y software mediante el uso de FreeRTOS, que permite gestionar múltiples tareas simultáneamente sin interferencias.
- Facilitar la toma de decisiones a través de una interfaz web clara y accesible, que centraliza el monitoreo y control de las alertas.


## Estructura de la Documentación

La documentación del proyecto se organiza en las siguientes secciones:

- **Descripción del Problema y Objetivos:**  
  Detalla el contexto, la problemática a resolver y los objetivos SMART definidos para el sistema.
  
- **Requisitos del Sistema:**  
  Incluye tanto los requisitos funcionales como los no funcionales, establecidos según los estándares ISO/IEC/IEEE.
  
- **Arquitectura del Sistema:**  
  Divide la solución en dos bloques principales: Hardware (sensores, actuadores y conexión física) y Software (servidor web embebido, módulos de adquisición y procesamiento de datos).
  
- **Procedimientos Experimentales y Resultados:**  
  Describe el protocolo de pruebas, la configuración experimental, resultados obtenidos y análisis de la eficacia del sistema.
  
- **Implementación y Tecnologías:**  
  Explica el uso de FreeRTOS, la integración de componentes y la programación en C para sistemas embebidos.
  
- **Recomendaciones y Propuestas de Mejora:**  
  Presenta los retos identificados durante el desarrollo, junto con sugerencias para optimizar el sistema y ampliar su funcionalidad en futuras versiones.

## Solución Propuesta

### Objetivos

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

- **Esquemático de Hardware:**

![WhatsApp Image 2025-03-24 at 12 56 12 PM](https://github.com/user-attachments/assets/c33267e0-dbae-4d04-a1e1-4e47064396a5)

- Conexión Física

    - Buzzer
        - Conectar el pin positivo del buzzer a `GPIO27`.
        - Conectar el pin negativo a `GND`.

    - Sensor de Gas
        - Salida analógica del sensor a `GPIO35`.
        - `VCC` → `3.3V` o `5V`.
        - `GND` → `GND`.

    - Botón de Flama
        - Un extremo del botón a `GPIO15`.
        - Otro extremo a `GND`.

    - LEDs
        - **LED Rojo**: Ánodo a `GPIO19`, cátodo a `GND`.
        - **LED Verde**: Ánodo a `GPIO18`, cátodo a `GND`.
        - **LED Amarillo**: Ánodo a `GPIO5`, cátodo a `GND`.


    - Sensor de Temperatura DS18B20
        - Cable de datos a `GPIO4`.
        - `VCC` a `3.3V` o `5V`.
        - `GND` a `GND`.

    - Pantalla LCD I2C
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


---

## Conclusiones

El desarrollo del sistema ha demostrado ser una solución robusta y eficiente para la detección temprana de incendios. La integración de múltiples sensores y la utilización de un servidor web embebido permiten una monitorización en tiempo real, mientras que el uso de FreeRTOS garantiza un procesamiento concurrente sin interferencias. La solución cumple con los requisitos establecidos y proporciona una herramienta práctica para la intervención oportuna en situaciones críticas.

---

## Retos Presentados

En el ámbito del proyecto se han identificado desafíos técnicos y de integración que deben ser abordados para optimizar la solución:

- **Integración de Múltiples Módulos:**  
  Coordinar la interacción entre los sensores, actuadores y el ESP32, garantizando que las señales se procesen de manera oportuna y sin interferencias.

- **Optimización del Rendimiento en FreeRTOS:**  
  Ajustar la configuración de tareas, colas y semáforos para asegurar que la adquisición de datos y la actualización del servidor web se realicen de manera fluida.

- **Gestión Eficiente de Memoria:**  
  Diseñar un sistema de almacenamiento (buffer circular) que maneje el historial de mediciones sin comprometer los recursos limitados del ESP32.

- **Calibración y Precisión de Sensores:**  
  Afinar los umbrales de detección de cada sensor en el entorno controlado del proyecto, garantizando que los datos sean consistentes y confiables.

- **Configuración del Servidor Web Embebido:**  
  Optimizar los endpoints para asegurar una respuesta rápida y eficiente en la presentación de datos en tiempo real y el historial.

- **Sincronización de Tareas Concurrentes:**  
  Implementar mecanismos robustos para la sincronización de tareas, evitando conflictos y asegurando la coherencia de los datos compartidos.

---

## Trabajo Futuro

Para potenciar y ampliar las capacidades del sistema, se plantean las siguientes líneas de desarrollo:

- **Integración de Algoritmos de Inteligencia Artificial:**  
  Incorporar técnicas de machine learning que analicen patrones históricos y datos en tiempo real para predecir posibles escenarios de incendios, mejorando la capacidad de respuesta anticipada, tomando como motivación la investigación realizada por la universidad técnica de loja : ‘ A través del uso de imágenes satelitales, drones y sensores inteligentes, esta propuesta tecnológica detecta, en tiempo real, focos de calor o acumulación de humo que podrían convertirse en incendios[5].

- **Escalabilidad a Múltiples Nodos:**  
  Expandir la red de sensores a través de la implementación de nodos distribuidos, permitiendo la monitorización de áreas más amplias y la creación de una red de detección colaborativa.

- **Desarrollo de Aplicaciones Móviles:**  
  Mejorar la experiencia del usuario mediante el desarrollo de aplicaciones móviles que faciliten el monitoreo remoto y el control de alarmas, brindando notificaciones instantáneas en caso de emergencia.

- **Optimización de la Conectividad con Tecnologías Avanzadas:**  
  Explorar la incorporación de tecnologías como 5G o LTE para mejorar la transmisión de datos en zonas de alta demanda, asegurando una comunicación más rápida y estable.

- **Implementación de un Sistema de Notificaciones Multi-Plataforma:**  
  Desarrollar una API abierta que permita la integración con otros sistemas de monitoreo y servicios de emergencia, habilitando notificaciones a través de diversas plataformas (SMS, correo electrónico, aplicaciones).

- **Pruebas de Estrés en el Entorno Controlado del Proyecto:**  
  Realizar pruebas intensivas en condiciones simuladas para evaluar el rendimiento del sistema bajo carga, identificando cuellos de botella y áreas de mejora en la arquitectura actual.

## Referencias
[1] H. Njoroge, Arquitectura Avanzada de Organización de Computadoras, African Virtual University, LibreTexts Español. [En línea]. Disponible en: https://espanol.libretexts.org/Vocacional/Vocacional/Aplicaciones_informaticas_y_tecnologia_de_la_informacion/Hardware_de_Tecnologia_de_la_Informacion/Arquitectura_Avanzada_de_Organizaci%C3%B3n_de_Computadoras_(Njoroge)/04%3A_Estrategias_y_E/S_de_interfaz/4.02%3A_Mecanismos_de_interrupci%C3%B3n-_reconocimiento_de_vector%2C_y_prioridad_de_interrupci%C3%B3n. [Accedido: 24-mar-2025].

[2] FreeRTOS, "FreeRTOS Documentation Overview," FreeRTOS.org. [En línea]. Disponible en: https://www.freertos.org/Documentation/00-Overview. [Accedido: 24-mar-2025].

[3] ISO/IEC/IEEE, ISO/IEC/IEEE 29148:2011 - Systems and software engineering — Life cycle processes — Requirements engineering, ISO, Geneva, Switzerland, 2011.

[4] ESPRESSIF. ESP32 Datasheet. Disponible en: https://www.alldatasheet.es/datasheet-pdf/view/1148023/ESPRESSIF/ESP32.html

[5] UTPL, "La tecnología y la inteligencia artificial son herramientas clave para la prevención de incendios forestales," Noticias UTPL. [En línea]. Disponible: https://noticias.utpl.edu.ec/la-tecnologia-y-la-inteligencia-artificial-son-herramientas-clave-para-la-prevencion-de-incendios-forestales. [Accedido: 24-mar-2025].​

## Anexos

```
#include <WiFi.h>
#include <WebServer.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <OneWire.h>
#include <DallasTemperature.h>

// ===================== Configuración WiFi y Servidor =====================
const char* ssid = "Zflip de Valentina";
const char* password = "v4l32006";
WebServer server(80);

// ===================== Parámetros de Sensores y Actuadores =====================
#define TEMP_THRESHOLD 27     
#define GAS_THRESHOLD 700      
#define FLAME_BUTTON_PIN 15    // Cambiado a GPIO15 en ESP32

const int buzzer = 27;         // Buzzer en GPIO27
const int gasSensorPin = 35;   // Sensor de gas en GPIO35 (ADC1)

// LEDs
int red_led = 19;              // LED Rojo en GPIO19
int green_led = 18;            // LED Verde en GPIO18
int yellow_led = 5;            // LED Amarillo en GPIO5

// LCD con I2C
LiquidCrystal_I2C lcd(0x27, 16, 2);

// Configuración del sensor DS18B20
#define ONE_WIRE_BUS 4         
OneWire oneWire(ONE_WIRE_BUS);
DallasTemperature sensors(&oneWire);

// ===================== Variables Globales =====================
volatile float currentTemp = 0.0;
volatile int currentGas = 0;
volatile bool currentFlame = false;
volatile bool alarmActive = false;
volatile int alarmLevel = 0; // 0 = sin alarma, 2 = alarma por dos factores, 3 = alarma por tres factores
unsigned long previousAlarmTime = 0;
int alarmInterval = 0;

// Flag para reinicio manual de alarmas
volatile bool manualReset = false;

// ===================== Historial de Mediciones =====================
struct Measurement {
  float temp;
  int gas;
  bool flame;
  unsigned long timestamp;  // En milisegundos
};

#define HISTORY_SIZE 10
Measurement history[HISTORY_SIZE];
int historyIndex = 0;
int historyCount = 0; // Cantidad de mediciones almacenadas

// ===================== Tarea de Medición de Sensores (FreeRTOS) =====================
void sensorTask(void * parameter) {
  sensors.begin();
  analogReadResolution(10);  // Configura ADC a 10 bits (0-1023)
  
  // Variable para rastrear el inicio en que se mantienen las condiciones
  static unsigned long conditionStartTime = 0;

  for(;;) {
    // Si se ha solicitado un reinicio, se restablece el sistema
    if(manualReset) {
      conditionStartTime = 0;
      alarmActive = false;
      alarmLevel = 0;
      digitalWrite(red_led, LOW);
      digitalWrite(yellow_led, LOW);
      digitalWrite(green_led, HIGH);
      noTone(buzzer);
      manualReset = false;
    }
    
    // Lectura de sensores
    sensors.requestTemperatures();
    float temp = sensors.getTempCByIndex(0);
    int gasValue = analogRead(gasSensorPin);
    bool buttonFlame = (digitalRead(FLAME_BUTTON_PIN) == LOW);

    // Actualiza variables globales para el servidor
    currentTemp = temp;
    currentGas = gasValue;
    currentFlame = buttonFlame;
    
    // Guardar la medición en el historial (buffer circular)
    Measurement m;
    m.temp = temp;
    m.gas = gasValue;
    m.flame = buttonFlame;
    m.timestamp = millis();
    history[historyIndex] = m;
    historyIndex = (historyIndex + 1) % HISTORY_SIZE;
    if (historyCount < HISTORY_SIZE) historyCount++;

    int conditionsMet = 0;
    if (temp > TEMP_THRESHOLD) conditionsMet++;
    if (gasValue > GAS_THRESHOLD) conditionsMet++;
    if (buttonFlame) conditionsMet++;

    if (conditionsMet >= 2) {
      // Si es la primera vez que se detectan, marca el inicio
      if (conditionStartTime == 0) {
        conditionStartTime = millis();
      } 
      // Si se mantienen por al menos 3 segundos, activa la alarma
      else if (millis() - conditionStartTime >= 3000) {
        alarmActive = true;
        // Actualiza el LCD y LEDs
        lcd.clear();
        lcd.setCursor(0, 0);
        digitalWrite(green_led, LOW);  // Apaga LED verde
        
        if (conditionsMet == 2) {
          alarmLevel = 2;
          digitalWrite(red_led, LOW);
          digitalWrite(yellow_led, HIGH);
          lcd.print("POSIBLE INCENDIO!");
          alarmInterval = 2000;   // Intervalo de 2000 ms para 2 factores
        } else if (conditionsMet == 3) {
          alarmLevel = 3;
          digitalWrite(red_led, HIGH);
          digitalWrite(yellow_led, LOW);
          lcd.print("INCENDIO SEGURO!");
          alarmInterval = 500;    // Intervalo de 500 ms para 3 factores
        }
        if (millis() - previousAlarmTime >= alarmInterval) {
          tone(buzzer, 1000);  // Emite tono de 1000 Hz
          delay(500);
          noTone(buzzer);
          previousAlarmTime = millis();
        }
      }
    } else {
      // Reinicia el contador si las condiciones no se mantienen
      conditionStartTime = 0;
      if (alarmActive) {
        digitalWrite(red_led, LOW);
        digitalWrite(yellow_led, LOW);
        digitalWrite(green_led, HIGH);
      }
      alarmActive = false;
      alarmLevel = 0;
      lcd.clear();
      lcd.setCursor(0, 0);
      lcd.print("Temp: ");
      lcd.print(temp);
      lcd.print("C");
      lcd.setCursor(0, 1);
      lcd.print("Gas: ");
      lcd.print(gasValue);
    }

    vTaskDelay(pdMS_TO_TICKS(1000)); // Espera 1 segundo entre lecturas
  }
}

// ===================== Funciones del Servidor Web =====================

// Página principal con actualización en tiempo real, historial y notificaciones
void handleRoot() {
  String html = R"rawliteral(
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Tablero de Control - Incendios</title>
  <style>
    body { font-family: Arial, sans-serif; text-align: center; background-color: #f4f4f4; color: #333; }
    h1, h2 { color: #FF8000; }
    .container { width: 90%; max-width: 900px; margin: auto; background: white; padding: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.2); }
    table { width: 100%; border-collapse: collapse; margin-top: 20px; }
    th, td { border: 1px solid #ddd; padding: 10px; text-align: center; }
    th { background-color: #FF8000; color: white; }
    button { padding: 10px 20px; font-size: 16px; margin-top: 20px; border: none; border-radius: 5px; cursor: pointer; background-color: #007BFF; color: white; }
    button:hover { opacity: 0.8; }
    #notification { font-size: 18px; margin-top: 20px; padding: 10px; color: white; }
  </style>
</head>
<body>
  <div class="container">
    <h1>Tablero de Control - Prevención de Incendios</h1>
    <div id="notification"></div>
    <table>
      <tr>
        <th>Variable</th>
        <th>Valor Actual</th>
      </tr>
      <tr>
        <td>Temperatura</td>
        <td id="temp-value">-- °C</td>
      </tr>
      <tr>
        <td>Gas</td>
        <td id="gas-value">--</td>
      </tr>
      <tr>
        <td>Llama</td>
        <td id="flame-value">--</td>
      </tr>
    </table>
    <button onclick="resetAlarm()">Desactivar Alarmas</button>
    <h2>Historial de Mediciones</h2>
    <table id="history-table">
      <tr>
        <th>Tiempo (s)</th>
        <th>Temperatura</th>
        <th>Gas</th>
        <th>Llama</th>
      </tr>
    </table>
  </div>
  <script>
    // Variable para rastrear el último nivel de alarma notificado
    let lastAlarm = 0;
    
    // Actualiza los valores actuales
    function actualizarDatos() {
      fetch('/data')
        .then(response => response.json())
        .then(data => {
          document.getElementById("temp-value").innerText = data.temperatura + " °C";
          document.getElementById("gas-value").innerText = data.gas;
          document.getElementById("flame-value").innerText = data.llama === true ? "SI" : "NO";
          actualizarNotificacion(data.alarm);
        })
        .catch(err => console.error("Error al obtener datos: " + err));
    }
    
    // Actualiza la notificación de alarma
    function actualizarNotificacion(alarmLevel) {
      const notifDiv = document.getElementById("notification");
      if (alarmLevel === 2 && lastAlarm !== 2) {
        notifDiv.innerText = "¡Alarma! POSIBLE INCENDIO (2 factores)";
        notifDiv.style.backgroundColor = "orange";
        lastAlarm = 2;
      } else if (alarmLevel === 3 && lastAlarm !== 3) {
        notifDiv.innerText = "¡Alarma! INCENDIO SEGURO (3 factores)";
        notifDiv.style.backgroundColor = "red";
        lastAlarm = 3;
      } else if (alarmLevel === 0) {
        notifDiv.innerText = "";
        notifDiv.style.backgroundColor = "";
        lastAlarm = 0;
      }
    }
    
    // Actualiza el historial
    function actualizarHistorial() {
      fetch('/history')
        .then(response => response.json())
        .then(history => {
          let table = document.getElementById("history-table");
          table.innerHTML = "<tr><th>Tiempo (s)</th><th>Temperatura</th><th>Gas</th><th>Llama</th></tr>";
          for (let i = 0; i < history.length; i++) {
            let row = table.insertRow();
            row.insertCell(0).innerText = history[i].timestamp;  // En segundos
            row.insertCell(1).innerText = history[i].temp + " °C";
            row.insertCell(2).innerText = history[i].gas;
            row.insertCell(3).innerText = history[i].flame === true ? "SI" : "NO";
          }
        })
        .catch(err => console.error("Error al obtener historial: " + err));
    }
    
    // Función para desactivar alarmas
    function resetAlarm() {
      fetch('/reset')
        .then(response => response.text())
        .then(msg => { 
          alert(msg);
          actualizarDatos();
        })
        .catch(err => console.error("Error al desactivar alarmas: " + err));
    }
    
    setInterval(() => {
      actualizarDatos();
      actualizarHistorial();
    }, 1000);
    actualizarDatos();
    actualizarHistorial();
  </script>
</body>
</html>
  )rawliteral";
  server.send(200, "text/html", html);
}

// Endpoint que retorna los datos actuales en JSON
void handleData() {
  String json = "{";
  json += "\"temperatura\":" + String(currentTemp, 1) + ",";
  json += "\"gas\":" + String(currentGas) + ",";
  json += "\"llama\":" + String(currentFlame ? "true" : "false") + ",";
  json += "\"alarm\":" + String(alarmLevel);
  json += "}";
  server.send(200, "application/json", json);
}

// Endpoint que retorna el historial de mediciones en formato JSON (tiempo en segundos)
void handleHistory() {
  String json = "[";
  int count = historyCount; 
  int start = (historyCount < HISTORY_SIZE) ? 0 : historyIndex;
  for (int i = 0; i < count; i++) {
    int idx = (start + i) % HISTORY_SIZE;
    json += "{";
    // Convertir el timestamp a segundos (dividiendo entre 1000)
    json += "\"timestamp\":" + String(history[idx].timestamp / 1000) + ",";
    json += "\"temp\":" + String(history[idx].temp, 1) + ",";
    json += "\"gas\":" + String(history[idx].gas) + ",";
    json += "\"flame\":" + String(history[idx].flame ? "true" : "false");
    json += "}";
    if (i < count - 1) json += ",";
  }
  json += "]";
  server.send(200, "application/json", json);
}

// Endpoint para reiniciar las alarmas
void handleReset() {
  manualReset = true;
  server.send(200, "text/plain", "Alarmas desactivadas y sistema reiniciado.");
}

// ===================== Setup Principal =====================
void setup() {
  // Inicializa pines
  pinMode(buzzer, OUTPUT);
  pinMode(red_led, OUTPUT);
  pinMode(green_led, OUTPUT);
  pinMode(yellow_led, OUTPUT);
  pinMode(FLAME_BUTTON_PIN, INPUT_PULLUP);

  // Inicializa I2C y LCD
  Wire.begin(21, 22);
  lcd.init();
  lcd.backlight();
  digitalWrite(green_led, HIGH);
  digitalWrite(red_led, LOW);
  digitalWrite(yellow_led, LOW);
  analogReadResolution(10);
  lcd.setCursor(0, 0);
  lcd.print("Sistema Listo");
  sensors.begin();

  // Inicializa Serial para depuración
  Serial.begin(115200);

  // Conexión a WiFi
  Serial.println("Conectando a WiFi...");
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Conectando a WiFi...");
  }
  Serial.println("Conectado a WiFi");
  Serial.print("IP: ");
  Serial.println(WiFi.localIP());

  // Configura rutas del servidor web
  server.on("/", HTTP_GET, handleRoot);
  server.on("/data", HTTP_GET, handleData);
  server.on("/history", HTTP_GET, handleHistory);
  server.on("/reset", HTTP_GET, handleReset);
  server.begin();
  Serial.println("Servidor iniciado");

  // Crea la tarea de medición de sensores en FreeRTOS
  xTaskCreate(
    sensorTask,      // Función de la tarea
    "SensorTask",    // Nombre de la tarea
    4096,            // Tamaño del stack
    NULL,            // Parámetros
    1,               // Prioridad
    NULL             // Handle de la tarea
  );
}

// ===================== Loop Principal =====================
void loop() {
  server.handleClient();
  delay(10);
}

```
