# Lección 6. PROFIBUS DP y PA

Base: **Sem6**, **Sesión 3**, **Sesión 4** y **Preguntas Profibus**. [Ruta](00_LEEME.md).

## 1. Teoría: DP y PA dentro de una misma familia

DP atiende periferia descentralizada, E/S y accionamientos. Habitualmente usa RS-485, par trenzado apantallado y comunicación half-duplex. PA atiende instrumentación de proceso y usa MBP a 31.25 kbit/s, con alimentación y datos en el mismo par. Puede integrarse mediante DP/PA Coupler o DP/PA Link.

No elijas únicamente por velocidad. Una instrumentación alimentada por bus tiene necesidades distintas de una E/S rápida con alimentación local.

DPM1 es el maestro de clase 1 asociado al intercambio de proceso; DPM2 se emplea para ingeniería, parametrización y diagnóstico. El **token circula entre estaciones activas/maestros**. El maestro que lo posee consulta a sus esclavos; los esclavos no reciben token.

GSD describe capacidades de comunicación y módulos del equipo para la herramienta de ingeniería. No sustituye la dirección del nodo. El mismo equipo puede tener módulos que cambian la longitud de sus datos cíclicos.

DP-V0 aporta intercambio cíclico y diagnóstico básico; DP-V1 añade servicios acíclicos de parametrización y diagnóstico; DP-V2 añade funciones para necesidades como sincronización e intercambio entre esclavos. La tabla de Sem6 p. 19 repite texto en V2: conserva la distinción funcional, no esa repetición.

## 2. Dimensionamiento físico: dos límites independientes

Uno es la **cantidad de cargas por segmento** y otro la **longitud a la velocidad elegida**. Cumplir uno no asegura el otro.

Tabla usada en Sem6 p. 13 y Sesión 3 p. 2:

| Velocidad | Longitud máxima por segmento del caso |
|---|---:|
| 9.6 kbit/s | 1200 m |
| 187.5 kbit/s | 1000 m |
| 500 kbit/s | 400 m |
| 1.5 Mbit/s | 200 m |
| 12 Mbit/s | 100 m |

Es una tabla de puntos concretos, no una función para interpolar velocidades arbitrarias. Usa el cable, equipos y condiciones indicados. Las cantidades máximas de repetidores en cascada también dependen de su especificación.

Se trabaja con hasta **32 interfaces/cargas** por segmento y hasta **126 estaciones operativas** en la red, contando maestros y esclavos. Los repetidores ordinarios no necesitan dirección de estación, pero sus interfaces sí consumen carga en cada segmento. Direcciones operativas del curso: 0–125; 126 se reserva habitualmente para asignación inicial y 127 para broadcast/multicast. [PI, nodos y segmentos PROFIBUS](https://us.profinet.com/how-many-nodes-can-be-connected-on-a-profibus-network/).

### Ejemplo 1. 32 esclavos, un PLC, 500 m, 1.5 Mbit/s

**Por nodos:** 32 + 1 = 33, supera un segmento de 32 incluso antes de añadir repetidores.

**Por distancia:**

\[
N_{segmentos}\ge\left\lceil\frac{500}{200}\right\rceil=\lceil2.5\rceil=3
\]

Tres segmentos en cadena necesitan **dos repetidores**. Una distribución posible es 170 + 165 + 165 = 500 m y 10, 11 y 11 esclavos respectivamente.

| Segmento | Elementos que cargan ese segmento | Total |
|---|---|---:|
| 1 | 1 PLC + 10 esclavos + interfaz de R1 | 12 |
| 2 | Interfaz de R1 + 11 esclavos + interfaz de R2 | 13 |
| 3 | Interfaz de R2 + 11 esclavos | 12 |

Todos están por debajo de 32. Activa terminación en ambos extremos de **cada** segmento según la instalación. Has comprobado longitud y cargas, no solo contado repetidores.

Si aceptas dos segmentos de 250 m, la mayor velocidad de la tabla que cumple esa longitud es 500 kbit/s. No cumple 1.5 Mbit/s porque cada uno excede 200 m.

### Ejemplo 2. Por qué aparecen 124 esclavos

Con dos maestros y 126 estaciones disponibles:

\[
N_{esclavos}=126-2=124
\]

La distribución de Sem6 p. 15 es 29 + 30 + 30 + 30 + 5 = **124**. El texto «24» es una errata. Con un solo maestro el límite de estaciones daría 125 esclavos, sujeto a segmentación y demás restricciones. «124» no es un máximo universal independiente de la cantidad de maestros.

## 3. Telegramas: reconocer antes de calcular

| Tipo | Inicio hexadecimal | Contenido |
|---|---|---|
| SD1 | 10 | Sin DATA_UNIT; formato corto |
| SD2 | 68 | Datos de longitud variable |
| SD3 | A2 | Ocho bytes de datos fijos |
| SD4 | DC | Token |
| SC | E5 | Confirmación corta de un byte |

SC no tiene DA, SA, FCS y ED como SD1; su sentido depende del intercambio precedente. No identifiques SD1 exclusivamente como una solicitud: también puede existir una respuesta de ese formato.

```text
SD1: 10 DA SA FC FCS 16
SD2: 68 LE LEr 68 DA SA FC DATA_UNIT FCS 16
```

DA = destino; SA = origen. En una respuesta se invierten los roles respecto de la petición. El byte final 16H es el delimitador final, no una longitud ni un valor decimal 16.

En SD2:

\[
LE=LEr=3+N_{DATA\_UNIT}
\]

Los tres bytes son DA, SA y FC. La trama completa tiene LE + 6 bytes. No cuentes los delimitadores, los dos bytes LE/LEr, el FCS ni ED dentro de LE.

FCS = suma de **los valores de los bytes** desde DA hasta el final de DATA_UNIT, módulo 256. LE cuenta bytes; FCS suma sus valores. Son operaciones diferentes.

## 4. Caso de Sesión 4, resuelto íntegramente

Maestro 02H; esclavo 07H; caudal FLOAT32 + estado y temperatura FLOAT32 + estado. Los auxiliares indican 18.75, 45.5 y 80H como valor válido.

### Solicitud

```text
10 07 02 6D 76 16
```

Es SD1. Destino 07; origen 02. Verifica el FCS:

\[
07H+02H+6DH=7+2+109=118=76H
\]

El FCS coincide.

### Respuesta

```text
68 0D 0D 68 02 07 08 41 96 00 00 80 42 36 00 00 80 60 16
```

Separa antes de operar:

| Campo | Bytes | Significado |
|---|---|---|
| Inicio y longitudes | 68 0D 0D 68 | SD2, longitud repetida |
| DA, SA, FC | 02 07 08 | Hacia el maestro, desde esclavo 7, respuesta de datos |
| Primer valor | 41 96 00 00 | 18.75, según el formato dado |
| Primer estado | 80 | Calidad válida del perfil del ejercicio |
| Segundo valor | 42 36 00 00 | 45.5 |
| Segundo estado | 80 | Calidad válida |
| FCS y fin | 60 16 | Verificación y delimitación |

Cada variable ocupa 4 + 1 = 5 bytes. Dos variables: DATA_UNIT = 10 bytes.

\[
LE=1+1+1+10=13=0DH
\]

La trama entera tiene 13 + 6 = 19 bytes. Puedes contarlos en el telegrama.

Para el FCS convierte los términos no nulos:

\[
2+7+8+65+150+128+66+54+128=608
\]
\[
608=2(256)+96\Rightarrow FCS=96=60H
\]

Coincide. Las conversiones FLOAT32 se desarrollaron a mano en la lección 4; no se deducen sumando los cuatro bytes.

## 5. Ejercicio similar resuelto

Maestro 02H, esclavo 05H, un caudal de 12.5 m³/h representado por `41 48 00 00`, estado 80H, FC de respuesta 08H.

DATA_UNIT = 5 bytes. LE = 3 + 5 = 8 = 08H.

\[
FCS=(02+05+08+41+48+00+00+80)_H\bmod256
\]
\[
=2+5+8+65+72+128=280=256+24\Rightarrow18H
\]

```text
68 08 08 68 02 05 08 41 48 00 00 80 18 16
```

Si se añade el totalizado 3520.0 m³ = `45 5C 00 00` con estado 80H, los datos pasan a diez bytes. Se agregan 69 + 92 + 128 = 289 a la suma anterior:

\[
280+289=569=2(256)+57\Rightarrow39H
\]

La respuesta es:

```text
68 0D 0D 68 02 05 08 41 48 00 00 80 45 5C 00 00 80 39 16
```

Comprueba 3520 a mano: 3520 = 2048 + 1024 + 256 + 128 + 64 = 110111000000₂ = 1.10111₂×2¹¹. E = 138; al formar los campos FLOAT32 obtienes 455C0000H.

## 6. FC, extensiones de dirección y estado

Para los requests del material, FC utiliza bit 6 para indicar solicitud; bit 5 es FCB; bit 4 es FCV; los cuatro bits inferiores indican función base. Por ejemplo:

\[
6CH=0110\,1100_2
\]

Request = 1, FCB = 1, FCV = 0 y base 0CH. Con FCV activo y FCB alternando, aparecen 5CH y 7CH. Un reintento mantiene el FCB del intento anterior; no es una solicitud nueva.

6DH también puede descomponerse, pero su función base es 0DH. Sesión 4 lo da como parte del enunciado: úsalo para verificar el telegrama, no lo reemplaces por 6C para imitar otro ejemplo.

SAP significa Service Access Point, punto de acceso al servicio. DSAP identifica el servicio de destino y SSAP el de origen. En el intercambio cíclico básico no se transmiten estos bytes de extensión. En los servicios de las diapositivas aparecen, por ejemplo, 37H para asignar dirección, 38H/39H para leer entradas/salidas, 3AH para control global, 3BH para configuración, 3CH para diagnóstico, 3DH para parametrización y 3EH para comprobar configuración.

Cuando aparecen SAP, DA/SA pueden llevar su bit alto activado. En el ejemplo:

```text
68 06 06 68 83 82 6D 3C 3E 01 ED 16
```

83H indica dirección base 3 con extensión; 82H, dirección base 2 con extensión. Los bytes de SAP forman parte de DATA_UNIT y del FCS:

\[
131+130+109+60+62+1=493=256+237\Rightarrow EDH
\]

LE = 3 + 3 = 6. No elimines los bits altos de DA/SA al sumar FCS: se suman **los bytes transmitidos**.

Para el perfil de variables analógicas del ejercicio, los bits 7..6 del status indican calidad: 00 BAD, 01 UNCERTAIN, 10 GOOD; 11 corresponde a estados especiales del perfil. Así, 80H empieza por 10 y 47H por 01. Un FCS correcto dice que la verificación de la trama coincide; no convierte automáticamente una medida BAD en válida.

## 7. PA: datos y energía en el mismo cable

MBP emplea comunicación Manchester y alimentación por bus. Necesita una fuente/acondicionador apropiado, troncal, derivaciones y terminación. El número real de equipos puede estar limitado por corriente y caída de tensión antes de alcanzar el máximo de nodos.

**Caso de Sem6 pp. 46–47.** Fuente/acondicionador 18 V; trunk 700 m; resistencia de lazo 44 Ω/km; ocho transmisores de 12 mA y dos posicionadores de 16 mA. Calcula una estimación conservadora concentrando las cargas al final del troncal; no se dan caídas de spurs ni couplers.

\[
I_T=8(12)+2(16)=128\ \text{mA}=0.128\ \text{A}
\]
\[
R_{trunk}=44(0.700)=30.8\ \Omega
\]

La resistencia ya es de **lazo**, por lo que no se duplica.

\[
\Delta V=IR=0.128(30.8)=3.9424\ \text{V}
\]
\[
V_{lejano}=18-3.9424=14.0576\ \text{V}>9\ \text{V}
\]

Margen sobre el mínimo del ejercicio: 14.0576 − 9 = 5.0576 V. Cumple la comprobación simplificada de tensión. Para comprobar corriente admisible falta la capacidad de la fuente.

Esto **no demuestra seguridad intrínseca**. PA no es Ex i automáticamente. La semana 6 explica que la energía y las características del sistema deben ser compatibles con la protección empleada. No memorices los valores «típicos» de una diapositiva como límites universales de certificación.

## 8. Lo que debes poder hacer sin ayuda

Distribuir cargas por segmento; usar una tabla de distancia/velocidad; identificar SD1/SD2; intercambiar origen y destino en una respuesta; contar LE; sumar FCS; distinguir valor y estado; calcular I, R, caída y tensión disponible. El [cuaderno](09_practica.md) contiene problemas nuevos para cada habilidad.
