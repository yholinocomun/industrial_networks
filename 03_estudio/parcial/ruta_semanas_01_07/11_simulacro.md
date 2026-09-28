# Simulacro de práctica — semanas 1 a 7

**Propuesto para estudiar; no es un examen oficial ni una predicción de preguntas.** Total: 20 puntos. Tiempo sugerido: 75 minutos. Usa papel y calculadora científica. Muestra operaciones y unidades. Las soluciones están después del separador; cúbrelas mientras resuelves.

[Ruta](00_LEEME.md).

## Pregunta 1 — Comprensión (4 puntos)

a) Distingue interfaz física y protocolo mediante RS-485 y Modbus. (1 p)

b) Explica por qué aumentar la velocidad nominal no demuestra por sí solo que una red cumpla un plazo de actualización. (1 p)

c) Compara el efecto de cortar el cable de una estación en estrella con perder el switch central. (1 p)

d) En PROFIBUS, ¿quién recibe el token? En H1, ¿quién coordina las transmisiones programadas? (1 p)

## Pregunta 2 — Enlace óptico (4 puntos)

Ruta de 1500 m entre edificios; 5 % de reserva instalada; fuente de EMI; no se permiten equipos activos intermedios. Opciones compatibles: cobre de 100 m por enlace, óptica multimodo de 550 m y óptica monomodo de 2 km. Para esta última: Tx mínimo −8 dBm, sensibilidad −19 dBm, fibra 0.4 dB/km, cuatro conexiones de 0.6 dB, sin empalmes. Se exige margen mínimo 3 dB.

a) Selecciona el medio y calcula longitud instalada. (1 p)

b) Calcula pérdidas totales. (1 p)

c) Calcula presupuesto y potencia recibida. (1 p)

d) Calcula margen y justifica si cumple. (1 p)

## Pregunta 3 — Modbus RTU (4 puntos)

Servidor 3. Lee dos Input Registers desde 30005. Contienen 250 y 500. Usa 30001 como primera referencia. No se pide calcular el CRC completo.

a) Explica función y offset. (1 p)

b) Escribe la petición antes del CRC. (1 p)

c) Escribe la respuesta antes del CRC. (1 p)

d) Una lectura de seis registros usa query de 8 bytes y response de 17 bytes. ¿Cuántos bits seriales se transmiten entre ambas con 11 bits/carácter? ¿Por qué no basta ese tiempo de transmisión para calcular toda la transacción? (1 p)

## Pregunta 4 — PROFIBUS DP (4 puntos)

Se recibe una respuesta SD2 desde esclavo 03H a maestro 02H. FC = 08H. DATA_UNIT = `41 48 00 00 80` (caudal FLOAT32 + status).

a) Calcula LE, LEr y longitud total. (1 p)

b) Calcula el FCS y escribe la trama completa. (1 p)

c) Interpreta el status 80H según el perfil visto. ¿Un FCS correcto garantiza por sí solo una medida válida? (1 p)

d) Treinta y dos esclavos y un PLC deben cubrir 500 m a 1.5 Mbit/s. Usa máximo 200 m y 32 cargas por segmento. Explica por qué un segmento no sirve y propone cantidad mínima de segmentos y repetidores. (1 p)

## Pregunta 5 — AS-i y buses alimentados (4 puntos)

a) Necesitas 96 entradas y 66 salidas binarias usando módulos AS-i clásicos 4E/4S. Calcula módulos, verifica las 31 direcciones y determina salidas sobrantes. Se permite distribuir libremente las señales. (2 p)

b) Un segmento de proceso tiene fuente de 18 V/250 mA, ocho instrumentos de 20 mA, trunk de 500 m y resistencia de lazo 44 Ω/km. Concentra cargas al final y desprecia derivaciones. Calcula corriente y tensión final; verifica 9 V mínimos. (1.5 p)

c) ¿Ese cálculo demuestra por sí solo seguridad intrínseca? Justifica brevemente. (0.5 p)

---

## Solución y pauta de corrección

**1a.** RS-485 especifica la señal/interfaz eléctrica; Modbus las operaciones y el modelo de datos. **1b.** También influyen cantidad de datos/equipos, preparación, acceso, silencios y posibles reintentos. **1c.** El corte de un ramal afecta normalmente a esa estación; la falla del switch afecta a los nodos que dependen de él. **1d.** Token: maestros/estaciones activas, no esclavos. H1: LAS activo.

**2a.** Monomodo: las otras opciones no cubren directamente el recorrido bajo las restricciones. L = 1500×1.05 = **1575 m = 1.575 km**, menor que 2 km.

**2b.** Fibra 1.575×0.4 = 0.63 dB; conexiones 4×0.6 = 2.4 dB. Total = **3.03 dB**.

**2c.** B = −8−(−19) = **11 dB**. P_rec = −8−3.03 = **−11.03 dBm**.

**2d.** M = 11−3.03 = **7.97 dB** > 3 dB: cumple el modelo óptico.

**3a.** Input Registers → FC04; offset = 30005−30001 = **4 = 0004H**.

**3b.** `03 04 00 04 00 02`.

**3c.** 250 = 00FAH; 500 = 01F4H; byte count = 4. Cuerpo: `03 04 04 00 FA 01 F4`.

**3d.** (8+17)×11 = **275 bits**. Faltan preparación y tiempos de separación; también otros retardos si el modelo los contempla.

**4a.** DATA_UNIT = 5 bytes; LE = LEr = 3+5 = **08H**. Trama total: 8+6 = **14 bytes**.

**4b.** Suma = 2+3+8+65+72+128 = 278 = 256+22. FCS = 22 decimal = **16H**.

```text
68 08 08 68 02 03 08 41 48 00 00 80 16 16
```

Los últimos dos bytes coinciden en valor, pero tienen funciones distintas: primero FCS, después ED. No elimines uno.

**4c.** 80H → bits de calidad 10 → GOOD en ese perfil. El FCS verifica el telegrama; la calidad informa sobre la medida. Pueden no coincidir en «válido».

**4d.** 32+1 = 33 cargas; además 500 m > 200 m. Distancia exige techo(500/200) = **tres segmentos**, unidos por **dos repetidores**. Una distribución como 170/165/165 m y 10/11/11 esclavos permite cumplir ambos límites, contando repetidores.

**5a.** N_E = techo(96/4) = 24. N_S = techo(66/4) = 17. N = máximo(24,17) = **24 módulos**, menor o igual a 31. Capacidad de salida 24×4 = 96; sobran **30 salidas**.

**5b.** I = 8×20 = **160 mA = 0.160 A**, menor que 250 mA. R = 0.500×44 = 22 Ω. Caída = 0.160×22 = **3.52 V**. Tensión final = 18−3.52 = **14.48 V**, superior a 9 V.

**5c.** No: faltan las verificaciones y condiciones de equipos/circuito de la arquitectura de protección aplicable. Alimentación suficiente no equivale a certificación Ex i.

## Cómo usar tu resultado

Corrige por apartado y conserva crédito de procedimiento cuando la fórmula y las unidades sean correctas aunque exista un error aritmético posterior. Revisa prioritariamente el bloque que falló; no vuelvas a memorizar todo desde cero. Para avanzar con confianza, vuelve a resolver los apartados fallados sin mirar hasta explicar también la decisión final.
