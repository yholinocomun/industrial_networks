# Lección 4. Capas de comunicación y números dentro de una trama

Base: **Sem4**, más las representaciones que requieren Sem5 y Sem6. Las conversiones son herramientas para resolver los ejercicios del alcance, no un protocolo adicional. [Ruta](00_LEEME.md).

## 1. Teoría: separar tareas

Enviar «la presión vale 5» requiere representar el número, acordar su significado, dirigir el mensaje y producir una señal física. OSI permite separar esas tareas.

| Capa | Función que debes reconocer | Referencia del curso |
|---|---|---|
| 7 Aplicación | Operaciones y significado del intercambio | Modbus, funciones de aplicación PROFIBUS, CIP |
| 6 Presentación | Representación, conversión y codificación de datos | Formatos; no todos se implementan como una capa separada |
| 5 Sesión | Organización del diálogo | Sesiones entre aplicaciones |
| 4 Transporte | Comunicación extremo a extremo entre procesos | TCP o UDP, con servicios diferentes |
| 3 Red | Direccionamiento lógico y encaminamiento entre redes | IP |
| 2 Enlace | Tramas, acceso al medio y detección de errores de enlace | FDL, Ethernet MAC |
| 1 Física | Señales, interfaces y medio | RS-485, PHY Ethernet, MBP |

Un switch Ethernet convencional trabaja principalmente en capa 2; un repetidor en física; un router encamina en capa 3. Un protocolo industrial puede abarcar varias funciones. OSI es un modelo, no la obligación de que cada producto implemente siete módulos independientes.

La pila simplificada Modbus RTU es aplicación Modbus → encuadre serial RTU → RS-485. No necesita añadir TCP/IP a ese enlace. En el panorama de semana 4, Modbus TCP utiliza TCP/IP sobre Ethernet, EtherNet/IP usa CIP y PROFINET ofrece mecanismos industriales sobre Ethernet. No desarrollaremos aquí sus mensajes particulares.

DeviceNet/CAN, OPC UA, MQTT, HTTP y los protocolos inalámbricos se mencionan en las diapositivas como familias y aplicaciones: reconoce campo, integración vertical y monitoreo remoto. La mención no obliga a estudiar formatos de trama que no se explican en esas semanas.

**Precisión:** Modbus TCP estándar no es simplemente la trama RTU completa colocada en TCP; la PDU se transporta con un encabezado distinto. Conserva la distinción de capas y deja ese formato para cuando corresponda.

## 2. Antes de hexadecimal: tamaños

- 1 bit: un 0 o un 1.
- 1 byte: 8 bits.
- 1 dígito hexadecimal: 4 bits.
- 2 dígitos hexadecimales: 1 byte.
- 1 registro Modbus: 16 bits = 2 bytes.
- FLOAT32: 32 bits = 4 bytes, normalmente dos registros Modbus.

Cuando una trama muestra `10`, normalmente son dígitos hexadecimales: 10H equivale a 16 decimal. Indica la base: H o 0x para hexadecimal.

## 3. Hexadecimal a mano

| Hex | Binario | Hex | Binario |
|---|---|---|---|
| 0 | 0000 | 8 | 1000 |
| 1 | 0001 | 9 | 1001 |
| 2 | 0010 | A | 1010 |
| 3 | 0011 | B | 1011 |
| 4 | 0100 | C | 1100 |
| 5 | 0101 | D | 1101 |
| 6 | 0110 | E | 1110 |
| 7 | 0111 | F | 1111 |

**Decimal → hexadecimal: 371.** Divide entre 16 y conserva los restos:

\[
371=23(16)+3;\quad23=1(16)+7;\quad1=0(16)+1
\]

Lee los restos al revés: 173H. Para un registro de dos bytes, escribe **01 73**.

Comprueba: 1×256 + 7×16 + 3 = 256 + 112 + 3 = 371.

**Otro valor: 120.** 120 = 7×16 + 8, por tanto 78H. En dos bytes: **00 78**.

**Binario → hexadecimal.** 0110 1101₂ = 6DH. Para interpretar bits de control, deja cada grupo de cuatro visible.

## 4. Sumas y módulo 256

En el FCS de los telegramas PROFIBUS del curso se suman bytes y se conserva el byte menos significativo. Puedes convertir todo a decimal o sumar en hexadecimal.

Ejemplo:

\[
07H+02H+6DH=7+2+109=118=76H
\]

Si una suma da 260H:

\[
260H=2(256)+6(16)=608
\]
\[
608=2(256)+96\Rightarrow608\bmod256=96=60H
\]

Se elimina la parte que corresponde a múltiplos de 256. No dividas entre 256 y conserves el cociente.

## 5. XOR, que necesitaremos para CRC

XOR compara bits: iguales producen 0; distintos producen 1. No tiene llevadas.

| a | b | a XOR b |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Ejemplo: FFFFH XOR 0001H = FFFEH. Solo cambia el último bit.

Un desplazamiento lógico a la derecha elimina el bit menos significativo e introduce un cero por la izquierda: FFFEH → 7FFFH. Si el valor era impar, el bit que sale era 1. Esa observación facilita el algoritmo manual de CRC.

## 6. FLOAT32 desde el principio

Las diapositivas y Sesión 4 usan IEEE-754. Para números normales:

\[
x=(-1)^s\,(1+f)\,2^{E-127}
\]

Hay **1 bit de signo, 8 de exponente con sesgo 127 y 23 de fracción**. El 1 inicial del número normalizado no se almacena. En estos ejercicios usamos valores normales positivos, sin entrar en los casos especiales del formato.

### Ejemplo completo: 12.5 → 41 48 00 00

**1. Parte entera.** 12 = 8 + 4 → 1100₂.

**2. Fracción.** 0.5×2 = 1.0 → 0.1₂. Por tanto 12.5 = 1100.1₂.

**3. Normaliza.** 1100.1₂ = 1.1001₂ × 2³.

**4. Forma campos.** Signo s = 0. Exponente almacenado E = 3 + 127 = 130 = 10000010₂. Fracción: 1001 seguida de ceros hasta completar 23 bits.

```text
signo | exponente | fracción
0     | 10000010  | 10010000000000000000000

Agrupación en 4 bits:
0100 0001 0100 1000 0000 0000 0000 0000
   4    1    4    8    0    0    0    0
```

Resultado: 41480000H, que en el orden de bytes de estos ejemplos es **41 48 00 00**.

### Lectura inversa: 41 96 00 00

```text
41 96 00 00 = 01000001 10010110 00000000 00000000
             0 | 10000011 | 00101100000000000000000
```

Signo positivo. E = 131 → exponente real 4.

\[
f=2^{-3}+2^{-5}+2^{-6}=0.125+0.03125+0.015625=0.171875
\]
\[
x=(1+0.171875)2^4=1.171875(16)=18.75
\]

Para 45.5: 101101.1₂ = 1.011011₂×2⁵; E = 132 = 10000100₂. Al agrupar obtienes **42 36 00 00**. Estos son los dos valores de Sesión 4.

En Modbus el byte alto de un registro se transmite antes que el bajo. El **orden de los dos registros** de una variable de 32 bits lo fija el fabricante. No intercambies bytes para «hacer coincidir» un valor sin comprobar ese mapa.

## 7. Autoevaluación

1. ¿Puede una fibra en buen estado resolver un código de función incorrecto?
2. Convierte 107 a hexadecimal de dos bytes.
3. Convierte 0x7E a decimal.
4. ¿Cuántos registros Modbus ocupa un FLOAT32?
5. ¿Qué dato falta si te entregan cuatro bytes de un equipo sin especificar el orden de palabras?

Respuestas: 1) no, son problemas de funciones diferentes. 2) 107 = 6×16 + 11 → 00 6B. 3) 7×16 + 14 = 126. 4) dos. 5) el orden usado por el fabricante para reconstruir la variable.
