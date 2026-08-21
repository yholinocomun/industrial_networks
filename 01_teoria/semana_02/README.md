# Semana 02 — Interfaces y medios de comunicación industrial

Esta semana desarrolla, a partir de la explicación oral del profesor, un problema central de ingeniería de redes industriales:

> \*\*¿Cómo seleccionar y comprobar técnicamente el medio físico, los conectores y los transceptores de un enlace Ethernet industrial cuando existen restricciones reales de distancia, ambiente, instalación y confiabilidad?\*\*

El sílabo ubica esta etapa dentro de **6.2 Interfaces de comunicación industrial**. Sin embargo, al momento de construir estos apuntes todavía no se dispone de una PPT específica de Semana 2. Por ello, el contenido desarrollado aquí se basa principalmente en la **transcripción secuencial de la clase**, y no se incorporan como “vistos en clase” temas que aparecen únicamente en el sílabo.

\[Clase, sección: conectores y selección del medio]  
\[Sílabo, sección 6.2]

\---

## Objetivos

Al terminar Semana 2 debería ser capaz de:

* explicar por qué el conector físico se selecciona según el equipo y el ambiente, y no únicamente según que la red sea “Ethernet”;
* distinguir el uso conceptual de RJ45, M12 y M8 según la explicación de clase;
* reconocer el papel de los conectores LC en un enlace de fibra;
* justificar cuándo el cobre deja de ser una alternativa viable por distancia o condiciones ambientales;
* distinguir entre la **fibra** y el **transceptor** al hablar de alcance máximo;
* seleccionar, dentro de las opciones del ejercicio, fibra monomodo OS2 para un enlace de aproximadamente 1.2 km;
* verificar compatibilidad entre switch, puerto SFP, transceptor, tipo de fibra y conector;
* calcular la longitud de compra aplicando una reserva de recorrido;
* calcular pérdidas por fibra, conectores y empalmes;
* calcular el presupuesto óptico;
* estimar la potencia recibida;
* determinar el margen u holgura óptica;
* calcular el retardo de propagación;
* justificar técnicamente si un enlace óptico es aceptable.

\---

## Temas tratados

### 1\. Conectores Ethernet y conectividad industrial

Durante la clase se comparan principalmente:

* RJ45;
* M12;
* M8.

La idea central no es memorizar un conector “correcto” para Ethernet, sino comprender que la elección depende de:

* interfaz disponible en el equipo;
* robustez mecánica requerida;
* facilidad de conexión/desconexión;
* espacio disponible;
* ficha técnica del fabricante.

\[Clase, sección: RJ45, M12 y M8]

### 2\. Conectores de fibra óptica

Se introduce que una fibra no queda necesariamente asociada a un único tipo de conector. La compatibilidad debe comprobarse en las fichas técnicas correspondientes.

En el ejercicio desarrollado posteriormente se trabaja con conexiones **LC**.

\[Clase, sección: conectores de fibra]

### 3\. Selección del medio físico

El caso principal de clase plantea un enlace Ethernet industrial entre edificios con:

* distancia nominal: `1200 m`;
* velocidad requerida: `1 Gbit/s`;
* variadores de frecuencia;
* motores de gran potencia;
* celdas de media tensión;
* alto nivel de interferencia electromagnética;
* parte del tendido en exterior;
* alimentación independiente en ambos edificios;
* un switch en cada extremo;
* ausencia de equipos activos intermedios;
* reserva para crecimiento futuro.

\[Clase, sección: planteamiento del caso]

### 4\. Cobre frente a fibra

Para el enlace Ethernet de cobre considerado en clase se toma un alcance de `100 m` por enlace.

Con `1200 m`:

$$
N\_{\\text{tramos}}=\\frac{1200}{100}=12
$$

lo que exigiría:

$$
N\_{\\text{switches intermedios}}=12-1=11
$$

La restricción del proyecto impide instalar esos equipos intermedios, por lo que se descarta esa alternativa.

\[Clase, sección: descarte del cobre]

> \*\*Corrección técnica explícita:\*\* la expresión oral “la distancia máxima del cable Cat 6 es 100 m” debe interpretarse en el contexto del ejercicio como el límite del enlace \*\*1000BASE-T sobre cableado balanceado\*\*, que es de 100 m. No es una propiedad universal de “todo cable Cat 6” independiente de la aplicación.

### 5\. Multimodo frente a monomodo

El proveedor presenta opciones de transceptores con distintos alcances.

En la reconstrucción de clase:

* transceptor multimodo considerado: aproximadamente `550 m`;
* transceptor monomodo considerado: aproximadamente `10 km`.

Por tanto, para un enlace de `1200 m`, la opción multimodo concreta no cumple y la monomodo sí supera el requisito de distancia.

\[Clase, sección: selección del transceptor]

> \*\*Corrección técnica explícita:\*\* no debe memorizarse “la fibra multimodo llega solo a 550 m”. El alcance depende del estándar Ethernet, del transceptor y del tipo de fibra. En el ejercicio se descarta \*\*la opción concreta de transceptor multimodo disponible\*\*, cuyo alcance indicado era 550 m.

### 6\. Switches y SFP

La arquitectura considerada queda:

```text
Switch A ─ SFP ─ fibra ─ SFP ─ Switch B
```

Se necesitan:

* 2 switches compatibles con los SFP seleccionados;
* 2 módulos SFP, uno por extremo;
* la fibra compatible con esos módulos;
* conectividad/paneles compatibles con el tipo de conector empleado.

\[Clase, sección: switches y módulos SFP]

### 7\. Fibra OS2

La alternativa seleccionada en el ejercicio es una fibra:

* monomodo;
* OS2;
* `9/125 µm`;
* atenuación utilizada en el cálculo: `0.4 dB/km`.

\[Clase, sección: selección de cable OS2]

> \*\*Corrección técnica explícita:\*\* OS2 describe una categoría de fibra monomodo, pero \*\*OS2 por sí sola no significa que el cable completo sea apto para exterior\*\*. La instalación outdoor debe comprobarse en la construcción y ficha técnica del cable: cubierta, resistencia ambiental, humedad, UV, armadura si corresponde, etc.

### 8\. Reserva de recorrido

La clase agrega un `5 %` a la distancia nominal:

$$
L\_{\\text{diseño}}=1200(1.05)=1260\\ \\text{m}
$$

$$
L\_{\\text{diseño}}=1.26\\ \\text{km}
$$

\[Clase, sección: reserva de cable]

### 9\. Atenuación de la fibra

Con:

$$
\\alpha=0.4\\ \\text{dB/km}
$$

y:

$$
L=1.26\\ \\text{km}
$$

se obtiene:

$$
A\_{\\text{fibra}}=\\alpha L
$$

$$
A\_{\\text{fibra}}=0.4(1.26)=0.504\\ \\text{dB}
$$

\[Clase, sección: pérdida del cable]

### 10\. Cantidad de fibras

Para los transceptores dúplex convencionales considerados en clase:

* una fibra transmite en un sentido;
* otra fibra transmite en el sentido contrario.

Por tanto, el enlace activo utiliza `2F`.

Para dejar un par adicional de reserva:

$$
2F\_{\\text{activas}}+2F\_{\\text{reserva}}=4F
$$

Se propone un cable **OS2 4F**.

\[Clase, sección: cantidad de fibras]

> \*\*Complemento técnico:\*\* existen transceptores BiDi que permiten comunicación bidireccional sobre una sola fibra usando longitudes de onda diferentes. Ese no es el esquema trabajado en este ejercicio.

### 11\. Pérdidas por conectores y empalmes

La clase utiliza un valor de:

$$
0.75\\ \\text{dB}
$$

por evento de conexión/acoplamiento LC considerado.

\[Clase, sección: conectores LC]

No se consideran empalmes en el diseño original:

$$
A\_{\\text{empalmes}}=0
$$

> \*\*Nota sobre la transcripción:\*\* en un fragmento se escucha/recupera “tres LC”, pero el resultado final dicho en clase (`≈3.5 dB`) no es compatible con tres conexiones de `0.75 dB`. El resultado sí es coherente con \*\*cuatro eventos de conexión\*\*:
>
> $$
> 4(0.75)=3.0\\ \\text{dB}
> $$
>
> y:
>
> $$
> 3.0+0.504=3.504\\ \\text{dB}
> $$
>
> Por consistencia matemática, el ejercicio se reconstruye con cuatro eventos de conexión, dejando registrada esta ambigüedad.

### 12\. Pérdida óptica total

$$
A\_{\\text{total}}
===

A\_{\\text{fibra}}
+
A\_{\\text{conectores}}
+
A\_{\\text{empalmes}}
$$

$$
A\_{\\text{total}}
===

# 0.504+3.0+0

3.504\\ \\text{dB}
$$

$$
\\boxed{A\_{\\text{total}}\\approx3.5\\ \\text{dB}}
$$

\[Clase, sección: pérdida óptica total]

### 13\. Presupuesto óptico

La reconstrucción numérica coherente con toda la explicación utiliza:

$$
P\_{Tx,\\min}=-9.5\\ \\text{dBm}
$$

y:

$$
P\_{Rx,\\text{sens}}=-20\\ \\text{dBm}
$$

El presupuesto disponible es:

$$
B=P\_{Tx,\\min}-P\_{Rx,\\text{sens}}
$$

$$
B=(-9.5)-(-20)=10.5\\ \\text{dB}
$$

\[Clase, sección: presupuesto óptico]

> \*\*Nota sobre la transcripción:\*\* el valor de transmisión aparece deformado en el texto automático, pero `-9.5 dBm` es el valor que hace consistentes simultáneamente el presupuesto de `10.5 dB`, la pérdida de `3.5 dB`, la potencia recibida de `-13 dBm` y el margen final de `7 dB`.

### 14\. Potencia recibida y margen

$$
P\_{Rx}=P\_{Tx}-A\_{\\text{total}}
$$

$$
P\_{Rx}=-9.5-3.5=-13\\ \\text{dBm}
$$

Como:

$$
-13\\ \\text{dBm}>-20\\ \\text{dBm}
$$

la potencia recibida supera el mínimo requerido.

El margen restante es:

$$
M=B-A\_{\\text{total}}
$$

$$
M=10.5-3.5=7.0\\ \\text{dB}
$$

Por tanto, el enlace es aceptable desde el punto de vista del presupuesto óptico.

\[Clase, sección: verificación de potencia]

### 15\. Retardo de propagación

La clase introduce un índice de grupo aproximado:

$$
n\_g=1.466
$$

La velocidad de propagación se estima mediante:

$$
v=\\frac{c}{n\_g}
$$

con:

$$
c\\approx3\\times10^8\\ \\text{m/s}
$$

Por tanto:

$$
v\\approx2.046\\times10^8\\ \\text{m/s}
$$

Si se toma la longitud nominal `1200 m`:

$$
t\_p\\approx5.86\\ \\mu s
$$

Si se usa la longitud de diseño `1260 m`:

$$
t\_p\\approx6.16\\ \\mu s
$$

\[Clase, sección: retardo de propagación]

\---

## Clases

* [`clases/clase\_01.md`](./clases/clase_01.md) — desarrollo completo de la clase, reconstruido pedagógicamente.
* No se crea `clase\_02.md` porque la transcripción disponible corresponde a una secuencia continua de la misma sesión/material.

\---

## Material

### Disponible

* `00\_curso/silabo/SILABO\_EL4301\_2026-2.pdf`
* transcripción secuencial de la clase proporcionada en el chat.

### Aún no disponible

* PPT específica de Semana 2.

> Este punto no queda suficientemente desarrollado en el material disponible.

Cuando el profesor publique la PPT, deberá utilizarse para:

1. confirmar el orden oficial de temas;
2. validar modelos exactos de switches/SFP;
3. comprobar la tabla original de transceptores;
4. confirmar el número exacto de conexiones LC del diagrama;
5. sustituir valores inferidos por datos directos de las fichas mostradas.

\---

## Ejercicios

* [`ejercicios/ejercicios.md`](./ejercicios/ejercicios.md)

Incluye:

* reconstrucción completa del problema de `1200 m`;
* descarte de cobre;
* selección del transceptor;
* cálculo de cable;
* pérdidas;
* presupuesto óptico;
* potencia recibida;
* margen;
* retardo;
* ejercicios nuevos de práctica basados únicamente en los métodos vistos.

\---

## Repaso

* [`repaso/resumen.md`](./repaso/resumen.md) — repaso de 5–10 minutos.
* [`repaso/preguntas.md`](./repaso/preguntas.md) — active recall con respuestas al final.

Secuencia recomendada:

```text
1. README.md
      ↓
2. clases/clase\_01.md
      ↓
3. repaso/resumen.md
      ↓
4. ejercicios/ejercicios.md
      ↓
5. repaso/preguntas.md
```

\---

## Conexión con otras semanas

### Con Semana 1

Semana 1 introduce qué hace industrial a una comunicación y por qué existen requisitos diferentes a una red de oficina.

Semana 2 lleva esos requisitos hacia la selección física:

```text
Necesidad del proceso
        ↓
restricciones industriales
        ↓
interfaz / medio / conector
        ↓
comprobación del enlace
```

### Con Semana 3

Semana 2 estudia principalmente el **enlace físico entre nodos**.

Semana 3 estudia cómo múltiples nodos y enlaces se organizan en **topologías**.

```text
Semana 2: nodo ─ enlace ─ nodo
                    ↓
Semana 3: estructura completa de la red
```

\---

## Estado de estudio

* \[x] Sílabo revisado
* \[x] Transcripción secuencial de Semana 2 procesada
* \[x] Conceptos principales ordenados
* \[x] Cálculos del ejercicio reconstruidos
* \[x] Ambigüedades técnicas identificadas
* \[ ] PPT de Semana 2 incorporada
* \[ ] Ejercicios dominados
* \[ ] Preguntas de repaso completadas
* \[ ] Repaso final realizado

