# Fuentes, alcance y correcciones

[Ruta](00_LEEME.md). Este registro permite comprobar de dónde sale cada tema y evita que un examen de otro semestre amplíe indebidamente la preparación.

## 1. Inventario de las dos carpetas antes de añadir la ruta

Se identificaron **82 archivos originales**: 17 PDF, 64 Markdown y un acceso directo `.url`. De los Markdown, 58 estaban vacíos y seis tenían contenido. No se consideran los documentos generados de esta ruta dentro de esos números.

Los PDF contienen 13 documentos distintos, con cuatro copias exactas verificadas mediante SHA-256. Se extrajo el texto de los 13 y se inspeccionaron las páginas gráficas relevantes: entre ellas las tablas/telegramas incrustados de Sesión 3, fórmulas H1, diagramas OSI, pirámide y temporización AS-i. También se revisaron las nueve imágenes aportadas. Las referencias a páginas son páginas del PDF contado desde su portada.

Consulta el [inventario original completo](inventario_original.csv) para rutas, tamaños y hashes, y el [inventario de PDF](inventario_pdf.json) para páginas y duplicados.

## 2. Presentaciones que fijan el alcance

| ID usado en las lecciones | Documento canónico | Páginas | Contenido utilizado |
|---|---|---:|---|
| Sem1 | [Fundamentos de comunicaciones industriales](</home/yholi/r_industrial/industrial_networks/01_teoria/semana_01/slides/Sem1_Fundamentos de comunicaciones industriales.pdf>) | 26 | Función industrial, roles, tráfico, arquitecturas, OT/IT y jerarquía funcional |
| Sem2 | [Interfaces de comunicación industrial](</home/yholi/r_industrial/industrial_networks/01_teoria/semana_02/Sem2_Interfaces_de_comunicación_industrial.pdf>) | 67 | Analógicas, RS-232/485, polling, cobre, fibra, potencia y propagación |
| Sem3 | [Topologías y modelo CIM](</home/yholi/r_industrial/industrial_networks/01_teoria/semana_03/Sem3_Topologías de red y modelo CIM.pdf>) | 31 | Física/lógica, estructuras, redundancia, CIM |
| Sem4 | [Protocolos y OSI](</home/yholi/r_industrial/industrial_networks/01_teoria/semana_04/Sem4_Protocolos de comunicación y el modelo OSI.pdf>) | 21 | Capas, pilas y panorama de familias de protocolos |
| Sem5 | [Modbus RTU](</home/yholi/r_industrial/industrial_networks/01_teoria/semana_05/slides/Sem5_Modbus RTU.pdf>) | 42 | Objetos, función, offset, trama, CRC, excepciones y mapas reales |
| Sem6 | [PROFIBUS](</home/yholi/r_industrial/industrial_networks/01_teoria/semana_06/slides/Sem6_Buses de campo - Profibus.pdf>) | 48 | DP, estaciones, segmentos, FDL, FC, SAP, calidad y PA |
| Sem7 AS-i | [AS-i](</home/yholi/r_industrial/industrial_networks/01_teoria/semana_07/slides/Sem7_Buses de campo - Protocolo AS-i.pdf>) | 29 | Sensores/actuadores, cable, perfiles, direcciones, extensiones, telegramas y diagnóstico |
| Sem7 H1 | [FOUNDATION Fieldbus H1](</home/yholi/r_industrial/industrial_networks/01_teoria/semana_07/slides/Sem7_Buses de campo - Foundation Fieldbus H1.pdf>) | 19 | Alimentación, segmentos, LAS, comunicación, bloques y dimensionamiento |

Las ocho presentaciones suman 283 páginas. Sem2, Sem3 y Sem4 también están copiadas en `semana_01/slides`; Sem5 también está en `semana_04/slides`. Se asignó la semana por título y contenido, no por la ubicación de esas copias. No se eliminaron ni movieron los originales.

## 3. Material de estudio y exámenes

| Archivo | Páginas | Análisis y uso |
|---|---:|---|
| [Sesión 3](</home/yholi/r_industrial/industrial_networks/03_estudio/parcial/Sesion 3.pdf>) | 25 | Refuerza Sem6: cargas/segmentos, SD1/SD2, FC, SAP, status y ejemplos de caudal/totalizado |
| [Sesión 4](</home/yholi/r_industrial/industrial_networks/03_estudio/parcial/Sesion 4.pdf>) | 5 | Caso PROFIBUS de dos variables, desarrollado en lección 6 |
| [Preguntas Profibus](</home/yholi/r_industrial/industrial_networks/03_estudio/parcial/Preguntas Profibus.pdf>) | 9 | Preguntas 23–45; claves razonadas y errata en pregunta 44 |
| [Preguntas Asi](</home/yholi/r_industrial/industrial_networks/03_estudio/parcial/Preguntas Asi.pdf>) | 7 | Preguntas 1–22; claves contextualizadas a AS-i de las diapositivas |
| [Parcial 2026-1](</home/yholi/r_industrial/industrial_networks/03_estudio/parcial/EL4301 - Examen parcial - 2026-1.pdf>) | 4 | Mezcla contenido actual con detalles de PROFINET/EtherNet/IP posteriores; filtrado en lección 8 |

Estos cinco documentos suman 50 páginas: total sin duplicados **333 páginas**. El caso de PROFIBUS rotulado como «parcial 2026-1» en Sesión 4 no aparece en el PDF de cuatro páginas con ese nombre. Se mantuvieron como fuentes distintas.

Las fotos 3 y 4 corresponden a los contenidos de las páginas 4 y 3 de ese parcial; la foto 2 y las fotos 8–9 aportan otros casos. La foto 1 no se utiliza para desarrollar subneteo porque no tiene respaldo suficiente en el alcance actual.

## 4. Markdown existente y materiales vacíos

Los seis Markdown con contenido original son:

- `semana_01/README.md`: presentación general y plan de estudio; referencia fuentes que no están dentro de las dos carpetas examinadas.
- `semana_02/README.md`: síntesis de una reconstrucción de clase, concentrada en conectores y fibra.
- `semana_02/clases/clase_01.md`: explicación extensa del enlace de 1200 m; declara que todavía no se disponía de la PPT.
- `semana_02/ejercicios/ejercicios.md`: ejemplo de fibra, práctica y respuestas.
- `semana_02/repaso/resumen.md`: síntesis del mismo bloque óptico, con algunos escapes de Markdown/LaTeX dañados.
- `semana_02/repaso/preguntas.md`: preguntas y respuestas del bloque óptico.

La PPT de semana 2 **sí está ahora disponible** y confirma las cuatro conexiones, la transmisión −9.5 dBm y la sensibilidad −20 dBm del ejemplo. Ya no es necesario reconstruir esos tres datos solo a partir de una transcripción ambigua.

Los demás Markdown originales, incluidos los de semanas posteriores y los de repaso final, estaban vacíos. Se inventariaron; no aportaron contenidos nuevos al temario. El archivo `.url` es un acceso directo al campus para Modbus; el PDF correspondiente está disponible localmente y no fue necesario abrir el campus.

No se afirma haber leído un sílabo externo ni la grabación/transcripción original de una clase solo porque un apunte los cite. La base comprobable de esta ruta son los archivos presentes, los apuntes derivados existentes y las imágenes entregadas.

## 5. Correcciones y precisiones que importan para estudiar

| Fuente y ubicación | Problema detectado | Tratamiento en esta ruta |
|---|---|---|
| Apuntes existentes de semana 2 | Dicen que falta PPT y que el número de conexiones es incierto | La PPT actual p. 62 fija cuatro eventos; pp. 53/59 fijan potencias |
| Sem2 pp. 55 y 60 | Se descarta cobre con 1200 m y se añade reserva después | Se distingue 12 enlaces nominales de 13 si se instalan 1260 m |
| Sem2 p. 66 | Propagación con 1200 m, aunque pérdidas usan 1260 m | Se explican ambos resultados y se indica la longitud empleada |
| Sem2 p. 45 | «UTP con apantallamiento» y generalización de SF/UTP | Se utiliza designación precisa y se respeta la tabla de construcción según tipo de cable |
| Sem3 p. 17 | Asocia CSMA a un dibujo de cadena | La topología física no determina por sí sola el método de acceso |
| Sem3 p. 22 | DLR descrito como estrella lógica | Se explica el bloqueo/control del anillo según ODVA, sin enseñar configuración posterior |
| Sem1 p. 22 / Sem3 p. 28 | Mezclan niveles funcionales y una asignación simplificada de equipos | Se separa el esquema CIM docente de las funciones ISA-95 |
| Sem4 p. 12 | «Modbus RTU encapsulado en TCP» como definición general | Se distingue la familia y la pila; no se enseña MBAP en esta ruta |
| Sem5 p. 4 | Atribuye Ethernet a RTU dentro de una lista de la familia Modbus | RTU del bloque es transporte serial; Modbus como familia tiene otras variantes |
| Sem5 p. 17 | Aparece 4001 en un ejemplo que pide 40001 | Se usa la referencia correcta 40001 del enunciado |
| Sem5 p. 20 | t3.5 = 1750 ms | Se corrige a **1.750 ms = 1750 μs** para la recomendación a alta velocidad |
| Foto 2 | CRC rotulado 800E sin aclarar representación | El cálculo da 0E80 numérico; bytes 80 0E en la solicitud |
| Sem6 p. 15 | «24 esclavos» | La suma es 124 para dos maestros y el escenario de 126 estaciones |
| Sem6 p. 19 | Texto repetido/inadecuado en DP-V2 | Se conserva su aporte de sincronización y funciones avanzadas, sin memorizar la repetición |
| Sem6 pp. 39–45 | Frases iniciales pueden sugerir que PA siempre es intrínsecamente seguro | Se sigue la precisión explícita de p. 45: depende de la arquitectura/equipos |
| Sem7 AS-i p. 10 | Dirección clásica de «4 bits», pero 32 combinaciones | Se corrige a 5 bits; p. 25 también muestra A0…A4 |
| AS-i pp. 10–11 y banco | Uso poco claro de M0/M1 como rótulos de versiones/capacidades | Se especifican versión, A/B y E/S; no se equiparan automáticamente perfiles distintos |
| Preguntas Profibus, 44 | SD2 repite erróneamente LE/LEr donde debe ir el segundo 68 | Se da el encabezado correcto y se conserva ED = 16H |
| Fotos 8–9 | Falta ficha de switches secundarios y longitud de ampliación | Costos/tiempos futuros se presentan como condicionados, no como datos conocidos |

El FCS de PROFIBUS no se calcula con el CRC de Modbus. Las fotos sobre FCS Ethernet pertenecen a otro formato. Evitar esta mezcla es más útil que memorizar una sola regla para todas las redes.

## 6. Comprobaciones con fuentes primarias externas

Se consultaron para resolver ambigüedades, sin ampliar el temario:

- [Modbus Organization, guía serial V1.02](https://www.modbus.org/file/secure/modbusoverserial.pdf): temporización y orden bajo–alto del CRC; apéndice del cálculo.
- [PI, PROFIBUS System Description](https://me.profibus.com/fileadmin/media/downloadsection/PROFIBUS_Systembeschreibung_ENG_web.pdf) y [PI Norteamérica, número de nodos](https://us.profinet.com/how-many-nodes-can-be-connected-on-a-profibus-network/): separación entre límites de red y de segmento.
- [ODVA, guía DLR](https://www.odva.org/wp-content/uploads/2020/05/PUB00316R2_Guidelines-for-Using-Device-Level-Ring-DLR-with-EtherNetIP.pdf): precisión del funcionamiento lógico del anillo.
- [ISA, modelo ISA-95](https://www.isa.org/standards-and-publications/isa-standards/isa-95-standard): niveles descritos por funciones.
- [ifm, integración y direccionamiento AS-i](https://www.ifm.com/us/en/us/learn-more/as-interface/system-integration-of-as-interface): direcciones básicas, dirección inicial y extensión A/B.

Los precios, valores eléctricos y alcances particulares de los problemas siguen siendo **datos de los ejercicios**, no valores universales ni especificaciones comerciales verificadas para una compra.

## 7. Cómo interpretar las soluciones

«Caso de clase» identifica una reconstrucción de los datos locales; «foto» identifica un enunciado extraído de las imágenes; «ejercicio propuesto» identifica una variante nueva. Cuando se modela una transacción, una caída de tensión o una ampliación, se indican sus supuestos. Los procedimientos están escritos para reproducirse a mano, incluidos hexadecimal, IEEE-754 y CRC. Las herramientas de lectura y organización de documentos no reemplazan el desarrollo que debe realizar el estudiante.
