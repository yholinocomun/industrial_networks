# Exámenes e imágenes: selección y soluciones dentro del alcance

[Ruta](00_LEEME.md). Las respuestas manuscritas y marcas de corrección de las fotos no se tomaron como autoridad técnica. Los datos se contrastaron con las presentaciones actuales; se identifican expresamente las adaptaciones.

## 1. Qué se aprovecha de cada imagen

| Imagen | Contenido | Decisión y vínculo con el curso |
|---|---|---|
| 1 | Subneteo con reserva de direcciones | Fuera: no hay desarrollo de subneteo en semanas 1–7 |
| 2 | Lectura Modbus TCP/RTU | Se resuelve la parte RTU, sustentada en Sem5; la cabecera TCP queda fuera |
| 3 | EtherType y campos PCP/DEI/VID de una trama PROFINET | Fuera de la profundidad actual; VLAN solo se presenta conceptualmente en Sem3 |
| 4 | Ciclo, latencia y selección RT/IRT | Se conserva únicamente la práctica genérica de tasa útil, respaldada por Sem1/Sem2; no se resuelve el diseño PROFINET |
| 5 | Preguntas de Ethernet y RS-485 | Se rescatan señal diferencial, regeneración y topología; no se desarrolla el formato Ethernet |
| 6 | RS-485, Ethernet y codificaciones | Se rescatan RS-485, acceso clásico al medio a nivel introductorio y PoE; se apartan codificaciones y tamaños de trama no desarrollados |
| 7 | Transceptores, conectores, antenas y MAC | Se rescatan transceptor y M12; se apartan antenas, campos MAC y detalles no desarrollados |
| 8–9 | Comparación RS-485, cobre y fibra entre edificios | Caso integrador pertinente para Sem2 y temporización RTU; se resuelve con supuestos explícitos |

Las fotos quedan conservadas en [fuentes_imagenes](fuentes_imagenes) con sus números originales.

## 2. Foto 2: lectura Modbus RTU completa

**Datos extraídos.** Servidor/unidad 1. Input Registers 30020 y 30021 contienen 371 y 120. La hoja escribe «CRC = 0x800E». El identificador de transacción 19418 pertenece a la parte TCP y no es un campo RTU.

### Teoría que se aplica

Los Input Registers se leen con FC04. Bajo la convención 30001 como primer registro, el offset de 30020 es 19. Dos registros generan cuatro bytes de valores. Se transmiten los bytes altos de cada registro primero, pero los dos bytes del CRC en orden bajo–alto.

### Solicitud

\[
30020-30001=19=13H\Rightarrow inicio=00\ 13
\]
\[
cantidad=2\Rightarrow00\ 02
\]

Cuerpo: **01 04 00 13 00 02**.

Para verificar manualmente el CRC, aplica la regla de la lección 5. Esta tabla da el acumulado después de las ocho iteraciones de cada byte:

| Byte procesado | 01 | 04 | 00 | 13 | 00 | 02 |
|---|---|---|---|---|---|---|
| CRC acumulado | 807E | E301 | C022 | D401 | C015 | **0E80** |

Ejemplo de desarrollo del último byte: C015 XOR 0002 = C017. Las ocho iteraciones dan C00A → 6005 → 9003 → E800 → 7400 → 3A00 → 1D00 → 0E80.

CRC **numérico** = 0E80H. Bytes transmitidos = **80 0E**.

```text
Query RTU: 01 04 00 13 00 02 80 0E
```

**Ambigüedad de la hoja:** si 800EH se interpretara como valor numérico del registro CRC, se enviaría 0E 80, que no coincide con el CRC calculado para este cuerpo. El resultado real muestra que «800E» se utilizó allí como representación de los bytes ya ordenados. Deja escrita esa interpretación si aparece la misma notación en una evaluación.

### Respuesta

\[
371=1(256)+7(16)+3=0173H;\qquad120=7(16)+8=0078H
\]
\[
byte\ count=2(2)=4=04H
\]

Cuerpo: **01 04 04 01 73 00 78**.

| Byte procesado | 01 | 04 | 04 | 01 | 73 | 00 | 78 |
|---|---|---|---|---|---|---|---|
| CRC acumulado | 807E | E301 | 0323 | 1983 | 4419 | CA85 | **810B** |

Último paso detallado: CA85 XOR 0078 = CAFD. Ocho iteraciones: C57F → C2BE → 615F → 90AE → 4857 → 842A → 4215 → 810B.

```text
Response RTU: 01 04 04 01 73 00 78 0B 81
```

La respuesta tiene su propio CRC. No se reutiliza el de la solicitud.

**Ejercicio análogo para intentar:** conserva servidor y direcciones, pero usa valores 400 y 80. Forma el cuerpo de la respuesta antes del CRC. Solución: 400 = 0190H; 80 = 0050H → `01 04 04 01 90 00 50`. Para una trama completa habría que recalcular el CRC de ese nuevo cuerpo.

## 3. Preguntas conceptuales seleccionadas de fotos 5–7

| Foto y pregunta | Respuesta pertinente | Explicación |
|---|---|---|
| 5, 2.1 | Regenera/reconstruye la señal | Un repetidor no se limita a amplificar indiscriminadamente todo el ruido; la regeneración tiene límites |
| 5, 2.2 | Diferencial | El receptor compara tensiones entre conductores |
| 5, 2.6 | Bus | La organización recomendada para el RS-485 multipunto del curso |
| 6, 1.8 | C: mayor inmunidad al ruido | Rechazo de ruido común dentro de los límites eléctricos |
| 6, 1.9 | C: bus | Troncal y derivaciones cortas |
| 6, 1.10 | C: evitar reflexiones | La terminación se adapta al medio; 120 Ω es el valor dado en esa pregunta |
| 6, 1.11 | B: half-duplex | Para RS-485 de dos hilos típico del problema; no para toda implementación posible |
| 6, 1.12 | B: CSMA/CD | Ethernet clásico compartido; no se usa así en enlaces conmutados full-duplex |
| 6, 1.14 | C: PoE | Energía y datos por el cable Ethernet compatible; mencionado en los apuntes de semana 2 |
| 7, 1.2 | C: enrutamiento de paquetes | No es una función propia del transceptor físico |
| 7, 1.3 | B, entendida como adaptación a la señal física | La alternativa usa «TTL» de forma simplificada; no implica que todo PHY Ethernet tenga esa interfaz lógica |
| 7, 1.6 | B: M12 | Fijación mecánica apta para campo, bajo compatibilidad del equipo |

El resto de esas páginas se aparta cuando exige PAM-5, MLT-3, preámbulo/SFD, OUI, tamaños/FCS de Ethernet, ARP o antenas. No se ha inferido que esos detalles entren solo porque el examen anterior los incluya. La mención de LC/SC/ST en una diapositiva tampoco demuestra que se haya enseñado el cierre mecánico de cada uno.

### Tasa útil adaptada de la foto 4

Conserva solo estos datos: doce dispositivos, 32 bytes por dispositivo cada 2 ms. Pregunta: ¿cuántos **kB/s de datos útiles** se generan?

\[
D=12(32)=384\ \text{bytes/ciclo};\quad T=0.002\ \text{s/ciclo}
\]
\[
R=384/0.002=192\,000\ \text{bytes/s}=192\ \text{kB/s}
\]

Si se pide en bit/s: 192000×8 = 1536000 bit/s = 1.536 Mbit/s. La diferencia de unidad explica por qué multiplicar por ocho y escribir «KB/s» produce un error. No se ha resuelto con esto el tiempo real específico de PROFINET.

## 4. Fotos 8–9: comparación de tres alternativas

### Enunciado reconstruido

Un PLC en edificio A supervisa 14 controladores de motores en B; se prevé crecer a 24. Se leen secuencialmente seis registros de 16 bits por controlador. Tiempo máximo de actualización: 180 ms. Ruta entre edificios: 620 m. Reserva en todos los cables: 5 %. Ruido electromagnético fuerte y probable diferencia de potencial entre tierras.

- RS-485: se añade un bus de 35 m dentro de B. Alcance validado 700 m tanto a 19.2 como a 38.4 kbit/s. Query 8 bytes, response 17; 11 bits/carácter; preparación 3 ms. t3.5 por caracteres a 19.2 y 1.750 ms a 38.4.
- Ethernet: PLC–switch A, 5 m; switch B–cada controlador, máximo 10 m, en estrella. Enlaces locales 100 Mbit/s y backbone 1 Gbit/s. Cada switch aporta 10 μs de latencia por trama. Query efectiva 90 bytes; response efectiva 99 bytes; preparación 3 ms.
- Los switches principales tienen 16 puertos locales 10/100 y dos puertos de cobre Gigabit convertibles a SFP. Para fibra se usan dos transceptores 1000BASE-LX, OS2 4F, LC dúplex, alcance 10 km, Tx mínimo −9 dBm, sensibilidad −21 dBm. Fibra 0.4 dB/km; cuatro conexiones de 0.75 dB; sin empalmes; penalización por dispersión 1 dB.

**Precios dados por el examen, no cotización actual:** switch principal US$635; secundario US$189; SFP US$330; RS-485 US$2.50/m; accesorios RS-485 US$120; Cat6 US$4.50/m; accesorios RJ45/patch cords US$250; gabinete y fuente para switch intermedio US$180; OS2 4F US$5.50/m; accesorios ópticos US$600. No se compran las interfaces que ya poseen PLC y controladores.

### Supuestos necesarios para una solución revisable

Usamos 10 m para cada ramal de controlador: es el caso máximo indicado. El 5 % se considera instalado, por lo que cuenta para alcance y pérdidas. En Ethernet se adopta **store-and-forward sin colas**, y se suma la latencia de 10 μs de cada switch además de la serialización por enlace. Los tamaños se toman como efectivos, sin agregar overhead no pedido. No se da procesamiento extra del PLC ni velocidad de propagación del cable: quedan fuera del modelo temporal.

Los switches secundarios no tienen ficha de puertos en las fotos. Los totales de ampliación son condicionados a que soporten el uplink y los puertos requeridos. Los costos son un presupuesto académico con los metros y precios suministrados; el rubro global de accesorios se trata como adicional, sin intentar descomponerlo.

### A. RS-485

**Material:** cable industrial, terminaciones y accesorios. PLC y controladores ya tienen sus interfaces.

**Longitud:**

\[
L=(620+35)(1.05)=655(1.05)=687.75\ \text{m}
\]
\[
M_L=700-687.75=12.25\ \text{m}
\]

Cumple el alcance validado del enunciado, con poca reserva adicional. Nodos: 1 + 14 = 15; a futuro 1 + 24 = 25, dentro de las 32 cargas clásicas si cada interfaz equivale a una. El aislamiento del PLC no prueba por sí solo que todos los extremos y condiciones de tierra estén resueltos.

**Tiempo a 19.2 kbit/s:** ya obtuvimos t_equipo = 19.328125 ms.

\[
T_{14}=14(19.328125)=270.59375\ \text{ms}>180
\]
\[
T_{24}=24(19.328125)=463.875\ \text{ms}>180
\]

**Tiempo a 38.4 kbit/s:** t_equipo = 11.911458… ms.

\[
T_{14}=166.76042\ \text{ms};\quad M_t=180-166.76042=13.23958\ \text{ms}
\]
\[
T_{24}=285.875\ \text{ms}>180\ \text{ms}
\]

Con este modelo caben como máximo 15 controladores dentro del plazo: 15×11.911458… = 178.671875 ms; 16×… = 190.58333 ms. No basta que eléctricamente quepan 24.

**Costo actual:**

\[
C_A=687.75(2.50)+120=1719.375+120=\boxed{US\$1839.38}
\]

Aunque el futuro bus mantuviera los mismos 35 m y no cambiara el cable, el problema temporal permanece.

### B. Ethernet de cobre

**Backbone instalado:** 620×1.05 = 651 m.

\[
N_{enlaces}=\lceil651/100\rceil=7;\quad N_{intermedios}=7-1=6
\]

Una distribución de siete enlaces de 93 m instalados satisface el límite. Entre los switches principales hay seis switches intermedios; cada uno necesita gabinete y fuente según el enunciado. El caso exige que esos enlaces y puertos sostengan 1 Gbit/s.

**Cable total con 14 controladores:**

\[
L_B=(620+5+14(10))(1.05)=765(1.05)=803.25\ \text{m}
\]

Puertos principales: A utiliza un puerto local para PLC y un uplink; B utiliza 14 locales y un uplink, dejando dos puertos locales libres. Que sobren dos puertos locales no alcanza para diez controladores adicionales.

**Tiempo por controlador.** El camino tiene nueve enlaces: dos de 100 Mbit/s y siete de 1 Gbit/s, atravesando ocho switches. Query + response = (90 + 99)×8 = 1512 bits.

\[
t_{serial}=2\frac{1512}{100\times10^6}+7\frac{1512}{10^9}
=30.24+10.584=40.824\ \mu s
\]
\[
t_{switch}=2(8)(10)=160\ \mu s
\]
\[
t_{equipo}=3\ \text{ms}+0.040824+0.160=3.200824\ \text{ms}
\]
\[
T_{14}=14(3.200824)=\boxed{44.811536\ \text{ms}}
\]

Cumple con holgura bajo el modelo dado, pero el entorno eléctrico y las instalaciones intermedias hacen menos favorable esta alternativa frente a fibra.

**Costo actual:**

\[
C_B=2(635)+6(189)+6(180)+803.25(4.50)+250
\]
\[
=1270+1134+1080+3614.625+250=\boxed{US\$7348.63}
\]

### C. Ethernet de fibra

**Material:** dos switches principales, dos SFP, 651 m de OS2 4F, conectividad óptica, cable local Cat6 y accesorios RJ45. Se usan dos fibras activas y quedan dos de reserva; no hay switches intermedios en el backbone.

**Alcance:** 651 m < 10000 m. Reserva frente al alcance nominal: 9349 m, que no sustituye el presupuesto óptico.

\[
A_f=0.651(0.4)=0.2604\ \text{dB};\quad A_c=4(0.75)=3\ \text{dB}
\]
\[
A_{fisica}=3.2604\ \text{dB};\quad B=-9-(-21)=12\ \text{dB}
\]

La penalización por dispersión se descuenta del presupuesto:

\[
M=12-3.2604-1=\boxed{7.7396\ \text{dB}}
\]

La potencia recibida calculada a partir de atenuaciones físicas es −9 − 3.2604 = **−12.2604 dBm**. Si agrupas la penalización con las pérdidas para evaluar el presupuesto, el nivel equivalente conservador es −13.2604 dBm. La penalización por dispersión no es una medida de potencia absorbida en la fibra.

**Tiempo por controlador:** dos enlaces de 100 Mbit/s, uno de 1 Gbit/s y dos switches.

\[
t_{serial}=2\frac{1512}{100\times10^6}+\frac{1512}{10^9}
=30.24+1.512=31.752\ \mu s
\]
\[
t_{switch}=2(2)(10)=40\ \mu s
\]
\[
t_{equipo}=3+0.031752+0.040=3.071752\ \text{ms}
\]
\[
T_{14}=14(3.071752)=\boxed{43.004528\ \text{ms}}
\]

**Costo actual:** el cable local es [5 + 14×10]×1.05 = 152.25 m.

\[
C_C=2(635)+2(330)+651(5.50)+152.25(4.50)+600+250
\]
\[
=1270+660+3580.50+685.125+600+250=\boxed{US\$7045.63}
\]

El precio del cable 4F es por metro de cable; no multipliques 651 m por cuatro al costearlo.

### Ampliación Ethernet a 24 controladores

Una arquitectura posible utiliza los 16 puertos locales de B para 16 controladores y su segundo puerto Gigabit libre para conectar otro switch. Este nuevo switch necesita **al menos ocho puertos para controladores y un uplink compatible**. No se puede afirmar que el switch secundario de US$189 los tenga sin su ficha. Se presume instalación dentro de B con alimentación disponible; si no la hay, agrega fuente/gabinete.

Con un uplink adicional de 1 Gbit/s y un switch de 10 μs para ocho equipos, la demora adicional por consulta a esos ocho es:

\[
\Delta t=1512/10^9+2(10\ \mu s)=21.512\ \mu s
\]

Para cobre:

\[
T_{24}=24(3.200824)+8(0.021512)=\boxed{76.991872\ \text{ms}}
\]

Para fibra:

\[
T_{24}=24(3.071752)+8(0.021512)=\boxed{73.894144\ \text{ms}}
\]

Ambas cumplen 180 ms en esta ampliación condicionada.

Se agregan diez ramales de 10 m con reserva: 105 m. Si el switch de US$189 resulta adecuado, el incremento conocido de materiales es 105×4.50 + 189 = **US$661.50**, más el enlace entre switches y accesorios adicionales que no tienen longitud/costo especificados. Base condicionada a 24: cobre US$8010.13; fibra US$7707.13, **más esos extras**. No son cotizaciones finales cerradas.

### Decisión razonada

| Criterio | RS-485 a 38.4 kbit/s | Ethernet cobre | Ethernet fibra |
|---|---:|---:|---:|
| Actualización actual, modelo dado | 166.76 ms | 44.81 ms | 43.00 ms |
| 24 controladores | No cumple tiempo | Cumple con ampliación descrita | Cumple con ampliación descrita |
| Equipos intermedios entre edificios | 0 | 6 | 0 |
| Costo actual con ramales máximos | US$1839.38 | US$7348.63 | US$7045.63 |
| Aspecto decisivo | Poco margen temporal y sin crecimiento al plazo exigido | Instalaciones intermedias y condiciones eléctricas | Aislamiento del enlace, inmunidad óptica y crecimiento |

Con los datos del ejercicio, la **fibra es la alternativa más defendible**: evita los equipos intermedios, resulta algo menos costosa que el cobre extendido en este presupuesto y mantiene margen temporal para crecer. RS-485 es más económico hoy, pero no satisface la ampliación a 24 con el mismo plazo y velocidades disponibles.

## 5. Filtro del parcial PDF 2026-1

Se rescatan, a la profundidad actual: **1.2** (CIP en aplicación, D), **1.4** (varios consumidores de un flujo, B), **1.10** (estrella y aislamiento por puerto, C), **2.3** (tasa de datos útiles/throughput), **2.4** (determinismo, entendido como cumplimiento temporal acotado; no necesariamente tiempo idéntico), **2.5** (MRP, mencionado en Sem3).

De la pregunta 3 se adapta únicamente el cálculo de tasa útil ya resuelto. Se apartan los demás apartados que exigen detalles de EtherNet/IP, RPI, RT/IRT o etiquetas de trama no desarrollados en estas semanas. No se usa la calificación de ese examen como mapa del temario actual.

## 6. Bancos de preguntas: claves con criterio

### Preguntas Asi.pdf, 1–22

| Preguntas | Claves | Qué recordar |
|---|---|---|
| 1–5 | B, B, A, C, C | Sensores/actuadores, bus de bajo nivel, cable bifilar plano amarillo |
| 6–10 | B, C, C, A, B | 100 m básico, 300 m del esquema con repetidores, 8 A del material, maestro y polling |
| 11–15 | B, C, B, A, D | Inicialización; 62 A/B; 4E/4S y 4E/3S del caso; V3.0 |
| 16–20 | A, D, C, B, B | Capas 1/2/7; 30 V del ejemplo; ≈167 kbit/s; 6 μs; 4 bits útiles |
| 21–22 | A, B | Transferencias combinadas y diagnóstico |

Las claves 7, 8, 13 y 14 se interpretan bajo las condiciones y rótulos de ese material, no como límites universales de toda versión de AS-i.

### Preguntas Profibus.pdf, 23–45

| Preguntas | Claves | Comprobación |
|---|---|---|
| 23–28 | B, C, A, C, B, C | Maestro 02; esclavo 07; SD1 inicia 10; FCS 07+02+6D=76H |
| 29–34 | B, B, D, C, B, B | SD2; LE/LEr; 13 bytes de información; 10 de datos; FLOAT32; 18.75 |
| 35–40 | C, B, A, B, C, C | 45.5; 80H válido; destino maestro/origen esclavo; 10 bytes; IEEE-754 |
| 41–45 | C, B, C, C, A | 2×5=10; sumar desde DA hasta datos; 260H→60H; ED=16; 10/68 |

En la pregunta 44 aparece un encabezado mal escrito. El formato correcto es **68 LE LEr 68 DA SA FC DATA FCS 16**; no `68 LE LEr LE LEr …`. Las preguntas que aluden al valor de caudal y temperatura dependen del caso auxiliar de Sesión 4, no de que esas secuencias hexadecimales signifiquen siempre la misma variable física.
