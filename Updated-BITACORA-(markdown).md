
* **09/10 al 11/10 - Primer informe de avance y pruebas parciales**

  * Se preparó el informe de octubre y su video. Se documentó una ruta experimental con MPU6050, magnetómetro externo, filtro complementario en ESP32 y visualización por USB serie.

  * Se registró una adquisición de 1500 muestras en 29,926 segundos, con frecuencia media informada de 50,090 Hz y sin errores I²C, antes de incorporar el magnetómetro. Se calcularon medias y dispersiones en reposo para estimar sesgos iniciales. Esta medición correspondió a esa prueba de adquisición; no acreditó la frecuencia posterior del sistema por Wi-Fi.

  * Se desarrolló una prueba independiente del DMP del MPU6050 con I2Cdevlib/MotionApps20, extracción de cuaterniones de la FIFO y salida de orientación. Su comportamiento se comprobó cualitativamente; faltaban mediciones de estabilidad y deriva.

  * Surgió una duda sobre el coeficiente del filtro complementario. Se aclaró que `α = 0,98` era un valor inicial elegido para implementar el algoritmo, no un óptimo obtenido experimentalmente. El magnetómetro todavía tenía pendiente la calibración.

* **24/10 al 25/10 - Hardware definitivo y reorganización**

  * El docente avaló continuar con MPU6050 y QMC5883L ante las dificultades con los módulos MPU9250. Se adoptó esta combinación para las siguientes etapas, conservando el magnetómetro como referencia para la estimación por software.

  * Se reorganizó el repositorio en firmware, web, experimentos y documentación. Se conservaron pruebas anteriores como antecedentes. La visualización incorporó dos manos 3D, conexión WebSocket o demo, gráficos y registro de ensayos.

  * La revisión detectó diferencias entre prototipos: una ruta enviaba por USB y la web esperaba WebSocket; también existían módulos referenciados pero faltantes. Se trabajó en la integración del DMP, el filtro complementario y el enlace inalámbrico. 

* **29/10 al 30/10 - Ejes, conexión y montaje compacto**

  * Se revisó la correspondencia entre el sensor y las manos virtuales. Se acordó la convención del modelo: Y hacia los dedos, Z saliendo del dorso y X transversal a la mano. Se corrigió la transformación visual y se agregaron etiquetas X, Y y Z visibles que acompañaran a cada mano.

  * Se detectó que la dirección inicial de la web no incluía el puerto correcto. Se corrigió al puerto 81, utilizado por el servidor WebSocket del ESP32. También se trabajó en la alineación entre magnetómetro e IMU; la correspondencia física requería comprobarse con giros controlados.

  * Fernanda informó que los ejes ya parecían acompañar al hardware, pero que las estimaciones DMP y software todavía se comportaban mal. Se preparó un checklist para separar adquisición, calibración, filtros y montaje pendientes.

  * Se compararon dos opciones de armado: placa perforada con zócalos y conexiones directas con soporte. Se aclaró cómo compartir SDA y SCL entre los sensores mediante sus direcciones I²C. Se informó funcionamiento con batería

---

### Noviembre

* **03/11 al 08/11 - Kalman, calibración y segundo informe**

  * Se incorporó Kalman al firmware y se habilitó su selección desde la interfaz. Se agregó la calibración magnética por mínimos y máximos durante 20 segundos, con cálculo de offsets y escalas. El informe de noviembre documentó la calibración automática de acelerómetro y giroscopio y la variante del complementario con corrección magnética de yaw.

  * Se documentaron la integración por Wi-Fi/WebSocket, los comandos y el cálculo de divergencia angular mediante cuaterniones. Se distinguió la divergencia entre dos estimaciones del error respecto de una orientación física conocida. El informe quedó versionado el 08/11.

  * El montaje sobre placa perforada estaba iniciado con zócalos para retirar los módulos. todavía faltaban las soldaduras y el montaje sobre el guante. Kalman seguía requiriendo ajustes; su incorporación no demostró una mejora cuantitativa de precisión.

  * El 08/11 se investigaron cortes de transmisión: la interfaz alternaba entre «esperando» y «recibiendo», y el monitor mostraba desconexiones. Se distinguió una pausa de muestras de un cierre del WebSocket. Se propuso registrar los mensajes y aislar variables, y se preparó una prueba serie independiente de sensores.


* **12/11 - Revisión de la web y refactorización local**

  * Se revisaron controles, gráficos, calibración, referencia, recepción de datos y legibilidad. Se identificaron instrucciones contradictorias de calibración, rótulos de filtro que podían diferir del recibido, validación insuficiente de paquetes y ensayos que podían continuar sin conexión.

  * Se explicó que la frecuencia mostrada cuenta muestras procesadas por el navegador durante el último segundo, no mide directamente el DMP.


* **25/11 al 26/11 - Integración del firmware modular**

  * Se versionó la separación del programa principal en módulos de sensores, filtros, calibración, comunicación, configuración y matemática. Se integraron modificaciones de ramas y se separaron las implementaciones de complementario y Kalman.

  * Durante esta integración se incorporaron cambios en el tratamiento de orientaciones y ángulos, reinicio de filtros y calibración. La calibración magnética pasó a guardarse en la memoria no volátil del ESP32. Se diferenciaron los botones para calibrar DMP/IMU y magnetómetro, y se reformatearon partes de la interfaz.

  * El complementario pasó a integrar directamente un cuaternión con realimentación proporcional e integral, en lugar de la combinación inicial de ángulos con alfa fijo. Esta estructura se conserva en el módulo vigente. Por eso, el valor alfa del informe de octubre no describe el complementario final.

---

### Diciembre

* **Entre noviembre y el 06/12 - Terminación del montaje físico**

  * Se completó el armado sobre placa perforada, con pines hembra que permiten retirar los módulos. La placa se cosió a una cinta elástica para sujetar el conjunto al dorso de la mano, reemplazando el guante previsto inicialmente. Se mantuvo el eje Y del MPU6050 orientado hacia los dedos.

  * Aunque se había probado la alimentación con batería LiPo, se eligió alimentar por USB durante la presentación para reducir variables adicionales. Esta fue una decisión de montaje y demostración; no demuestra que se haya medido una interferencia causada por la batería.

* **01/12 al 03/12 - Ajustes de filtros, calibración y diagnóstico**

  * Se actualizó Kalman separando predicción y corrección, convirtiendo velocidades del giroscopio a velocidades de Euler y condicionando correcciones según las mediciones disponibles. Se modificaron sus parámetros; faltan ensayos comparables para cuantificar el efecto.

  * Se corrigió la finalización de la calibración magnética: los nuevos offsets se calculan provisionalmente y solo reemplazan a los anteriores si el recorrido de los tres ejes es suficiente. Se elevó el umbral mínimo de radio a 300 cuentas. Así, una calibración rechazada conserva el conjunto anterior de ajustes.

  * Se agregó el nombre del filtro a la telemetría. La interfaz pasó a mostrar tres gráficos simultáneos de Roll, Pitch y Yaw y a aplicar una referencia de yaw, distinta de la referencia de pose completa de versiones anteriores.

  * El 03/12 se cambió la numeración para utilizar el contador de interrupciones del DMP y se transmitió `k`, el divisor de envío. La web utiliza ambos para estimar muestras faltantes sin contar la reducción intencional de frecuencia como pérdida. El indicador detecta huecos en la secuencia; no permite atribuirlos por sí solo a la red inalámbrica.

* **03/12 al 06/12 - Informe final y presentación visual**

  * Se documentó el entorno de trabajo con Arduino IDE 2.3.10, el paquete ESP32 de Espressif 3.3.12 y la selección ESP32 Dev Module. Se incorporaron fotografías del montaje colocado en la mano y del conjunto conectado por USB. Las versiones del entorno describen la preparación final, sin atribuirlas retrospectivamente a todas las pruebas anteriores.

  * El 06/12 se volvió a retirar OrbitControls sobre la versión actual de la simulación. Se conservó una cámara fija con adaptación del encuadre y se comprobó que las manos siguieran recibiendo orientación. Se aumentó el acercamiento de cámara, se recuperó altura para los gráficos.

  * En las comprobaciones de interfaz se detectó código que intenta actualizar valores numéricos cuyos elementos ya no están en el HTML. Esto puede interrumpir la actualización del panel de divergencia y queda pendiente de corrección.
