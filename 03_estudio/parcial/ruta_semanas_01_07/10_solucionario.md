# Solucionario del cuaderno

[Enunciados](09_practica.md) · [Ruta](00_LEEME.md). Compara tu procedimiento, no solo el último número.

## 1–3. Fundamentos

**1.** La alarma puede ser correcta en contenido y fallar temporalmente: llega después de la consecuencia que debía ayudar a evitar. El registro diario puede tolerar cinco segundos si sus requisitos lo permiten. El plazo lo define la función del proceso, no el formato del dato.

**2.** PLC cliente/maestro; medidor servidor/esclavo. Consulta unicast; bus de dos hilos half-duplex. En productor–consumidor un mismo dato puede tener varios consumidores, por ejemplo mediante multicast, sin una consulta independiente de cada uno. La clasificación de destinatarios no determina por sí sola el medio físico.

**3.** 48×8 = 384 bits; 12 ms = 0.012 s. R = 384/0.012 = 32000 bit/s = **32 kbit/s**. Tres unicast: 3×32 = **96 kbit/s**. Multicast en la salida del productor: **32 kbit/s**. No se incluyeron cabeceras, tiempos de separación, reintentos ni copias en otros enlaces.

## 4–11. Interfaces y medios

**4.** El rango de corriente útil empieza en 4 mA y abarca 16 mA. Fracción = (10−4)/(20−4) = 6/16 = 0.375. El rango físico abarca 12−2 = 10 bar. Presión = 2 + 0.375×10 = **5.75 bar**. El desplazamiento inicial debe considerarse en ambas escalas.

**5.** L = 0.050 km. R_c = 2×0.050×60 = **6 Ω**. La resistencia total vista por la fuente es 100 + 6 + 100000 = 100106 Ω.

\[
V_{AI}=10\frac{100000}{100106}\approx9.9894112\ \text{V}
\]
\[
\Delta V\approx0.0105888\ \text{V};\quad E=\frac{0.0105888}{10}(100)\approx0.105888\%\ FS
\]

Supera ligeramente 0.1 %FS: **no cumple el error resistivo exigido**. Redondear antes a 0.1 % escondería el incumplimiento.

**6.** Antes: 3.1−1.7 = **1.4 V**. Después: 3.7−2.3 = **1.4 V**. La diferencia permanece, pero el receptor tiene límites de tensión de modo común; además, una perturbación desigual en los conductores sí puede cambiar la diferencia.

**7.** Bits: query = 8×11 = 88; response = 13×11 = 143.

\[
t_q=88/19200=4.583333\ \text{ms};\quad t_r=143/19200=7.447917\ \text{ms}
\]
\[
t_{3.5}=3.5(11/19200)=2.005208\ \text{ms}
\]

La preparación es 2 ms, ligeramente menor al silencio obligatorio. Por tanto:

\[
t_{equipo}=4.583333+2.005208+7.447917+2.005208=16.041667\ \text{ms}
\]
\[
T=10(16.041666\ldots)=\mathbf{160.416667\ ms}
\]

Cumple 170 ms. Margen: **9.583333 ms**. Se conserva el silencio final porque se modela la ronda repetitiva.

**8.** L = 87 + 3 + 3 + 4 = **97 m**. Cumple y quedan **3 m**. Las reservas y patch cords cuentan dentro del canal.

**9.** Longitud: 900×1.10 = **990 m = 0.99 km**. Pérdida de fibra 0.99×0.4 = 0.396 dB; conexiones 4×0.5 = 2 dB; empalmes 2×0.1 = 0.2 dB. Pérdida total: **2.596 dB**.

\[
B=-8-(-19)=\mathbf{11\ dB}
\]
\[
P_{rec}=-8-2.596=\mathbf{-10.596\ dBm}
\]
\[
M=11-2.596=\mathbf{8.404\ dB}>3\ \text{dB}
\]

Cumple alcance 990 m < 2000 m y margen. Propagación:

\[
t=\frac{990(1.467)}{3\times10^8}=\frac{1452.33}{3\times10^8}=\mathbf{4.8411\ \mu s}
\]

**10.** B = −9−(−17) = 8 dB; M = 8−8 = **0 dB**. P_rec = −17 dBm, justo en el umbral. **No cumple** los 3 dB de margen requeridos.

**11.** L = 430×1.05 = **451 m**. 451/100 = 4.51; se redondea hacia arriba: **cinco enlaces**. Entre los extremos hay **cuatro switches intermedios**. Una división de 90.2 m por enlace cumple geométricamente; su viabilidad de instalación es un requisito aparte.

## 12–15. Topología, capas y representación

**12.** En estrella, el corte del ramal afecta a esa estación mientras las demás conservan su conexión al centro. En cadena, un corte puede aislar todos los equipos posteriores respecto del origen. El switch central y su alimentación son dependencias comunes de la estrella simple.

**13.** a) física, 1; b) enlace, 2; c) red, 3; d) transporte, 4; e) aplicación, 7. Una señal bien recibida puede contener una operación dirigida a una casilla equivocada: son verificaciones diferentes.

**14.** 371 = 23×16+3; 23 = 1×16+7 → 173H → **01 73**. 260H = 2×256 + 6×16 = **608 decimal**. 608−2×256 = **96 = 60H**. FLOAT32: 32/16 = **dos registros**.

**15.** Parte entera 18 = 16+2 → 10010₂. Fracción 0.75: 0.75×2 = 1.5, conserva 1; 0.5×2 = 1.0, conserva 1 → .11₂. Entonces:

\[
18.75=10010.11_2=1.001011_2\times2^4
\]

Signo 0; exponente almacenado 4+127 = 131 = 10000011₂. Fracción `001011` seguida de ceros hasta 23 bits.

```text
0 | 10000011 | 00101100000000000000000
0100 0001 1001 0110 0000 0000 0000 0000
41 96 00 00
```

## 16–19. Modbus RTU

**16.** FC04 por Input Registers. Inicio = 30011−30001 = 10 = 000AH. Cantidad = 3 = 0003H.

```text
Solicitud sin CRC: 07 04 00 0A 00 03
```

Valores: 10 = 000AH; 100 = 0064H; 1000 = 03E8H. Byte count = 3×2 = 6.

```text
Respuesta sin CRC: 07 04 06 00 0A 00 64 03 E8
```

Servidor y función se conservan; el formato de los datos cambia entre petición y respuesta.

**17.** Servidor 126 = 7EH; offset 25 = 0019H; cantidad 2 = 0002H. Cuerpo: **7E 04 00 19 00 02**. Enviar 0018 apuntaría al offset 24 por restar uno a una dirección que ya estaba expresada como offset.

**18.** Inicio = 40005−40001 = 4 = 0004H. FC16 decimal = 10H. Cantidad = 2; byte count = 4. Valores 100 = 0064H y 200 = 00C8H.

```text
Solicitud sin CRC: 02 10 00 04 00 02 04 00 64 00 C8
Respuesta sin CRC: 02 10 00 04 00 02
```

La respuesta confirma inicio y cantidad escrita; no devuelve otra vez todos los valores. Ambos cuerpos necesitan su propio CRC si se solicitan las tramas completas.

**19.** XOR inicial FFFF XOR 0001 = FFFE. Ocho iteraciones:

```text
1: 7FFF
2: 3FFF XOR A001 = 9FFE
3: 4FFF
4: 27FF XOR A001 = 87FE
5: 43FF
6: 21FF XOR A001 = 81FE
7: 40FF
8: 207F XOR A001 = 807E
```

CRC numérico 0BC4H se transmite **C4 0B**. No inviertas también los bytes de dirección o cantidad por imitar el CRC.

## 20–24. PROFIBUS

**20.** Por distancia: techo(420/200) = techo(2.1) = **tres segmentos**, unidos por **dos repetidores**. Una distribución es 140 m por segmento y 18 esclavos en cada uno. Cargas: primero 1 maestro + 18 esclavos + R1 = **20**; segundo R1 + 18 esclavos + R2 = **20**; tercero R2 + 18 esclavos = **19**. Cumplen longitud y 32 cargas. Estaciones direccionadas: 1+54 = 55; los repetidores ordinarios no añaden direcciones de estación.

**21.** Suma: 09H+02H+6CH = 9+2+108 = 119 = **77H**. Trama: **10 09 02 6C 77 16**. Tiene **seis bytes**.

**22.** DATA_UNIT = 5 bytes. LE = LEr = 3+5 = **08H**. Suma FCS:

\[
2+9+8+65+160+0+0+128=372=256+116
\]

116 = 7×16 + 4 = **74H**.

```text
68 08 08 68 02 09 08 41 A0 00 00 80 74 16
```

Longitud total = 8+6 = **14 bytes**. `41 A0 00 00` es el valor 20.0 bajo el formato dado; `80` informa su calidad en el perfil. El status no es el quinto byte de FLOAT32.

**23.** DA, SA, FC son tres bytes; DSAP, SSAP y dato son otros tres. LE = **6**. Suma de bytes transmitidos = 131+130+109+60+62+1 = 493 = 256+237; FCS = 237 = **EDH**. Coincide. Las direcciones base son **3 y 2**, pero la verificación debe incluir los bits de extensión efectivamente enviados en 83 y 82.

**24.** Corriente = 6×12 + 4×18 = 72+72 = **144 mA = 0.144 A**. Menor que 200 mA; reserva estática 56 mA.

\[
R=0.600(44)=26.4\ \Omega
\]
\[
\Delta V=0.144(26.4)=3.8016\ \text{V}
\]
\[
V_{lejano}=18-3.8016=\mathbf{14.1984\ V}
\]

Margen sobre 9 V: **5.1984 V**. Cumple corriente y tensión de este modelo. No verifica certificación Ex i, spurs ni caídas que se hayan excluido.

## 25–28. AS-i y H1

**25.** Por entradas: techo(176/4) = 44. Por salidas: techo(111/3) = 37. Se requieren **44 módulos**, el máximo de ambos números. Ofrecen 44×4 = 176 E y 44×3 = 132 S: **0 E y 21 S sobrantes**. Corriente = 44×70 = **3080 mA = 3.08 A**. Pasan capacidad de E/S, número de direcciones y demanda estática de fuente de 4 A. Faltan longitud, caída de tensión, compatibilidad y tiempo para la disposición real.

**26.** Intercambio = (14+2+7+2)×6 = **150 μs**. Veinte = 3000 μs = **3 ms**. Es una ronda ideal con las pausas dadas. Una variable que necesita varias transacciones no necesariamente se actualiza completa en una sola ronda.

**27.** Analiza cada condición:

| Comprobación | Operación | Resultado |
|---|---|---|
| Longitud total | 800+14×80 = 1920 m | **No cumple** 1900 m; excede 20 m |
| Cada spur | 80 m frente a 90 m | Cumple la tabla dada |
| Corriente | 14×20 = 280 mA | **No cumple** 250 mA; excede 30 mA |
| Resistencia trunk | 0.800×44 = 35.2 Ω | Dato para caída |
| Caída trunk | 0.280×35.2 = 9.856 V | Modelo concentrado |
| Caída de un spur | 0.020×(0.080×44) = 0.0704 V | Solo corriente de ese instrumento |
| Tensión nominal calculada | 24−9.856−0.0704 = 14.0736 V | Superaría 9 V **si la fuente sostuviera 24 V** |

No apruebes el diseño: falla longitud y corriente. La tensión calculada bajo una fuente ideal de 24 V no asegura ese valor real cuando ya se excede la corriente disponible. Es una buena razón para verificar todas las restricciones.

**28.** a) AS-i, revisar módulos, E/S, fuente y cableado. b) PROFIBUS DP, revisar GSD, velocidad, segmentos y cargas. c) FF H1, revisar bloques disponibles, LAS, planificación y alimentación. d) Modbus RTU si el medidor ofrece esa interfaz, revisar mapa, offset, parámetros seriales y tiempo de consulta. El enunciado orienta la elección; no afirma que sean las únicas tecnologías capaces de resolver cada necesidad.
