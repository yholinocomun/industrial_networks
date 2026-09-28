# Lección 5. Construir e interpretar Modbus RTU

Base: **Sem5, pp. 2–41**. Requiere las conversiones de la lección 4. [Ruta](00_LEEME.md).

## 1. Teoría: una pregunta precisa a una memoria lógica

El cliente pregunta a un servidor por un objeto concreto. Para que la petición tenga sentido deben coincidir servidor, tabla de datos, operación, dirección y cantidad. Un registro es una casilla lógica de 16 bits; su significado lo define el mapa del equipo. Puede contener temperatura escalada, estado, parte de un FLOAT32 u otra información.

| Objeto | Tamaño | Acceso lógico | Lectura | Escritura habitual |
|---|---|---|---|---|
| Coil | 1 bit | Lectura/escritura | FC01 | FC05, FC15 |
| Discrete Input | 1 bit | Lectura | FC02 | — |
| Input Register | 16 bits | Lectura | FC04 | — |
| Holding Register | 16 bits | Lectura/escritura | FC03 | FC06, FC16 |

Los números de función de la última tabla están en **decimal**. FC15 se envía como **0F**; FC16 como **10**. Las funciones 1 a 6 coinciden visualmente en ambas bases.

Un Holding Register puede representar una medida; el nombre no significa que siempre sea una salida física. La variable y su acceso deben obtenerse del mapa real.

## 2. Direcciones: el error más frecuente

Hay tres números distintos:

1. Dirección del **servidor**, por ejemplo 5.
2. Referencia convencional de un **objeto**, por ejemplo 40108.
3. Dirección de datos u **offset transmitido**, por ejemplo 107.

Si el manual usa la convención tradicional:

\[
offset=40108-40001=107=006BH
\]

Si el manual ya entrega un offset 25, transmites 0019H; **no le restas 1 otra vez**. En la referencia de seis dígitos del ejercicio Schneider:

\[
405250-400001=5249=1481H
\]

No elijas una base por apariencia; identifica la convención del documento.

Los servidores seriales individuales utilizan direcciones 1–247; 0 se reserva para broadcast de escritura sin respuesta. La dirección broadcast no sirve para pedir que todos devuelvan sus medidas a la vez.

## 3. Formato de una trama RTU

```text
Dirección del servidor | Código de función | Datos de la operación | CRC bajo | CRC alto
       1 byte         |       1 byte      |      variable         |  1 byte  |  1 byte
```

PDU = función + datos. ADU RTU = dirección + PDU + CRC. Los silencios delimitan tramas, pero no son bytes que debas añadir al escrito hexadecimal.

En lecturas de registros FC03/04, la petición lleva dirección inicial y cantidad, ambas de dos bytes. La respuesta lleva **cantidad de bytes**, seguida por los valores. Dos registros implican cuatro bytes de datos, no dos.

### Ejemplo de lectura, primero sin CRC

Lee dos Holding Registers desde 40001 del servidor 1.

| Campo | Razonamiento | Bytes |
|---|---|---|
| Servidor | Dirección 1 | 01 |
| Función | Holding Registers | 03 |
| Inicio | 40001 − 40001 = 0 | 00 00 |
| Cantidad | Dos registros | 00 02 |

Mensaje que se verifica: **01 03 00 00 00 02**.

Si los valores fueran 1234H y 00FAH, la respuesta antes del CRC sería:

```text
01 03 04 12 34 00 FA
      ↑ cuatro bytes de valores
```

La respuesta no repite necesariamente la dirección inicial. La relación con la solicitud permite interpretar qué registros se están devolviendo.

## 4. CRC a mano, sin una página de cálculo

CRC no es la suma simple usada en el FCS de PROFIBUS. Es una operación de desplazamientos y XOR sobre dirección, función y datos.

El procedimiento que reproduce CRC-16/MODBUS es:

1. Escribe CRC = FFFFH.
2. Haz XOR del siguiente byte con el byte bajo del CRC.
3. Mira el bit que va a salir por la derecha (si el valor es impar, es 1).
4. Desplaza una posición a la derecha. Si salió 1, haz XOR con A001H; si salió 0, no lo hagas.
5. Repite el paso anterior **ocho veces por byte**.
6. Continúa con el siguiente byte usando el CRC acumulado.
7. Al terminar, transmite primero el byte bajo y después el alto.

Esta regla y el orden de transmisión están en la [guía oficial de Modbus serial, §2.5.1.2 y apéndice B](https://www.modbus.org/file/secure/modbusoverserial.pdf).

### Primera iteración explicada

Con el primer byte 01:

\[
FFFF\oplus0001=FFFE
\]

FFFE es par: desplaza → 7FFF. Ahora 7FFF es impar: desplaza → 3FFF y aplica XOR:

\[
3FFF\oplus A001=9FFE
\]

Continúa así ocho veces. No sumes A001: es XOR.

### Tabla completa: petición 01 03 00 00 00 02

Cada columna es un byte sucesivo. «Tras XOR» usa el CRC final de la columna anterior. Cada fila 1–8 ya incluye el XOR con A001 cuando corresponde. Todos los valores son hexadecimales.

| Etapa | Byte 01 | Byte 03 | Byte 00 | Byte 00 | Byte 00 | Byte 02 |
|---|---|---|---|---|---|---|
| CRC que llega | FFFF | 807E | 2140 | F020 | D8F1 | 8419 |
| Tras XOR | FFFE | 807D | 2140 | F020 | D8F1 | 841B |
| 1 | 7FFF | E03F | 10A0 | 7810 | CC79 | E20C |
| 2 | 9FFE | D01E | 0850 | 3C08 | C63D | 7106 |
| 3 | 4FFF | 680F | 0428 | 1E04 | C31F | 3883 |
| 4 | 87FE | 9406 | 0214 | 0F02 | C18E | BC40 |
| 5 | 43FF | 4A03 | 010A | 0781 | 60C7 | 5E20 |
| 6 | 81FE | 8500 | 0085 | A3C1 | 9062 | 2F10 |
| 7 | 40FF | 4280 | A043 | F1E1 | 4831 | 1788 |
| 8 | 807E | 2140 | F020 | D8F1 | 8419 | 0BC4 |

Resultado numérico: **0BC4H**. Byte bajo C4; byte alto 0B. Trama final:

```text
01 03 00 00 00 02 C4 0B
```

Si te dan el CRC en el examen, primero verifica si lo presentan como **valor numérico** o como **dos bytes ya ordenados para transmisión**. Esa diferencia aparece en la foto 2 y se resuelve en la lección 8.

## 5. Tiempo y errores

Una trama debe transmitirse de manera continua. Para las velocidades bajas, una separación interna superior a 1.5 caracteres indica una trama incompleta según el procedimiento RTU. Entre tramas se requiere al menos 3.5 caracteres. A velocidades superiores a 19.2 kbit/s se recomiendan los tiempos fijos de 750 μs y 1.750 ms.

El polling ordena el acceso, pero no basta para prometer cualquier plazo. Preparación, timeouts, reintentos y carga de programa influyen en el tiempo de actualización. Los cálculos de la lección 2 son válidos bajo sus supuestos explícitos.

Cuando la operación no se puede ejecutar, puede recibirse una **excepción**: FC_error = FC OR 80H. Por ejemplo 03 → 83. Código 01: función ilegal; 02: dirección ilegal; 03: valor ilegal; 04: falla del dispositivo. Un error CRC o ausencia de respuesta no es lo mismo que una respuesta válida con código de excepción.

## 6. Escritura de un registro, paso a paso

Ejemplo de Sem5 pp. 36–38: servidor 126, offset **ya dado** 60006, escribir el valor 1 para cambiar una tarifa.

1. Servidor: 126 = 7×16 + 14 → 7EH.
2. Función: Write Single Register → 06.
3. Dirección: 60006 = 14×4096 + 10×256 + 6×16 + 6 → EA66H.
4. Valor: 1 → 00 01.

Antes del CRC:

```text
7E 06 EA 66 00 01
```

Si se entrega como dato el CRC numérico C297H del ejemplo, se añade **97 C2**. La respuesta normal de FC06 hace eco de dirección y valor; tiene esos mismos campos. Una excepción por valor no permitido tendría cuerpo `7E 86 03`, con su propio CRC.

## 7. Escritura de varios registros

Ejemplo de Sem5 pp. 39–41: servidor 5, referencias 405250–405252, valores 6002, 0 y 2. El fabricante exige escribirlos juntos.

\[
offset=405250-400001=5249=1481H
\]
\[
N=3\Rightarrow cantidad=0003H;\quad byte\ count=2(3)=6=06H
\]
\[
6002=1(4096)+7(256)+7(16)+2=1772H
\]

FC16 decimal = **10H**. Estructura antes de verificar:

```text
05 10 14 81 00 03 06 17 72 00 00 00 02
│  │  inicio │cantidad│  │      valores
│  │                 byte count
│  función
servidor
```

La respuesta normal antes del CRC es `05 10 14 81 00 03`: confirma inicio y cantidad. No repite los seis bytes escritos. Practica primero el cuerpo; si el ejercicio exige CRC, utiliza exactamente el algoritmo anterior con todos los bytes del cuerpo. Los CRC de solicitud y respuesta son independientes.

## 8. Lista de comprobación en papel

Antes de dar por terminada una trama, recorre estas preguntas: ¿servidor correcto?, ¿tipo de objeto correcto?, ¿función en hexadecimal?, ¿referencia u offset?, ¿cantidad de registros o de bytes?, ¿orden de los bytes del valor?, ¿CRC calculado sobre el cuerpo correcto?, ¿CRC bajo primero?

**Prueba rápida.** Servidor 5, Holding Registers 40108–40109: el cuerpo correcto es `05 03 00 6B 00 02`. Si un manual dice offset 25, el inicio es `00 19`. Una lectura de tres registros lleva `06` como byte count en la respuesta. Una operación de escribir varios registros usa `10`, no `16`, como byte de función.

La [lección 8](08_examenes_e_imagenes.md) resuelve completa la lectura RTU de las fotos, incluida la verificación de ambos CRC.
