# Bitácora de Proyecto: Mano simulada con DMP

---

### Agosto

* **27/08 - Asignación y definición de alcances**
  * Primera reunión con el docente a cargo tras la asignación del proyecto.
  * Se establecieron los objetivos generales, los requerimientos funcionales y no funcionales, y los alcances de la propuesta de investigación.

* **28/08 al 02/09 - Investigación**
  * Revisión bibliográfica sobre el *gyro drift* basándonos en el artículo de referencia ([link](https://industrialmonitordirect.com/es/blogs/knowledgebase/mpu6050-gyro-drift-fix-dmp-kalman-filter-and-i2cdevlib-setup?srsltid=AfmBOop7fqvVelP-8bdRys)).
  * Estudio teórico sobre procesamiento de datos inerciales, funcionamiento del Digital Motion Processor (DMP) y métodos matemáticos para filtros de orientación (filtro complementario y filtro de Kalman).

---

### Septiembre

* **03/09 - Consulta técnica y cambio de hardware**
  * Reunión de seguimiento con el docente.
  * **Decisión técnica:** Se resolvió sustituir el sensor MPU6050 por el modelo MPU9250 para aprovechar su magnetómetro y obtener una referencia absoluta en el eje *yaw*, mejorando la corrección del *drift*.
  * Definición del cronograma de avances.

* **04/09 al 07/09 - Redacción del plan de proyecto**
  * Elaboración de la estructura del documento oficial.
  * Redacción de la introducción, objetivos, funcionalidad requerida y esquema gráfico general del sistema (hardware y software).

* **08/09 - Análisis de requerimientos de alimentación**
  * Consulta de *datasheets* del ESP32-WROOM-32 y del módulo MPU9250.
  * Documentación de los consumos de corriente (CPU, Wi-Fi a 1 Mbps, operación de sensores).
  * Definición de uso de capacitores de desacople (0,1 µF y 10 nF) sugeridos por el fabricante.

* **09/09 - Presupuesto y requerimientos de hardware**
  * Búsqueda de proveedores y cotización de componentes.
  * Confección de la tabla de requerimientos y costos referenciales (ESP32, GY-9250, guante, cables, etc.).

* **10/09 - Revisión del borrador con el docente**
  * Presentación del documento preliminar.
  * **Requerimientos pendientes identificados:**
    * Desarrollar el diagrama de flujo del software (ESP32 e Interfaz).
    * Diseñar un *mockup* de la interfaz gráfica.
    * Elaborar un diagrama de Gantt para el cronograma de tareas.

* **11/09 al 12/09 - Correcciones y material complementario**
  * Implementación de las correcciones solicitadas en el documento.
  * Elaboración del diagrama de flujo lógico y diagramas de bloques.
  * Armado de la presentación para la exposición del avance del proyecto.

* **13/09 - Entrega del plan de proyecto**

  * Entrega del plan de proyecto completo, incorporando las correcciones y los requerimientos solicitados durante las revisiones con el docente.
  * Presentación del avance del proyecto y de la propuesta de investigación.

* **26/09 al 29/09 - Implementación de comunicaciones**

  * Configuración del **Access Point (AP)** en el ESP32 para establecer la comunicación inalámbrica con la computadora.
  * Inicio de las pruebas de comunicación mediante **I2C**.
  * Realización de pruebas iniciales para verificar la configuración y el funcionamiento del protocolo I2C con un ESP32 configurado como slave.
  * Durante las pruebas se detectó un error **ESP_FAIL**.
  * Se dejó prevista la finalización de las pruebas de comunicación I2C una vez que se disponga del **MPU9250**.

### Octubre

* **01/10 - Adaptación de código y montaje físico**

  * Se modificó el código del proyecto para adaptarlo a la lógica del sensor físico (MPU9250), el cual ya se encuentra disponible para su uso.
  * Se montó el circuito correspondiente para establecer la conexión física entre el ESP32 y el sensor.
  * No fue posible realizar las pruebas de funcionamiento debido a un inconveniente técnico girar los pines de conexión, lo que impidió finalizar el montaje correcto del hardware.

* **08/10 - Intentos de comunicación con el MPU9250**

Se conectó el sensor de la siguiente manera:\
VCC a 3V3\
GND a GND\
SCL a D22 con pull up de 4,7k\
SDA a D21 con pull up de 4,7k\
AD0 a GND

No se logró recibir información del sensor. Se detectaron los siguientes problemas que pueden ser de ayuda en futuros diagnósticos:
  * Al conectar el pin NCS del sensor a 3V3 (en alto selecciona I2C, en bajo SPI), el ESP falla y la computadora deja de reconocer el puerto (tanto en Windows como en Linux)
  * Al conectar SCL o SDA a su respectivo pin D21/D22 este pasa a medir 0 automáticamente.

