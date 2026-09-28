# Lección 7. AS-i y FOUNDATION Fieldbus H1

Base: las **dos presentaciones de Sem7**. [Ruta](00_LEEME.md). Son buses con objetivos distintos: AS-i simplifica la conexión de sensores/actuadores; H1 permite instrumentación y control de proceso distribuido.

## A. AS-i: teoría antes de dimensionar

AS-i significa Actuator Sensor Interface. En el material se estudia el sistema clásico y sus versiones hasta 3.0, especialmente señales binarias. Un maestro consulta cíclicamente a los esclavos. El cable perfilado amarillo bifilar transporta datos y alimentación; sus conexiones por perforación del aislamiento simplifican el montaje. No es el par trenzado apantallado de PROFIBUS.

Un distribuidor **activo** permite incorporar señales de sensores convencionales al bus porque contiene la electrónica de comunicación. Un distribuidor pasivo proporciona conexiones para dispositivos que ya tienen la interfaz correspondiente. El hecho de conectar un sensor a un cable no le añade por sí solo inteligencia de protocolo.

La fuente AS-i acondiciona la alimentación y permite coexistir con la señal de datos. En las diapositivas se trabaja alrededor de 30 VDC y se cita 8 A como límite del troncal considerado; la corriente admisible del sistema real también depende del cable, fuente y conectores.

### Direcciones, versiones y cantidad de señales

El direccionamiento básico usa **5 bits**, que permiten 32 combinaciones (0–31); 0 se utiliza para asignación inicial, por lo que quedan 31 direcciones de operación. La frase «4 bits de dirección» de Sem7 AS-i p. 10 es una errata: 4 bits solo permiten 16 combinaciones. La misma presentación indica 5 bits en la tabla del telegrama de p. 25.

En direccionamiento extendido A/B se usan 1A–31A y 1B–31B: hasta 62 esclavos. [ifm, direccionamiento AS-i](https://www.ifm.com/us/en/us/learn-more/as-interface/system-integration-of-as-interface).

| Configuración estudiada | Esclavos | Entradas por esclavo | Salidas por esclavo | Capacidad total |
|---|---:|---:|---:|---|
| Clásica 4E/4S | 31 | 4 bits | 4 bits | 124 E + 124 S |
| Extendida A/B de V2.1, 4E/3S | 62 | 4 bits | 3 bits | 248 E + 186 S |

El material usa rótulos M0/M1 en algunos de estos esquemas. Para no confundir perfiles de maestro con capacidad de E/S del esclavo, expresa siempre versión, direccionamiento y cantidad de E/S. En V3.0 hay perfiles con otras capacidades y transferencias combinadas; no deduzcas que todo módulo A/B es siempre 4E/3S.

### Alcance y extensión

El caso básico usa 100 m de cable por segmento. Para el sistema convencional mostrado, dos repetidores permiten tres segmentos y 300 m; cada segmento requiere su fuente apropiada y el repetidor no ocupa una dirección de esclavo.

La presentación también muestra un extender, que separa maestro y red bajo restricciones específicas, y un extension plug, componente pasivo que permite mayores longitudes en una instalación compatible. Sus límites no son intercambiables con los del repetidor. No combines sin comprobar condiciones los «100», «200», «300» o «600 m» que aparecen en distintos esquemas.

### A1. Ejercicio resuelto: módulos y capacidad

Se requieren 160 entradas binarias y 90 salidas. Solo se ofrecen módulos V2.1 A/B de 4E/3S y se permite repartir libremente las señales entre ellos.

Para entradas:

\[
N_E=\lceil160/4\rceil=40
\]

Para salidas:

\[
N_S=\lceil90/3\rceil=30
\]

Como cada módulo aporta ambas capacidades:

\[
N=\max(40,30)=40
\]

No sumes 40 + 30: contarías dos veces módulos que pueden aportar entradas y salidas a la vez. Con 40 módulos hay 160 entradas y 120 salidas; sobran 30 salidas. Caben dentro de 62 direcciones. Falta verificar corriente, distribución física y perfil temporal para aprobar la red completa.

Si cada módulo consumiera 80 mA incluidos los dispositivos conectados, la demanda dada sería 40×80 = 3200 mA = 3.2 A. Una fuente de 4 A superaría esa demanda estática; no hemos agregado consumos que no figuren en el enunciado.

### A2. Cálculo de tiempos a mano

La velocidad aproximada indicada es 167 kbit/s y el tiempo de bit 6 μs:

\[
R\approx1/(6\times10^{-6})=166\,666.7\ \text{bit/s}\approx167\ \text{kbit/s}
\]

Sem7 AS-i pp. 25–26 muestra una llamada de maestro de 14 tiempos de bit y una respuesta de 7, más pausas. **Ejercicio propuesto:** adopta explícitamente dos tiempos de bit de pausa antes y después de la respuesta.

\[
t_{intercambio}=(14+2+7+2)(6\ \mu s)=25(6)=150\ \mu s
\]

Una suma ideal de 31 intercambios sería:

\[
31(150)=4650\ \mu s=4.65\ \text{ms}
\]

Para 62 intercambios: 62×150 = 9300 μs = 9.3 ms. Son **estimaciones del ejercicio con esas pausas**, no garantías universales. Las referencias habituales de 5 ms y 10 ms para los casos clásicos incorporan las condiciones del ciclo del sistema; perfiles analógicos y transacciones combinadas pueden requerir varios ciclos. La lámina muestra además una duración ilustrativa cercana a 153 μs: no debe sustituirse una pausa sin indicarlo.

Una transacción simple intercambia 4 bits de información por sentido; una combinada encadena llamadas/respuestas para transportar más información. La longitud física del telegrama no es igual a sus bits útiles.

### A3. Paridad en el telegrama

El esquema de Sem7 AS-i p. 25 muestra en la llamada: inicio 1 bit, control 1, dirección 5, información 5, paridad 1 y fin 1. La suma es **1+1+5+5+1+1 = 14 bits**. La transacción simple útil se describe con 4 bits de E/S por sentido; el campo de información de la llamada incluye funciones según el tipo de mensaje. La respuesta ocupa 7 bits: inicio 1, información 4, paridad 1 y fin 1. Distingue siempre bits útiles de longitud total del telegrama.

Para practicar **solo el cálculo de paridad par**, si los bits cubiertos antes del bit de paridad contienen cinco unos, el bit de paridad debe ser 1: habrá seis unos en total. Si ya contienen seis, será 0. Primero identifica en el formato cuáles son los bits cubiertos; no incluyas arbitrariamente los delimitadores. No confundas paridad con el CRC de Modbus.

## B. FOUNDATION Fieldbus H1

### Teoría: el dato puede viajar directamente entre bloques

H1 es un bus digital de proceso de 31.25 kbit/s, con señalización MBP y alimentación en el mismo par. Un Linking Device lo conecta con el sistema superior. El curso menciona HSE solo como parte de esa arquitectura; aquí nos concentramos en H1.

Un segmento tiene **trunk** (troncal), **spurs** (derivaciones), couplers, fuente/acondicionador y exactamente dos terminadores del segmento. No se añade un terminador al extremo de cada spur. La fuente debe presentar la impedancia adecuada para no absorber la señal de comunicación.

**LAS (Link Active Scheduler)** coordina el acceso y el calendario del enlace. Solo hay un LAS activo, aunque varios equipos pueden tener capacidad Link Master para asumir esa función.

- Comunicación programada: publicaciones periódicas de control dentro del macrocycle; publisher/subscriber.
- No programada: parámetros, diagnósticos, alarmas y gestión en los espacios previstos; puede emplear cliente–servidor.

Un macrocycle es el período de repetición de la planificación. No significa que cualquier mensaje enviado en cualquier momento tenga latencia cero.

### Bloques que debes diferenciar

| Bloque | Qué describe o hace |
|---|---|
| Resource Block, RB | Información y recursos generales del dispositivo |
| Transducer Block, TB | Interfaz con la medición o actuación física |
| Function Block, FB | Procesamiento o función de control normalizada |

Ejemplos FB: AI, AO, DI, DO y PID. Un AI del transmisor puede publicar hacia un PID ubicado en otro dispositivo y este actuar mediante AO. Eso es control distribuido en campo; el host no tiene que ejecutar siempre el PID.

DD describe el dispositivo y sus parámetros para la herramienta; CFF aporta información de capacidades/configuración; DEV_ID identifica el dispositivo. Interoperabilidad no significa ignorar compatibilidad y configuración.

### B1. Tres verificaciones físicas independientes

Para las condiciones de cable tipo A de la presentación:

\[
L_{total}=L_{trunk}+\sum L_{spur}\le1900\ \text{m}
\]

Además, cada spur debe respetar la longitud correspondiente al número de dispositivos. La tabla docente para un dispositivo por spur da: 1–12 → 120 m; 13–14 → 90 m; 15–18 → 60 m; 19–24 → 30 m; 25–32 → 1 m. Usa la tabla en su contexto, sin extrapolarla a otra arquitectura.

Corriente:

\[
I_{segmento}=\sum I_i<I_{fuente}
\]

Tensión:

\[
V_{equipo}=V_{fuente}-\Delta V_{trunk}-\Delta V_{spur};\qquad\Delta V=IR
\]

Cuando hay cargas distribuidas, cada tramo del troncal lleva la suma de corrientes aguas abajo. Multiplicar toda la corriente por todo el troncal es una aproximación conservadora si el enunciado permite concentrar cargas al extremo.

### B2. Ejemplo completo propuesto, con todos sus supuestos

Fuente de 24 V/350 mA; 12 instrumentos de 15 mA; trunk 500 m; doce spurs de 40 m; resistencia de **lazo** 44 Ω/km en todo el cable; mínimo de cada instrumento 9 V. Ignora consumos de couplers y sus caídas porque aquí se especifican como despreciables. Concentra conservadoramente toda la carga al final del trunk.

**1. Longitud total:**

\[
L_{total}=500+12(40)=980\ \text{m}<1900\ \text{m}
\]

**2. Spur:** doce instrumentos permiten hasta 120 m según la tabla; 40 < 120.

**3. Corriente:**

\[
I_T=12(15)=180\ \text{mA}=0.180\ \text{A}<350\ \text{mA}
\]

Reserva estática: 350 − 180 = 170 mA.

**4. Caída del trunk:**

\[
R_T=44(0.500)=22\ \Omega;\quad\Delta V_T=0.180(22)=3.96\ \text{V}
\]

**5. Caída del spur del instrumento más alejado:**

\[
R_s=44(0.040)=1.76\ \Omega;\quad\Delta V_s=0.015(1.76)=0.0264\ \text{V}
\]

El spur lleva la corriente de **su instrumento**, no la suma de los doce.

**6. Tensión recibida y decisión:**

\[
V_{equipo}=24-3.96-0.0264=20.0136\ \text{V}>9\ \text{V}
\]

Cumple longitud, corriente y tensión del modelo. No se concluye certificación para atmósfera explosiva a partir de esas tres cuentas. El curso introduce Entity y FISCO como conceptos para arquitecturas de seguridad intrínseca, sujetos a equipos y condiciones certificados.

## Comparación final del bloque

| Tecnología | Necesidad central | Física del caso | Acceso/organización | Cálculo característico |
|---|---|---|---|---|
| Modbus RTU | Lectura/escritura sencilla de objetos | Habitualmente RS-485 | Solicitud/respuesta | Offset, trama, CRC y polling |
| PROFIBUS DP | Periferia y control cíclico | RS-485 | Token entre maestros + consulta a esclavos | Segmentos, LE y FCS |
| PROFIBUS PA | Instrumentación de proceso alimentada por bus | MBP, 31.25 kbit/s | Integración DP/PA | Corriente y caída de tensión |
| AS-i clásico | Sensores y actuadores, especialmente binarios | Cable bifilar con datos y energía | Un maestro y polling | E/S, direcciones y tiempos de bit |
| FF H1 | Instrumentación y control distribuido | MBP, 31.25 kbit/s | LAS y publicaciones programadas | Longitud total, spurs, corriente y tensión |

**Pregunta de salida:** si un sistema necesita ejecutar un bloque PID en campo y publicar su entrada directamente a otro instrumento, ¿qué característica de H1 lo facilita? Respuesta: sus bloques funcionales distribuidos y la comunicación programada publisher/subscriber coordinada por LAS.
