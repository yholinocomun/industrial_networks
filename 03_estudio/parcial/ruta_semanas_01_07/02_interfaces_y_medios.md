# Lección 2. Convertir una necesidad del proceso en un enlace viable

Base: **Sem2, pp. 2–66** y apuntes existentes de semana 2. [Ruta](00_LEEME.md).

Esta lección tiene tres bloques. Estudia cada uno por separado: señales analógicas; RS-485 y tiempo de actualización; cobre y fibra.

## A. Señales analógicas

### Teoría: representar una magnitud mediante otra

Un transmisor convierte una variable física en una señal eléctrica. Si 0–6 bar se representan mediante 0–10 V, 0 bar corresponde a 0 V y 6 bar a 10 V. Una presión intermedia ocupa la misma fracción del rango eléctrico.

La regla de escalamiento lineal es:

\[
X=X_{min}+\frac{S-S_{min}}{S_{max}-S_{min}}(X_{max}-X_{min})
\]

La fracción indica qué parte del intervalo has recorrido. Sirve para tensión o corriente. En 4–20 mA, el intervalo útil tiene **16 mA**, no 20 mA. El extremo inferior distinto de cero ayuda a distinguir el cero de proceso de ciertas pérdidas de señal; los umbrales exactos de diagnóstico dependen del equipo.

Una señal 0–10 V se mide respecto a una referencia. La salida tiene resistencia equivalente, el cable tiene resistencia y la entrada carga a la fuente. Además, el ruido y diferencias entre referencias pueden introducir errores que no aparecen en el divisor resistivo.

En 4–20 mA la corriente se conserva en el lazo mientras haya tensión suficiente para vencer las caídas. No significa que pueda emplearse cualquier resistencia o longitud. El alcance depende también de la capacidad de alimentación del lazo.

### A1. Escalamiento resuelto

Para 0–2500 kPa ↔ 0–10 V y una lectura de 6.4 V:

\[
P=0+\frac{6.4-0}{10-0}(2500-0)=0.64(2500)=1600\ \text{kPa}
\]

Para 0–6 bar ↔ 0–10 V, la salida ideal a 4.2 bar es:

\[
V=\frac{4.2}{6}(10)=7.0\ \text{V}
\]

**Ejercicio análogo con corriente.** 0–10 bar ↔ 4–20 mA; lectura de 12 mA:

\[
P=\frac{12-4}{20-4}(10)=\frac8{16}(10)=5\ \text{bar}
\]

No uses 12/20: 4 mA representan el comienzo de la escala, no una presión positiva de ese rango.

### A2. Error por carga y cable: caso de las diapositivas

Datos: salida 0–10 V, rango 0–6 bar, R_out = 50 Ω, R_in = 1 MΩ, cable de 18 m, resistencia de **cada conductor** 55 Ω/km. Error admisible: 0.2 % del fondo de escala (FS). Base: Sem2 pp. 12–19.

**1. Dibuja el circuito equivalente:** fuente V_s → R_out → cable de ida y retorno → R_in. La tensión que interesa es la que cae en R_in.

**2. Cuenta ambos conductores.**

\[
L=18/1000=0.018\ \text{km}
\]
\[
R_c=2Lr=2(0.018)(55)=1.98\ \Omega
\]

Si el dato ya fuese «resistencia de lazo», no volverías a multiplicar por 2.

**3. Calcula la tensión recibida a fondo de escala.**

\[
V_{AI}=V_s\frac{R_{in}}{R_{out}+R_c+R_{in}}
\]
\[
V_{AI}=10\frac{1\,000\,000}{50+1.98+1\,000\,000}\approx9.9994802\ \text{V}
\]

**4. Convierte la diferencia a error de fondo de escala.**

\[
\Delta V=10-9.9994802\approx0.0005198\ \text{V}
\]
\[
E_{FS}=\frac{0.0005198}{10}(100)\approx0.005198\%\ FS
\]

Como 0.005198 % < 0.2 %, **el error resistivo calculado cumple**. No has demostrado aún que el ruido real sea aceptable. Para aprobar el conjunto, también necesitas condiciones de instalación y referencia adecuadas.

**5. Comprueba la lectura a 4.2 bar.** La fuente intenta producir 7 V:

\[
V_{AI}=7\frac{1\,000\,000}{1\,000\,051.98}\approx6.9996362\ \text{V}
\]

Es coherente que sea ligeramente menor a 7 V.

**Por qué la pérdida es pequeña:** R_in es muy grande comparada con R_out + R_c. Circula muy poca corriente y las caídas en cable y salida son pequeñas.

### A3. Ruido: un cálculo distinto

Una perturbación de 50 mV sobre una señal 0–10 V da:

\[
50\ \text{mV}=0.050\ \text{V};\quad E=\frac{0.050}{10}(100)=0.5\%\ FS
\]

Si representa 0–2500 kPa:

\[
\Delta P=0.005(2500)=12.5\ \text{kPa}
\]

Una resistencia de cable aceptable no elimina este error. En el caso de clase se propone par trenzado apantallado y separación de potencia. La distancia de separación citada allí es una condición del ejemplo, no una regla universal de instalación.

## B. Interfaces seriales y tiempo de actualización

### Teoría: quién transmite y qué mide el receptor

| Modo | Qué permite | Ejemplo del curso |
|---|---|---|
| Simplex | Solo un sentido | Envío unidireccional de información |
| Half-duplex | Ambos sentidos por turnos | RS-485 de dos hilos |
| Full-duplex | Ambos sentidos simultáneos | Ethernet conmutado en full-duplex |

RS-232 es punto a punto y mide señales respecto a tierra. RS-485 permite un bus multipunto y mide una **diferencia de tensiones**. RS-422 también es diferencial, pero en el esquema introductorio se considera un transmisor hacia varios receptores.

Con la convención V_AB = V_A − V_B, si V_A = 3 V y V_B = 1 V, la diferencia es 2 V. Si el mismo ruido suma 0.4 V a ambos, queda 3.4 − 1.4 = 2 V. Ese rechazo de perturbaciones comunes explica su robustez. Tiene límites: el rango de modo común del receptor también debe respetarse. La nomenclatura A/B y su asociación lógica se verifica en el fabricante.

Para RS-485 clásico se trabaja con 32 cargas unitarias por segmento. No conviertas ese dato en una regla de «32 esclavos»: cuentan también maestro y otras interfaces según su carga. Algunos equipos modernos tienen cargas fraccionarias, pero en los problemas usa las condiciones dadas.

El bus debe mantener un recorrido lineal, derivaciones cortas y terminación adecuada en los extremos. El valor se adapta al cable y a la tecnología: no transfieras automáticamente los 120 Ω habituales de ejemplos RS-485 a la red de terminación específica de PROFIBUS.

### B1. Teoría temporal antes de calcular

En polling secuencial, el maestro pregunta a un equipo, espera su respuesta y luego consulta al siguiente. El tiempo total incluye transmisión, preparación y separaciones entre tramas.

Un byte de datos tiene 8 bits. Un **carácter serial completo** puede ocupar más: en los ejercicios RTU, 1 start + 8 datos + 1 paridad + 1 stop = 11 bits. Sin paridad, la configuración de referencia 8N2 también suma 11.

\[
t_{tx}=\frac{N_{bytes}\,11}{R}\quad\text{en segundos si R está en bit/s}
\]

Hasta 19 200 bit/s:

\[
t_{3.5}=3.5\frac{11}{R}
\]

Por encima de 19 200 bit/s, la guía Modbus recomienda 1.750 ms. No son 1750 ms. [Guía oficial Modbus, §2.5.1.1](https://www.modbus.org/file/secure/modbusoverserial.pdf).

En el modelo de la semana 2, la preparación empieza al terminar la petición y se solapa con el silencio obligatorio:

\[
t_{equipo}=t_q+\max(t_p,t_{3.5})+t_r+t_{3.5}
\]

No sumes t_p + t_3.5 entre petición y respuesta si transcurren a la vez. Sí incluye el silencio después de la respuesta antes de la siguiente consulta. El modelo corresponde a rondas continuas; no incluye reintentos ni retardos adicionales del programa PLC.

### B2. Caso de clase: 12 controladores y límite de 200 ms

Petición 8 bytes; respuesta 17 bytes; preparación 3 ms. Base: Sem2 pp. 26–33.

\[
N_q=8(11)=88\ \text{bits};\qquad N_r=17(11)=187\ \text{bits}
\]

**A 19.2 kbit/s:**

\[
t_q=88/19200=0.00458333\ \text{s}=4.58333\ \text{ms}
\]
\[
t_r=187/19200=9.73958\ \text{ms};\quad t_{3.5}=3.5(11/19200)=2.00521\ \text{ms}
\]
\[
t_{equipo}=4.58333+3+9.73958+2.00521=19.32812\ \text{ms}
\]
\[
T_{ronda}=12(19.328125)=231.9375\ \text{ms}>200\ \text{ms}
\]

No cumple tiempo, aunque la distancia y la cantidad de nodos pudieran cumplir.

**A 38.4 kbit/s:**

\[
t_q=88/38400=2.29167\ \text{ms};\quad t_r=187/38400=4.86979\ \text{ms}
\]
\[
t_{equipo}=2.29167+\max(3,1.750)+4.86979+1.750=11.91146\ \text{ms}
\]
\[
T_{ronda}=12(11.911458\ldots)=142.9375\ \text{ms}
\]
\[
M_t=200-142.9375=57.0625\ \text{ms}
\]

Cumple el modelo temporal. Conserva varios decimales durante el cálculo y redondea al final.

**Comparación a 9600 bit/s:** t_q = 9.16667 ms, t_r = 19.47917 ms y t_3.5 = 4.01042 ms. Ahora el silencio es mayor que la preparación: t_equipo = 36.66667 ms; doce equipos requieren 440 ms. Esto demuestra para qué sirve el máximo de la fórmula.

## C. Cobre y fibra

### Teoría: medio, conector y equipo no son lo mismo

El cable transporta la señal. El conector permite unirlo. El transceptor genera y recibe la señal física. El switch conecta enlaces y reenvía tramas. Un repetidor regenera una señal para prolongar un medio dentro de las reglas del sistema.

RJ45 es habitual en cobre y gabinetes; M12 aporta fijación mecánica apropiada para muchas conexiones de campo. LC es un conector óptico. Un slot SFP necesita un transceptor compatible: velocidad, tipo de fibra, longitud de onda y conector deben coincidir.

100BASE-TX usa dos pares; 1000BASE-T usa cuatro. En los canales convencionales de los casos se exige un máximo de 100 m por enlace. No confundas MHz de la categoría del cable con Mbit/s de información.

En la clasificación mecánica de la presentación: tipo A para instalación fija; B para flexión ocasional; C para condiciones de movimiento más exigentes; R para robótica/torsión. Revisa la especificación concreta. SF/UTP describe apantallamiento global y pares sin pantalla individual; «UTP con apantallamiento» sin aclarar la designación es confuso.

Fibra multimodo y monomodo necesitan ópticas compatibles. Un alcance de 550 m o 10 km pertenece a una combinación especificada de óptica y medio. OS2 identifica la fibra; por sí solo no asegura que la cubierta del cable sea apta para exterior.

La fibra evita que la **señal óptica** sea afectada por EMI y permite aislamiento entre interfaces. La construcción del cable y sus elementos metálicos, si existen, se evalúan por separado. La fibra convencional no transporta energía como un enlace PoE.

### C1. Longitud y tasa: ejemplo corto de Sem2 pp. 41–44

Ruta 72 m, reservas 4 m en cada gabinete y patch cords 4 m:

\[
L=72+4+4+4=84\ \text{m}<100\ \text{m}
\]

Margen de longitud: 100 − 84 = 16 m. Para 16 bytes de entrada y 32 de salida cada 4 ms:

\[
R_{entrada}=16(8)/0.004=32\,000\ \text{bit/s}=0.032\ \text{Mbit/s}
\]
\[
R_{salida}=32(8)/0.004=64\,000\ \text{bit/s}=0.064\ \text{Mbit/s}
\]

Ambos valores son pequeños frente a 100 Mbit/s. Es una comprobación de **payload**, no una prueba completa de comportamiento temporal de PROFINET. En full-duplex cada dirección tiene su propia capacidad.

### C2. Teoría de potencia óptica

Piensa en un transmisor que entrega cierta potencia. La fibra, conexiones y empalmes consumen parte del presupuesto disponible. El receptor necesita un mínimo para interpretar la señal.

- dBm: nivel de potencia referido a 1 mW.
- dB: diferencia o relación expresada logarítmicamente; aquí la usamos para pérdidas y margen.
- Sensibilidad: mínima potencia requerida según la especificación.
- Presupuesto: potencia mínima transmitida menos sensibilidad.
- Margen: presupuesto menos las pérdidas y penalizaciones consideradas.

Con cantidades negativas, −13 dBm es **mayor potencia** que −20 dBm.

\[
A_f=\alpha L;\quad A_T=\alpha L+N_ca_c+N_sa_s
\]
\[
B=P_{TX,min}-P_{sens};\quad P_{rec}=P_{TX,min}-A_T;\quad M=B-A_T
\]

Si se exige margen mínimo M_req, comprueba M ≥ M_req. Un margen apenas positivo no equivale a cumplir un requisito de 3 dB.

### C3. Enlace óptico de 1200 m, resuelto

Base: Sem2 pp. 53–66. Datos: reserva 5 %, OS2 con 0.4 dB/km, cuatro conexiones de 0.75 dB, sin empalmes; transmisión mínima −9.5 dBm; sensibilidad −20 dBm; margen requerido 3 dB. Óptica monomodo disponible: 10 km; multimodo disponible: 550 m. Se prohíben equipos intermedios.

**1. Selección.** Un solo enlace de cobre de 100 m no cubre el recorrido. La opción multimodo de 550 m tampoco. Continúa la combinación monomodo compatible. Para ópticas dúplex convencionales necesitas dos fibras activas; con otro par de reserva, cable 4F. El par de reserva no crea por sí mismo redundancia operativa.

**2. Longitud instalada.**

\[
L=1200(1.05)=1260\ \text{m}=1.26\ \text{km}
\]

**3. Pérdidas.**

\[
A_f=0.4(1.26)=0.504\ \text{dB}
\]
\[
A_c=4(0.75)=3.0\ \text{dB};\quad A_T=0.504+3=3.504\ \text{dB}
\]

**4. Presupuesto, recepción y margen.**

\[
B=-9.5-(-20)=10.5\ \text{dB}
\]
\[
P_{rec}=-9.5-3.504=-13.004\ \text{dBm}
\]
\[
M=10.5-3.504=6.996\ \text{dB}>3\ \text{dB}
\]

Cumple distancia y presupuesto bajo los datos dados. Los 0.75 dB corresponden a cada evento de conexión de este problema; no son una constante universal de LC.

**5. Propagación.** Con índice de grupo n_g = 1.466 y c ≈ 3×10⁸ m/s:

\[
t_{prop}=\frac{Ln_g}{c}=\frac{1260(1.466)}{3\times10^8}=6.1572\ \mu\text{s}\approx6.16\ \mu\text{s}
\]

La diapositiva usa 1200 m para este último cálculo y obtiene unos 5.87 μs. Aquí usamos los 1260 m instalados, de manera coherente con las pérdidas. Propagación no es lo mismo que tiempo de transmitir una trama ni latencia total.

**Nota sobre cobre con reserva.** La diapositiva estima 12 tramos y 11 switches intermedios con los 1200 m nominales. Si todos los 1260 m reservados quedan instalados, serían al menos techo(1260/100) = 13 tramos y 12 switches. En ambos casos queda descartado por la prohibición de equipos intermedios.

## Comprueba comprensión

1. ¿Por qué una entrada de alta impedancia reduce el error en 0–10 V?
2. ¿Por qué no calculamos una trama RTU de 8 bytes como 64 bits en el enlace serial del ejercicio?
3. ¿Qué tiempos se solapan en la fórmula de polling?
4. ¿Puede una fibra de 2 km fallar con un SFP nominalmente de 10 km?
5. ¿Qué significa un margen óptico de 0 dB?

Respuestas: 1) consume poca corriente. 2) hay start, paridad/paradas. 3) preparación y silencio después de la petición, según el modelo adoptado. 4) sí, por pérdidas, incompatibilidad u otras condiciones. 5) queda justo en el umbral del modelo, sin reserva.

Continúa con los ejercicios 4–11 del [cuaderno](09_practica.md).
