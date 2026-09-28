# Formulario razonado — solo semanas 1–7

[Ruta](00_LEEME.md). Úsalo después de comprender los ejemplos. Cada fórmula necesita un modelo y unidades compatibles.

| Qué quieres calcular | Expresión | Cuidado principal |
|---|---|---|
| Tasa útil en bit/s | R = 8D/T, con D en bytes y T en segundos | No confundir byte/s con bit/s; el payload no incluye todo el tráfico |
| Envíos unicast iguales | R_total = número de copias × R | Indicar el enlace/punto donde mides |
| Escalamiento lineal | X = X_min + (S−S_min)/(S_max−S_min) × (X_max−X_min) | En 4–20 mA el span es 16 mA |
| Cable analógico | R_c = 2Lr, si r es Ω/km por conductor | L en km; si r ya es de lazo, no duplicar |
| Divisor de tensión | V_AI = V_s R_in/(R_out+R_c+R_in) | Convertir kΩ/MΩ antes de sumar |
| Error %FS | E = 100×abs(error eléctrico)/span eléctrico | Fondo de escala no es valor instantáneo |
| Longitud con reserva | L = L_0(1+r) | 5 % → r = 0.05; contar cable instalado |
| Tramos por distancia | N = techo(L/L_max) | Redondear hacia arriba |
| Intermedios en cadena | N_intermedios = N_tramos−1 | Los dos extremos ya existen |
| Tiempo de transmitir | t = bits/R | Si R es bit/s, t sale en segundos |
| Carácter RTU del curso | t_char = 11/R | 11 incluye encuadre serial; un byte útil tiene 8 bits |
| Silencio RTU | t_3.5 = 3.5×11/R para R ≤ 19200 | Por encima, recomendación fija 1.750 ms |
| Transacción RTU repetitiva | t_eq = t_q + max(t_p,t_3.5) + t_r + t_3.5 | Preparación y silencio se solapan en este modelo |
| Ronda de N equipos iguales | T = N t_eq | Agregar otros tiempos si el enunciado los da |
| Máximo por plazo | N_max = piso(T_max/t_eq) | Redondear hacia abajo; verificar también nodos/distancia |
| Atenuación de fibra | A_f = αL | α en dB/km; L en km |
| Pérdidas físicas | A_T = αL + N_c a_c + N_s a_s | Contar eventos atravesados por el camino óptico |
| Presupuesto óptico | B = P_TX,min − P_sens | Restar números negativos correctamente; resultado dB |
| Potencia recibida | P_rec = P_TX,min − A_T | Resultado dBm |
| Margen óptico | M = B−A_T−penalizaciones | Comparar con el margen exigido |
| Propagación en fibra | t_prop = Ln_g/c | L en metros; c en m/s |
| Corriente total de bus | I_T = suma de corrientes | mA → A para multiplicar por Ω |
| Resistencia de lazo | R_lazo = r_lazo L | No multiplicar por 2 si ya es lazo |
| Caída | ΔV = IR | Usar corriente real de cada tramo |
| Tensión del instrumento | V_eq = V_fuente−ΔV_trunk−ΔV_spur | El spur suele llevar solo la corriente de su carga |
| Longitud H1 | L_total = L_trunk + suma de spurs | También verificar cada spur por separado |
| Módulos con entradas y salidas | N = max(techo(E/e), techo(S/s)) | Válido si cada módulo aporta ambas y las señales se pueden distribuir |
| Tiempo ideal AS-i | t = (bits de llamada + pausas + respuesta)×t_bit | Especificar pausas; no confundir con ciclo garantizado |

## Formatos que debes reconstruir

**Modbus RTU lectura de registros**

```text
Petición: servidor FC inicio_H inicio_L cantidad_H cantidad_L CRC_L CRC_H
Respuesta: servidor FC byte_count datos... CRC_L CRC_H
byte_count = 2 × número de registros
```

Referencia tradicional: offset = referencia − base de la tabla. Si el manual da directamente offset, se transmite ese valor. FC03 lee Holding; FC04 lee Input; FC06 escribe uno; FC16 decimal = 10H escribe varios. CRC: FFFF inicial, XOR con byte, ocho desplazamientos/XOR condicionales con A001 por byte; bajo primero.

**PROFIBUS**

```text
SD1: 10 DA SA FC FCS 16
SD2: 68 LE LEr 68 DA SA FC DATA_UNIT FCS 16
LE = LEr = 3 + bytes de DATA_UNIT
Longitud total SD2 = LE + 6
FCS = suma de bytes desde DA hasta fin de DATA_UNIT, módulo 256
```

**FLOAT32 normal**

\[
x=(-1)^s(1+f)2^{E-127}
\]

Un bit de signo, ocho de exponente, 23 de fracción; completar ceros y agrupar de cuatro en cuatro para convertir a hexadecimal. Confirmar orden de bytes/palabras del equipo.

## Unidades mínimas

1 byte = 8 bits; 1 registro Modbus = 16 bits; 1 ms = 10⁻³ s; 1 μs = 10⁻⁶ s; 1 km = 1000 m; 1 mA = 10⁻³ A. En esta guía kbit/s y kB/s usan 1000. **dBm es potencia; dB es relación/pérdida/margen.**
