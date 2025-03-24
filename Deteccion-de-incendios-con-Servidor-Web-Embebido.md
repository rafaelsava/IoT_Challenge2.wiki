### Resumen general
 **motivación:**
 
**Justificacion:**
 
**estructura documentación:**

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

Los siguientes requisitos fueron definidos usando el estándar ISO/IEC/IEEE 29148:2011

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
Las siguientes restricciones fueron definidas haciendo uso del estándar ISO/IEC/IEEE 29148:2011

####  Restricciones Técnicas
- **Plataforma:** Utilización del ESP32, que integra conectividad WiFi y permite la ejecución de tareas concurrentes mediante FreeRTOS.
- **Sensores:**  
  - **DS18B20:** Medición de temperatura con umbral ajustado a 27°C (debido a que la temperatura ambiente en laboratorio es de 24°C).  
  - **MQ-2:** Para la detección de gases inflamables y humo.  
  - **Sensor de Llama:** Para la detección de llamas o simulación mediante un botón.
- **Detección Persistente:** La alarma se activa únicamente si el incremento en al menos dos factores se mantiene durante 3 segundos, evitando falsos positivos por picos momentáneos.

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
- **ESP32:**  
  - Núcleo central con conectividad WiFi y capacidad de ejecutar FreeRTOS.
- **Sensores:**  
  - **DS18B20:** Mide la temperatura. El umbral se ha ajustado a 27°C para adaptarse a las condiciones del laboratorio (temperatura ambiente de ~24°C).  
  - **MQ-2:** Detecta gases inflamables y humo. El umbral se ajusto a 700 ppm, para, de igual forma, adaptarse a las condiciones normales del laboratorio al rededor de 500 a 600 ppm.
  - **Sensor de Llama:** Detecta la presencia de llamas. 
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
- **Seguridad y Confiabilidad:**  
  - Uso de mecanismos de sincronización (colas, semáforos) para gestionar variables compartidas entre tareas.

####  Diagramas 
- **Diagrama de Actividades:**  


![activi](https://github.com/user-attachments/assets/5aaad342-9a0b-4c44-a37d-b492922ec53e)

Este diagrama de actividades representa el flujo de funcionamiento del sistema IoT para la detección de incendios, dividido en tres secciones principales:

- **Sistema**
   - Inicia el sistema y se conecta a la red WiFi.
   - Inicia el servidor web y configura los periféricos.
   - Lanza la tarea de sensores utilizando FreeRTOS.

- **Sensado**
   - Lee los valores de temperatura, gas y llama.
   - Guarda los datos en el historial.
   - Evalúa las condiciones de alarma.
   - Si se detecta una condición de alarma, activa las alarmas.
   - Repite el ciclo de sensado continuamente.

- **Servidor Web**
   - Atiende solicitudes HTTP entrantes.
   - Si la solicitud es de datos, responde con datos en formato JSON.
   - Si se solicita el historial, envía los datos históricos almacenados.
   - Si se recibe una solicitud de reseteo de alarmas, desactiva las alarmas.

Este diagrama muestra cómo los procesos del sistema interactúan entre sí para garantizar la monitorización en tiempo real y la respuesta ante incendios.


#### Esquemático de Hardware
- Representa la interconexión física entre el ESP32, los sensores (DS18B20, MQ-2, sensor de llama) y los actuadores (LEDs, buzzer, LCD I2C).  
- Se especifican los pines utilizados, conexiones de alimentación y protocolos (OneWire para DS18B20, I2C para LCD).

*(Espacio reservado para el esquemático de interconexión.)*


### Implementación de FreeRTOS vs. ISR

#### Justificación del Uso de FreeRTOS
- **Limitaciones de los ISR:**  
  - Los ISR tienen limitaciones en el procesamiento y en la ejecución de tareas complejas, lo que puede causar bloqueos o interferencias si se utilizan para múltiples lecturas o para procesar grandes volúmenes de datos.
- **Ventajas de FreeRTOS en este Caso:**  
  - Permite la creación de tareas concurrentes que se ejecutan en hilos separados, lo que es esencial para:
    - **Adquisición de Datos:** Una tarea dedicada (por ejemplo, `sensorTask`) se encarga de leer los sensores cada 1 segundo sin interrumpir la ejecución de otras funciones.
    - **Actualización del Servidor Web:** El servidor web puede seguir respondiendo a las peticiones de los usuarios sin retrasos causados por la lectura de sensores.
  - FreeRTOS proporciona mecanismos de sincronización (colas, semáforos) que garantizan el acceso seguro a variables compartidas, lo que es crítico en un sistema donde la consistencia y la integridad de los datos son fundamentales.
  - La implementación con FreeRTOS mejora la escalabilidad y robustez del sistema, permitiendo añadir nuevas tareas en el futuro sin afectar el rendimiento global.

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


### Estándares de Ingeniería y Criterios de Diseño Utilizados

#### Estándares Aplicados
- **ISO/IEC/IEEE 29148:2011:**  
  - Utilizado para la definición de requisitos del sistema, tanto funcionales como no funcionales, y para establecer las restricciones de diseño.
- **IEEE 802.11:**  
  - Asegura la compatibilidad e interoperabilidad en la comunicación WiFi.
- **ISO 9241-210:**  
  - Aplica directrices de ergonomía e interacción humano-computadora en el diseño del tablero de control web.
- **Buenas Prácticas en Ingeniería de Software y Programación:**  
  - Uso de patrones de diseño, modularidad y optimización en C para sistemas embebidos.

#### Criterios de Diseño
- **Modularidad:**  
  - Separar claramente las funciones en módulos independientes (adquisición, procesamiento, interfaz web).
- **Eficiencia y Confiabilidad:**  
  - Uso de FreeRTOS para minimizar los tiempos de respuesta y evitar bloqueos en la ejecución del servidor web.
- **Escalabilidad:**  
  - Diseño que permita ampliar la red de sensores y agregar nuevas funcionalidades sin reestructuración mayor.
- **Seguridad:**  
  - Implementación de mecanismos de control y sincronización para evitar errores en la detección y en la comunicación de alertas.

