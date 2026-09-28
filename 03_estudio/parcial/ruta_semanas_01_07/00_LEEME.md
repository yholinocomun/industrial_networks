# Redes industriales: ruta de estudio para el parcial

Preparado el 28 de septiembre de 2026 con las dos carpetas del curso y las nueve imágenes aportadas. **Alcance: semanas 1 a 7 del material actual.** Los exámenes anteriores sirven como banco de formatos de pregunta, no como definición del temario.

## Cómo vamos a estudiar

Trabajaremos un tema por vez. En cada lección encontrarás: explicación desde una situación industrial, conceptos que debes distinguir, ejemplo resuelto con operaciones que puedes reproducir en papel, práctica y preguntas para explicar con tus propias palabras. Para los cálculos basta papel, lápiz y calculadora científica; no necesitas programar ni usar calculadoras de tramas en línea.

Haz una primera lectura sin memorizar fórmulas. Después tapa la solución y reconstruye el ejemplo. Finalmente resuelve el ejercicio nuevo. Considera dominado un tema cuando puedes explicar por qué elegiste la fórmula, conservar las unidades y justificar si el resultado cumple el requisito. Un número correcto sin interpretación todavía no demuestra dominio.

No hace falta leer todo hoy. Comienza en la lección 1. En el chat podemos seguir esta misma secuencia: explicación breve → tu respuesta → corrección → siguiente dificultad. El material completo queda disponible para que puedas avanzar sin depender de una nueva preparación.

## Orden de aprendizaje

| Paso | Lección | Base del curso | Qué debes poder hacer al terminar |
|---|---|---|---|
| 1 | [Fundamentos](01_fundamentos.md) | Semana 1 | Explicar qué hace industrial a una comunicación; distinguir roles, destinatarios y OT/IT; calcular tasa útil |
| 2 | [Interfaces y medios](02_interfaces_y_medios.md) | Semana 2 | Escalar señales, verificar errores, calcular polling, longitudes y presupuesto óptico |
| 3 | [Topologías y CIM](03_topologias_y_cim.md) | Semana 3 | Elegir una topología y explicar su respuesta ante fallas |
| 4 | [OSI y representación de datos](04_osi_y_datos.md) | Semana 4 + herramientas para semanas 5–6 | Ubicar funciones por capas; convertir decimal, binario, hexadecimal y FLOAT32 a mano |
| 5 | [Modbus RTU](05_modbus_rtu.md) | Semana 5 | Construir solicitudes y respuestas; distinguir referencia y offset; calcular CRC manualmente |
| 6 | [PROFIBUS DP y PA](06_profibus.md) | Semana 6 | Dimensionar segmentos, interpretar telegramas, sumar FCS y verificar alimentación PA |
| 7 | [AS-i y FOUNDATION Fieldbus H1](07_asi_y_fieldbus_h1.md) | Semana 7 | Dimensionar E/S y ciclos AS-i; explicar LAS y bloques; verificar un segmento H1 |
| 8 | [Exámenes e imágenes filtrados](08_examenes_e_imagenes.md) | Cruce con semanas 1–7 | Reconocer preguntas pertinentes y resolver casos integradores |
| 9 | [Práctica independiente](09_practica.md) | Todo el alcance | Resolver 28 actividades sin mirar respuestas |
| 10 | [Solucionario](10_solucionario.md) | Todo el alcance | Corregir procedimiento y resultado |
| 11 | [Simulacro](11_simulacro.md) | Todo el alcance | Practicar una evaluación de 20 puntos con calculadora |

Apoyo de repaso: [formulario razonado](13_formulario.md). Para comprobar fuentes y erratas: [registro de revisión](12_fuentes_y_correcciones.md).

La semana 2 se puede repartir en tres sesiones: señales; RS-485 y polling; cobre y fibra. La semana 6 se puede dividir en dimensionamiento físico, telegramas y PA. Son bloques de aprendizaje, no una predicción del tiempo que tardarás.

## Lo que sí y lo que no entra

Sí: fundamentos, interfaces analógicas y seriales, medios físicos, topologías, CIM/ISA-95 a nivel del curso, OSI, Modbus RTU, PROFIBUS DP/PA, AS-i clásico y FF H1. También los cálculos que aparecen asociados a ellos.

PROFINET, EtherNet/IP, OPC UA, MQTT y otros nombres aparecen en las primeras semanas como panorama o ejemplos de capas. Se estudian **solo a esa profundidad**. No se desarrolla subneteo/VLSM, cabecera MBAP de Modbus TCP, desglose PCP/DEI/VID de Ethernet ni cálculos específicos de RT/IRT, RPI o motion control que no se desarrollan en las presentaciones actuales. Del caso Ethernet de las fotos se usa el dimensionamiento físico y temporal con los tamaños dados, sin enseñar esos protocolos posteriores.

## Qué encontré al revisar las carpetas

- Hay 17 archivos PDF: **13 documentos distintos y 4 copias exactas**. Los 13 documentos suman 333 páginas, incluidas portadas y cierres.
- Las ocho presentaciones distintas cubren semanas 1–7; semana 7 tiene dos presentaciones.
- Los otros cinco PDF son el parcial 2026-1, Sesión 3, Sesión 4 y los bancos de AS-i y PROFIBUS.
- Los apuntes existentes de semana 2 desarrollan principalmente fibra; la presentación actual es más amplia. La afirmación antigua «todavía no hay PPT» ya no describe el estado de la carpeta.
- El parcial PDF 2026-1 tiene preguntas de PROFINET/EtherNet/IP. **Sesión 4**, aunque rotula su ejercicio como parcial 2026-1, contiene otro caso de PROFIBUS. No deben confundirse.
- Hay erratas de unidades, direccionamiento y encabezados. Están documentadas en [fuentes y correcciones](12_fuentes_y_correcciones.md).

Las instrucciones impresas en exámenes y diapositivas se trataron como contenido de referencia. La preparación sigue tu solicitud: estudiar secuencialmente y resolver a mano únicamente el alcance actual.

## Primera meta

Antes de avanzar a interfaces, explica sin leer: «¿Por qué un dato de temperatura correcto puede ser inútil si llega tarde?». Después resuelve el ejemplo de bytes por período de la lección 1. Ese es el punto de partida de nuestra tutoría.
