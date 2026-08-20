---
curso: EL4301 - Redes Industriales
semana: 02
tipo: teoria
tema: Interfaces y medios de comunicación industrial
estado: revisado_con_transcripcion
---

# Interfaces y medios de comunicación industrial

## 1. Objetivos de aprendizaje

Después de estudiar este documento, el estudiante debería poder:

1. explicar por qué una interfaz industrial se selecciona considerando tanto la comunicación como el entorno físico;
2. diferenciar el papel de un conector, un medio de transmisión, un transceptor y un switch;
3. interpretar el uso de RJ45, M12, M8 y LC en el contexto de la clase;
4. descartar soluciones que no cumplan distancia, velocidad o restricciones de instalación;
5. distinguir fibra multimodo de monomodo sin confundir el alcance de la fibra con el alcance de un transceptor concreto;
6. seleccionar un enlace OS2 monomodo cuando las condiciones del problema lo justifiquen;
7. calcular longitud de cable con reserva;
8. construir un presupuesto de pérdidas ópticas;
9. calcular potencia recibida y margen de enlace;
10. determinar si el receptor recibirá suficiente potencia;
11. estimar el retardo de propagación;
12. justificar una solución de ingeniería paso a paso.

---

## 2. Idea central

La clase estudia la selección de una **interfaz física de comunicación industrial** a partir de un caso realista.

El problema no se resuelve diciendo simplemente:

> “Fibra llega más lejos, entonces uso fibra.”

La metodología exige comprobar sucesivamente:

```text
requisitos
    ↓
medio físico
    ↓
distancia
    ↓
velocidad
    ↓
ambiente
    ↓
compatibilidad
    ↓
pérdidas
    ↓
potencia recibida
    ↓
margen
    ↓
aceptación del enlace
```

[Clase, sección: ejercicio de selección de enlace]

La lección principal es que una solución de comunicaciones se **diseña y verifica**, no se elige únicamente por una etiqueta comercial como “Cat 6”, “multimodo”, “OS2” o “10 km”.

---

## 3. Mapa conceptual de la clase

```text
Interfaces y medios de comunicación industrial
│
├── Conectividad Ethernet
│   ├── RJ45
│   ├── M12
│   └── M8
│
├── Fibra óptica
│   ├── conectores
│   │   └── LC
│   ├── multimodo
│   └── monomodo
│       └── OS2
│
├── Equipos
│   ├── switch industrial
│   └── SFP
│
├── Criterios de selección
│   ├── distancia
│   ├── velocidad
│   ├── ruido electromagnético
│   ├── exterior/interior
│   ├── alimentación
│   ├── equipos intermedios
│   └── crecimiento futuro
│
└── Verificación del enlace óptico
    ├── longitud real
    ├── atenuación de fibra
    ├── conectores
    ├── empalmes
    ├── pérdida total
    ├── presupuesto óptico
    ├── potencia recibida
    ├── margen
    └── retardo de propagación
```

---

# 4. Conceptos fundamentales

## 4.1 Interfaz física

**Definición**

En el contexto de la clase, una interfaz física es el conjunto de elementos que permite materializar la conexión entre equipos: puerto, conector, medio y transceptor cuando corresponde.

**Idea intuitiva**

Dos equipos pueden hablar el mismo protocolo, pero aun así no poder conectarse directamente si:

- sus puertos físicos son diferentes;
- el tipo de cable no es compatible;
- el transceptor no corresponde a la fibra;
- la distancia supera el alcance;
- el ambiente exige una solución más robusta.

**Importancia industrial**

La conexión se encuentra sometida a condiciones que no necesariamente aparecen en una red de oficina:

- vibración;
- movimiento;
- ruido electromagnético;
- instalaciones extensas;
- ambientes exteriores;
- restricciones de mantenimiento.

[Clase, sección: conectores y selección de medio]

---

## 4.2 RJ45

**Definición**

Conector utilizado habitualmente en enlaces Ethernet de cobre.

**Según la explicación del profesor**

Se presenta como una solución práctica cuando es importante poder conectar y desconectar un `patch cord` con facilidad.

[Clase, sección: RJ45]

**Importancia**

No debe confundirse:

```text
Ethernet ≠ necesariamente RJ45
```

Ethernet puede implementarse mediante diferentes medios y conectores.

---

## 4.3 M12

**Definición**

Familia de conectores circulares utilizados ampliamente en aplicaciones industriales.

**Según la explicación del profesor**

El profesor destaca la fijación mecánica: al colocar y roscar el conector, este queda asegurado, reduciendo el riesgo de que una conexión se suelte accidentalmente.

[Clase, sección: M12]

**Idea intuitiva**

```text
RJ45 → muy práctico para patching
M12  → mayor fijación mecánica en campo
```

**Complemento técnico**

Existen diferentes codificaciones M12 y no todas corresponden a la misma velocidad o aplicación. Para seleccionar un M12 real deben revisarse:

- codificación;
- pinout;
- categoría;
- velocidad;
- grado de protección;
- ficha del dispositivo.

Esto no se desarrolló en detalle en la transcripción.

---

## 4.4 M8

**Definición**

Conector circular de menor tamaño que M12.

**Según la explicación del profesor**

Se presenta como una opción más compacta que puede utilizarse cuando el equipo dispone de ese tipo de conexión.

[Clase, sección: M8]

**Idea principal**

La decisión depende de lo que admita el equipo.

---

## 4.5 Conector LC

**Definición**

Conector óptico utilizado en enlaces de fibra.

**Según la explicación del profesor**

Aparece en el ejercicio de presupuesto óptico y se le asigna una pérdida por conexión según la ficha técnica considerada.

[Clase, sección: conectores LC]

**Importancia**

Cada evento de conexión puede introducir atenuación y por tanto debe aparecer en el presupuesto de pérdidas.

---

## 4.6 Empalme

**Definición**

Unión permanente o semipermanente entre dos tramos de fibra.

**Según la explicación del profesor**

El profesor advierte que agregar empalmes introduce pérdidas adicionales. Por ello, en el caso estudiado se busca utilizar un cable continuo y evitar empalmes innecesarios.

[Clase, sección: empalmes]

**Relación**

```text
más eventos ópticos
        ↓
más pérdidas potenciales
        ↓
menor margen disponible
```

---

## 4.7 Transceptor SFP

**Definición**

Módulo transceptor que se instala en un puerto SFP del switch y adapta la interfaz del equipo al medio físico correspondiente.

**Según la explicación del profesor**

El switch debe ser compatible con los módulos seleccionados y disponer de puertos SFP.

[Clase, sección: SFP]

La arquitectura del ejemplo es:

```text
Switch A
   │
  SFP
   │
Fibra
   │
  SFP
   │
Switch B
```

Por tanto, para un único enlace entre los dos switches se consideran dos módulos SFP: uno en cada extremo.

---

## 4.8 Fibra multimodo

**Definición**

Tipo de fibra óptica que admite múltiples modos de propagación.

**En el ejercicio**

El proveedor ofrece una alternativa asociada a un transceptor cuyo alcance máximo indicado es de aproximadamente:

$$
550\ \text{m}
$$

Como el enlace requiere alrededor de `1200 m`, esa opción concreta se descarta.

[Clase, sección: transceptor multimodo]

> **Corrección técnica explícita:** los `550 m` son el límite de la combinación concreta de transceptor/enlace considerada, no una distancia máxima universal para todas las fibras multimodo.

---

## 4.9 Fibra monomodo OS2

**Definición**

OS2 es una categoría de fibra monomodo.

**Datos utilizados en el ejercicio**

- geometría: `9/125 µm`;
- atenuación adoptada: `0.4 dB/km`;
- transceptor disponible: alcance aproximado de `10 km`.

[Clase, sección: OS2]

Como:

$$
1.2\ \text{km}<10\ \text{km}
$$

la alternativa supera el primer filtro de distancia.

**Complemento técnico**

OS2 caracteriza el desempeño óptico de la fibra. No determina por sí sola que el cable sea:

- outdoor;
- armado;
- resistente a UV;
- apto para enterramiento;
- apto para ducto exterior.

Esas propiedades deben revisarse en la ficha del cable completo.

---

## 4.10 Atenuación

**Definición**

Reducción de potencia óptica a medida que la señal se propaga o atraviesa componentes.

En el ejercicio se consideran:

1. atenuación de la fibra;
2. pérdidas por conexiones;
3. pérdidas por empalmes, si existieran.

[Clase, sección: pérdidas]

---

## 4.11 Sensibilidad del receptor

**Definición**

Nivel mínimo de potencia óptica que el receptor necesita para operar de acuerdo con su especificación.

En el ejercicio:

$$
P_{Rx,\text{sens}}\approx-20\ \text{dBm}
$$

[Clase, sección: sensibilidad]

Un valor recibido menor en potencia —más negativo en dBm— podría quedar fuera de la capacidad garantizada del receptor.

---

## 4.12 Presupuesto óptico

**Definición**

Cantidad total de pérdida que el enlace puede tolerar entre la potencia mínima garantizada del transmisor y la sensibilidad mínima del receptor.

$$
B=P_{Tx,\min}-P_{Rx,\text{sens}}
$$

[Clase, sección: presupuesto óptico]

Para los valores reconstruidos:

$$
B=(-9.5)-(-20)=10.5\ \text{dB}
$$

---

## 4.13 Margen óptico

**Definición**

Holgura que queda después de descontar las pérdidas previstas del presupuesto disponible.

$$
M=B-A_{\text{total}}
$$

En el ejercicio:

$$
M=10.5-3.5=7.0\ \text{dB}
$$

[Clase, sección: margen]

Un margen positivo significa que, según el modelo utilizado, las pérdidas previstas no consumen todo el presupuesto.

---

## 4.14 Retardo de propagación

**Definición**

Tiempo que tarda la señal en desplazarse físicamente desde un extremo del enlace hasta el otro.

La clase introduce un índice de grupo:

$$
n_g=1.466
$$

y la relación:

$$
v=\frac{c}{n_g}
$$

[Clase, sección: retardo]

---

# 5. Desarrollo de la clase

## 5.1 De la conexión mecánica a la selección de una interfaz

La clase comienza observando conectores físicos.

El profesor contrasta la conexión de un `patch cord` Ethernet típico con conectores circulares industriales.

La idea que se intenta transmitir es que el diseño industrial no termina en “tengo Ethernet”. También se debe decidir:

- cómo se conecta el cable;
- cómo queda sujeto;
- qué interfaz admite el dispositivo;
- qué tan frecuente será conectar/desconectar;
- qué condiciones físicas existen.

[Clase, sección: conectores]

Esta observación prepara el terreno para el ejercicio posterior: una red industrial se selecciona considerando conjuntamente **función eléctrica/óptica y construcción física**.

---

## 5.2 RJ45, M12 y M8

El profesor explica que RJ45 puede ser conveniente para patching y conexiones que se retiran con facilidad.

En equipos de campo, una solución roscada como M12 puede ofrecer una fijación más adecuada.

También se menciona M8 como alternativa compacta.

La conclusión pedagógica es:

> **No se debe elegir el conector por costumbre. Se debe elegir por compatibilidad y condiciones de uso.**

---

## 5.3 Conectores de fibra

La clase pasa a fibra óptica y remarca que no existe una regla simple del tipo:

> “Esta fibra solo puede usar este conector.”

La selección debe seguir lo que permita la especificación de los elementos involucrados.

[Clase, sección: conectores ópticos]

El tipo de conector será importante más adelante porque las conexiones aportan pérdida.

---

## 5.4 Planteamiento del caso industrial

El ejercicio principal plantea un enlace entre dos edificios.

### Datos del problema reconstruidos

| Requisito | Valor/condición |
|---|---|
| Distancia nominal | 1200 m |
| Reserva de recorrido | 5 % |
| Velocidad | 1 Gbit/s |
| Extremos | switch a switch |
| Equipos intermedios | no permitidos |
| Ambiente | industrial con fuerte EMI |
| Fuentes de EMI | VFD, motores, celdas MT |
| Instalación | parte entre edificios |
| Alimentación | independiente en cada edificio |
| Crecimiento | requerido |
| Opciones | cobre y alternativas de fibra/transceptores |

[Clase, sección: planteamiento]

---

## 5.5 Primer descarte: cobre

El profesor pregunta cómo podría cubrirse una distancia de `150 m` usando Ethernet de cobre cuando el enlace considerado admite `100 m`.

La idea normal sería introducir un equipo activo intermedio.

Por ejemplo:

```text
Equipo ─ 75 m ─ switch ─ 75 m ─ Equipo
```

Pero el proyecto establece que no pueden colocarse elementos activos intermedios entre edificios.

Para `1200 m`:

$$
\frac{1200}{100}=12
$$

tramos.

Entonces se necesitarían 11 equipos intermedios entre el primero y el último tramo.

Esto viola directamente el requisito.

**Resultado**

$$
\boxed{\text{Cobre descartado para el enlace troncal del caso}}
$$

[Clase, sección: descarte del cobre]

### Corrección técnica

En lugar de memorizar “Cat 6 = 100 m”, conviene recordar:

> Para **1000BASE-T**, el canal de cobre Ethernet convencional considerado tiene un máximo de `100 m`.

---

## 5.6 Segunda observación: ruido electromagnético

El recorrido pasa por:

- variadores de frecuencia;
- motores de gran potencia;
- celdas de media tensión.

La clase utiliza esta condición como argumento adicional a favor de la fibra.

[Clase, sección: EMI]

**Idea intuitiva**

```text
señal eléctrica por cobre
→ puede requerir especial atención frente a EMI

señal óptica por fibra
→ no transporta la información como una señal eléctrica
```

La distancia por sí sola ya hacía atractiva la fibra; el entorno industrial refuerza la decisión.

---

## 5.7 Tercera observación: recorrido exterior

Parte del enlace se realiza entre edificios.

El profesor recuerda que existen cables de fibra destinados a instalaciones exteriores.

[Clase, sección: fibra outdoor]

### Corrección técnica importante

Debe separarse:

```text
tipo óptico de fibra: OS2
```

de:

```text
construcción del cable: indoor / outdoor / armada / ducto / etc.
```

Por tanto:

> Seleccionar OS2 no es suficiente para declarar que el cable es apto para exterior.

---

## 5.8 Alimentación y PoE

La clase menciona que cada edificio posee alimentación propia y hace referencia a la posibilidad de transportar energía por un cable Ethernet.

La idea aplicada al ejercicio es que no se necesita depender de la alimentación desde el edificio opuesto.

[Clase, sección: alimentación]

En el diseño final de fibra, los switches de ambos extremos se alimentan localmente.

---

## 5.9 Descarte de la opción multimodo concreta

Una de las alternativas de fibra/transceptor tiene alcance máximo de alrededor de:

$$
550\ \text{m}
$$

Como:

$$
1200>550
$$

no cumple.

[Clase, sección: multimodo]

Debe observarse que la decisión se toma comparando el **enlace requerido** con el **alcance especificado del transceptor disponible**.

---

## 5.10 Selección de la opción monomodo

El transceptor monomodo ofrecido tiene un alcance de alrededor de:

$$
10000\ \text{m}
$$

y trabaja a:

$$
1000\ \text{Mbit/s}
$$

Por tanto satisface dos filtros:

### Distancia

$$
1200<10000
$$

### Velocidad

$$
1000\ \text{Mbit/s}=1\ \text{Gbit/s}
$$

[Clase, sección: selección del SFP monomodo]

Pero el profesor insiste en que todavía **no puede concluirse que el enlace funcionará**.

Falta verificar el presupuesto óptico.

---

## 5.11 Compatibilidad de switches y SFP

El profesor señala que los switches deben poseer puertos SFP.

La cadena de compatibilidad puede escribirse:

```text
Switch
  ↓
puerto SFP
  ↓
módulo SFP
  ↓
tipo de fibra
  ↓
conector
```

Un error en cualquiera de estos niveles puede invalidar el diseño aunque la distancia sea correcta.

[Clase, sección: compatibilidad]

---

## 5.12 Selección de OS2

La alternativa elegida es:

$$
\boxed{\text{OS2 monomodo}}
$$

con:

$$
\alpha=0.4\ \text{dB/km}
$$

[Clase, sección: OS2]

La transcripción de la geometría aparece deformada, pero la reconstrucción técnicamente coherente es:

$$
\boxed{9/125\ \mu m}
$$

donde:

- `9 µm` corresponde aproximadamente al diámetro nominal del núcleo;
- `125 µm` corresponde al revestimiento óptico.

---

## 5.13 Cálculo de longitud con reserva

El profesor no compra exactamente `1200 m`.

Agrega:

$$
5\%
$$

de reserva.

Entonces:

$$
L_{\text{real}}=1200(1+0.05)
$$

$$
L_{\text{real}}=1260\ \text{m}
$$

$$
L_{\text{real}}=1.26\ \text{km}
$$

[Clase, sección: reserva]

**Interpretación**

El porcentaje contempla desvíos, curvas y diferencias entre la distancia ideal y el recorrido real.

---

## 5.14 Pérdida por fibra

La expresión utilizada es:

$$
A_{\text{fibra}}=\alpha L
$$

donde:

- $A_{\text{fibra}}$: pérdida de la fibra, dB;
- $\alpha$: atenuación lineal, dB/km;
- $L$: longitud, km.

Sustituyendo:

$$
A_{\text{fibra}}
=
0.4\frac{\text{dB}}{\text{km}}
(1.26\text{ km})
$$

$$
\boxed{A_{\text{fibra}}=0.504\text{ dB}}
$$

[Clase, sección: atenuación]

La pérdida del cable por sí sola es pequeña frente al presupuesto disponible.

---

## 5.15 Número de fibras

El profesor plantea una comunicación full-duplex convencional.

Se utiliza:

```text
fibra 1: A → B
fibra 2: B → A
```

Eso requiere un par activo:

$$
2F
$$

Como se desea reserva para crecimiento o contingencia:

$$
2F+2F=4F
$$

Por tanto:

$$
\boxed{\text{Cable OS2 4F}}
$$

[Clase, sección: 4 fibras]

---

## 5.16 Paneles, conectores y puntos de pérdida

La señal no atraviesa únicamente la fibra continua.

En la explicación aparecen:

- equipo/SFP;
- panel óptico del extremo A;
- enlace troncal;
- panel óptico del extremo B;
- equipo/SFP del extremo B.

Cada evento de conexión debe contabilizarse.

[Clase, sección: paneles y conectores]

Un esquema conceptual es:

```text
SFP A
 │
conexión
 │
panel A
 │
conexión
 │
fibra troncal
 │
conexión
 │
panel B
 │
conexión
 │
SFP B
```

---

## 5.17 Pérdida por conectores LC

La ficha utilizada en la clase asigna:

$$
A_c=0.75\ \text{dB}
$$

por conexión considerada.

### Ambigüedad de la transcripción

Una frase parece indicar “tres LC”.

Si fueran tres:

$$
A_{\text{conectores}}=3(0.75)=2.25\ \text{dB}
$$

y:

$$
A_{\text{total}}=2.25+0.504=2.754\ \text{dB}
$$

Esto **no coincide** con el resultado final de aproximadamente `3.5 dB` mencionado por el profesor.

En cambio, con cuatro conexiones:

$$
A_{\text{conectores}}=4(0.75)=3.0\ \text{dB}
$$

y:

$$
A_{\text{total}}=3.0+0.504=3.504\ \text{dB}
$$

que sí coincide.

**Decisión de reconstrucción**

Se utiliza:

$$
\boxed{N_c=4}
$$

como interpretación coherente con el cálculo final.

> Cuando esté disponible la PPT/diagrama original, este punto debe volver a comprobarse.

---

## 5.18 Empalmes

El diseño original busca utilizar una sola tirada de cable.

Por tanto:

$$
N_s=0
$$

y:

$$
A_{\text{empalmes}}=0
$$

[Clase, sección: empalmes]

Si apareciera un empalme durante obra, su pérdida debería incorporarse.

---

## 5.19 Pérdida total

La fórmula general del ejercicio es:

$$
A_{\text{total}}
=
A_{\text{fibra}}
+
A_{\text{conectores}}
+
A_{\text{empalmes}}
$$

Sustituyendo:

$$
A_{\text{total}}
=
0.504+3.0+0
$$

$$
\boxed{A_{\text{total}}=3.504\text{ dB}\approx3.5\text{ dB}}
$$

[Clase, sección: pérdida total]

---

## 5.20 Por qué “10 km” no basta

El profesor insiste en esta idea.

Un transceptor puede indicar:

$$
10\ \text{km}
$$

de alcance nominal, pero el enlace real contiene:

- fibra;
- conectores;
- paneles;
- posibles empalmes;
- otras pérdidas.

Por ello debe comprobarse la potencia.

[Clase, sección: presupuesto óptico]

---

## 5.21 Potencia de transmisión y sensibilidad

La reconstrucción numérica coherente es:

$$
P_{Tx,\min}=-9.5\ \text{dBm}
$$

$$
P_{Rx,\text{sens}}=-20\ \text{dBm}
$$

El primer valor representa la potencia mínima de transmisión utilizada para el diseño.

El segundo representa el nivel mínimo de recepción especificado.

---

## 5.22 Presupuesto óptico

$$
B=P_{Tx,\min}-P_{Rx,\text{sens}}
$$

$$
B=-9.5-(-20)
$$

$$
\boxed{B=10.5\ \text{dB}}
$$

Este valor representa cuánto puede perder el enlace antes de alcanzar el límite de sensibilidad.

---

## 5.23 Potencia recibida

$$
P_{Rx}
=
P_{Tx,\min}
-
A_{\text{total}}
$$

$$
P_{Rx}
=
-9.5-3.5
$$

$$
\boxed{P_{Rx}\approx-13\ \text{dBm}}
$$

La condición es:

$$
P_{Rx}\ge P_{Rx,\text{sens}}
$$

En este caso:

$$
-13>-20
$$

por tanto la señal queda por encima del umbral mínimo de recepción utilizado.

---

## 5.24 Margen

$$
M=B-A_{\text{total}}
$$

$$
M=10.5-3.5
$$

$$
\boxed{M=7.0\ \text{dB}}
$$

Otra forma de verlo es:

$$
M=P_{Rx}-P_{Rx,\text{sens}}
$$

$$
M=-13-(-20)=7\ \text{dB}
$$

**Conclusión**

$$
\boxed{\text{El enlace óptico es aceptable según los datos del ejercicio}}
$$

[Clase, sección: conclusión del presupuesto]

---

## 5.25 Retardo de propagación

El profesor introduce el índice de grupo:

$$
n_g=1.466
$$

La luz en el vacío se aproxima mediante:

$$
c=3\times10^8\ \text{m/s}
$$

En la fibra:

$$
v=\frac{c}{n_g}
$$

$$
v=
\frac{3\times10^8}{1.466}
\approx2.046\times10^8\ \text{m/s}
$$

### Con 1200 m nominales

$$
t_p=
\frac{1200}{2.046\times10^8}
$$

$$
\boxed{t_p\approx5.86\ \mu s}
$$

### Con 1260 m de diseño

$$
t_p=
\frac{1260}{2.046\times10^8}
$$

$$
\boxed{t_p\approx6.16\ \mu s}
$$

**Interpretación**

La diferencia entre ambos es pequeña, pero conviene indicar explícitamente qué longitud se utiliza.

---

# 6. Explicaciones adicionales del profesor

## 6.1 La distancia nominal de un SFP no sustituye el cálculo

El profesor enfatiza que no basta con decir:

> “El SFP llega a 10 km y yo solo necesito 1.2 km.”

La potencia debe verificarse.

[Clase, sección: presupuesto óptico]

---

## 6.2 Cada conector importa

La clase insiste en que las pérdidas no están únicamente en la fibra.

Un enlace puede tener una fibra de baja atenuación y, sin embargo, acumular pérdidas en:

- conectores;
- paneles;
- empalmes.

[Clase, sección: conectores]

---

## 6.3 Conviene evitar empalmes innecesarios

Un error de cálculo de longitud que obligue a empalmar agrega un nuevo elemento al presupuesto de pérdidas.

[Clase, sección: empalmes]

---

## 6.4 El diseño debe considerar crecimiento

El profesor no recomienda dimensionar únicamente para la necesidad presente.

Por eso, aunque el enlace activo utilice dos fibras, se plantea un cable de cuatro fibras para mantener un par de reserva.

[Clase, sección: crecimiento]

---

# 7. Tablas comparativas

## 7.1 RJ45 vs M12 vs M8

| Aspecto | RJ45 | M12 | M8 |
|---|---|---|---|
| Contexto mostrado | patch cords / Ethernet convencional | conexión industrial robusta | conexión industrial compacta |
| Fijación resaltada en clase | clip | roscada | depende de variante |
| Tamaño relativo | convencional | mayor que M8 | más compacto |
| Selección | según equipo | según equipo y ambiente | según equipo y espacio |
| Idea clave | facilidad de patching | fijación mecánica | compactación |

[Clase, sección: conectores]

---

## 7.2 Cobre vs fibra para el caso

| Criterio | Cobre considerado | Fibra |
|---|---:|---:|
| Distancia del caso | 1200 m | 1200 m |
| Tramo del enlace de cobre | 100 m | no aplica de la misma forma |
| Equipos intermedios requeridos | sí | no, con SFP adecuado |
| Alto EMI | condición desfavorable | alternativa favorable |
| Entre edificios | limitado por alcance | viable con cable apropiado |
| 1 Gbit/s | sí por tramo | sí con transceptor seleccionado |
| Resultado | descartado | continúa evaluación |

---

## 7.3 Multimodo vs monomodo en el ejercicio

| Aspecto | Opción multimodo | Opción monomodo |
|---|---:|---:|
| Alcance del transceptor disponible | 550 m | 10 km |
| Distancia requerida | 1200 m | 1200 m |
| ¿Cumple distancia? | No | Sí |
| ¿Se selecciona? | No | Sí |

> La tabla compara las **opciones del proveedor del ejercicio**, no todas las implementaciones posibles de MMF y SMF.

---

# 8. Ejemplos desarrollados en clase

## Ejemplo 1 — ¿Cómo cubrir 150 m con un enlace de cobre de 100 m?

**Problema**

Se desea cubrir 150 m y cada enlace considerado admite hasta 100 m.

**Desarrollo**

Una alternativa sería introducir un switch intermedio:

```text
origen ─ 75 m ─ switch ─ 75 m ─ destino
```

**Interpretación**

La distancia puede superarse creando otro enlace Ethernet activo.

**Qué debo aprender**

Esta solución deja de ser válida cuando el proyecto prohíbe equipos intermedios.

---

## Ejemplo 2 — Selección y validación de enlace óptico de 1200 m

**Problema**

Diseñar un enlace Ethernet industrial de `1 Gbit/s` entre dos edificios separados aproximadamente `1200 m`, sin equipos activos intermedios.

**Datos**

- distancia: `1200 m`;
- reserva: `5 %`;
- OS2: `0.4 dB/km`;
- conectores: `0.75 dB` por evento considerado;
- conexiones reconstruidas: `4`;
- empalmes: `0`;
- $P_{Tx,\min}=-9.5$ dBm;
- sensibilidad: `-20 dBm`;
- índice de grupo: `1.466`.

**Conceptos utilizados**

- selección de medio;
- alcance;
- SFP;
- pérdida óptica;
- presupuesto óptico;
- sensibilidad;
- margen;
- retardo.

### Paso 1 — Longitud

$$
L=1200(1.05)=1260\text{ m}=1.26\text{ km}
$$

### Paso 2 — Fibra

$$
A_f=1.26(0.4)=0.504\text{ dB}
$$

### Paso 3 — Conectores

$$
A_c=4(0.75)=3.0\text{ dB}
$$

### Paso 4 — Empalmes

$$
A_s=0
$$

### Paso 5 — Pérdida total

$$
A_T=0.504+3.0=3.504\text{ dB}
$$

### Paso 6 — Presupuesto

$$
B=-9.5-(-20)=10.5\text{ dB}
$$

### Paso 7 — Margen

$$
M=10.5-3.504=6.996\text{ dB}
$$

$$
\boxed{M\approx7.0\text{ dB}}
$$

### Paso 8 — Potencia recibida

$$
P_{Rx}=-9.5-3.504=-13.004\text{ dBm}
$$

$$
\boxed{P_{Rx}\approx-13.0\text{ dBm}}
$$

### Paso 9 — Retardo

$$
v=\frac{3\times10^8}{1.466}
$$

$$
t_p=\frac{1260}{v}
$$

$$
\boxed{t_p\approx6.16\ \mu s}
$$

**Resultado**

El enlace cumple el criterio de potencia utilizado en clase.

**Interpretación industrial**

La selección final no surge únicamente de la distancia. Surge de combinar:

- ambiente;
- ausencia de equipos intermedios;
- velocidad;
- compatibilidad;
- pérdidas;
- potencia;
- margen.

**Qué debo aprender**

El proceso de diseño importa tanto como el resultado.

---

# 9. Ecuaciones

## 9.1 Longitud con reserva

$$
L_{\text{diseño}}=L_{\text{base}}(1+r)
$$

donde:

- $L_{\text{base}}$: distancia inicial;
- $r$: reserva en forma decimal.

---

## 9.2 Pérdida de fibra

$$
A_{\text{fibra}}=\alpha L
$$

- $\alpha$: dB/km;
- $L$: km.

---

## 9.3 Pérdida por conectores

$$
A_{\text{conectores}}=N_c A_c
$$

- $N_c$: número de eventos de conexión;
- $A_c$: pérdida por evento.

---

## 9.4 Pérdida por empalmes

$$
A_{\text{empalmes}}=N_s A_s
$$

---

## 9.5 Pérdida total

$$
A_T=A_f+A_c+A_s+A_{\text{otros}}
$$

---

## 9.6 Presupuesto óptico

$$
B=P_{Tx,\min}-P_{Rx,\text{sens}}
$$

---

## 9.7 Potencia recibida

$$
P_{Rx}=P_{Tx}-A_T
$$

---

## 9.8 Margen

$$
M=B-A_T
$$

o:

$$
M=P_{Rx}-P_{Rx,\text{sens}}
$$

---

## 9.9 Velocidad de propagación

$$
v=\frac{c}{n_g}
$$

---

## 9.10 Retardo de propagación

$$
t_p=\frac{L}{v}
$$

equivalentemente:

$$
t_p=\frac{Ln_g}{c}
$$

---

# 10. Relaciones con temas anteriores

Semana 1 establece que una comunicación industrial debe responder a restricciones operacionales.

Semana 2 muestra cómo esas restricciones afectan decisiones físicas.

```text
requisito industrial
       ↓
selección de medio
       ↓
selección de interfaz
       ↓
verificación cuantitativa
```

Por ejemplo:

```text
alto ruido electromagnético
       ↓
se reconsidera el cobre
       ↓
fibra gana atractivo
```

---

# 11. Aplicaciones industriales mencionadas

Durante el caso aparecen:

- enlaces entre edificios;
- variadores de frecuencia;
- motores de gran potencia;
- celdas de media tensión;
- switches industriales;
- paneles de fibra;
- enlaces Ethernet industriales de 1 Gbit/s.

[Clase, sección: caso industrial]

---

# 12. Errores y confusiones frecuentes

1. **“Ethernet siempre usa RJ45.”**  
   Incorrecto. Ethernet puede implementarse mediante diferentes medios e interfaces.

2. **“M12 siempre es mejor que RJ45.”**  
   No. Depende del equipo, la aplicación y las condiciones físicas.

3. **“Cat 6 llega máximo a 100 m en cualquier situación.”**  
   Demasiado general. En el ejercicio, el límite relevante es el de 1000BASE-T.

4. **“La fibra multimodo solo llega a 550 m.”**  
   Incorrecto como afirmación universal. Ese valor pertenece al transceptor considerado.

5. **“OS2 significa cable para exterior.”**  
   Incorrecto. OS2 es una categoría óptica; la aptitud outdoor depende de la construcción del cable.

6. **“Si el SFP dice 10 km, un enlace de 1.2 km está automáticamente aprobado.”**  
   Incorrecto. Debe revisarse el presupuesto óptico.

7. **“Solo la fibra produce pérdida.”**  
   Incorrecto. También los conectores y empalmes.

8. **“0.75 dB es la pérdida universal de todo LC.”**  
   Incorrecto. Debe usarse el dato aplicable del fabricante/criterio de diseño.

9. **“Full-duplex siempre exige dos fibras.”**  
   Para los SFP dúplex convencionales del ejercicio sí; existen otras tecnologías como BiDi.

10. **Confundir dB con dBm.**  
    - dB: diferencia/pérdida/ganancia.
    - dBm: nivel absoluto de potencia referido a 1 mW.

11. **Sumar dBm como si fueran pérdidas en dB.**  
    La potencia de transmisión está en dBm; las pérdidas se restan en dB.

12. **No contar las conexiones del panel.**  
    Cada evento de conexión relevante debe aparecer en el presupuesto.

---

# 13. Lo que realmente debo recordar

1. La selección de una interfaz industrial depende del equipo y del ambiente.
2. Ethernet no implica exclusivamente RJ45.
3. M12 se destaca en clase por su fijación mecánica.
4. M8 aparece como alternativa compacta.
5. Cada conexión óptica introduce pérdida.
6. Un enlace de cobre 1000BASE-T se limita a 100 m.
7. El alcance debe comprobarse en la ficha del transceptor.
8. En el ejercicio, 550 m no cumple 1200 m; 10 km sí.
9. OS2 es monomodo `9/125 µm`.
10. El 5 % de 1200 m produce 1260 m.
11. Con `0.4 dB/km`, la fibra pierde `0.504 dB`.
12. El ejercicio usa cuatro conexiones de `0.75 dB` para ser consistente con `3.5 dB` totales.
13. El presupuesto óptico es `10.5 dB`.
14. La potencia recibida es aproximadamente `-13 dBm`.
15. Quedan aproximadamente `7 dB` de margen.
16. El retardo de 1.2–1.26 km es de aproximadamente `5.9–6.2 µs`.

---

# 14. Preguntas rápidas de comprobación

1. ¿Por qué no basta con decir “usaré Ethernet” para definir la conexión física?
2. ¿Qué ventaja mecánica de M12 resalta el profesor?
3. ¿Por qué se descarta el cobre en el caso de 1200 m?
4. ¿Por qué la opción multimodo disponible no cumple?
5. ¿Qué debe ser compatible con el SFP?
6. ¿Qué significa OS2 en este contexto?
7. ¿Por qué se agregan 5 % de metros?
8. ¿Qué pérdidas forman el presupuesto del enlace?
9. ¿Qué representa la sensibilidad del receptor?
10. ¿Por qué 10 km de alcance nominal no es suficiente para aprobar el diseño?
11. ¿Cómo se calcula la potencia recibida?
12. ¿Cómo se calcula el margen?
13. ¿Qué significa que el margen sea positivo?
14. ¿Qué parámetro de la fibra se utiliza para estimar el retardo?

---

# 15. Fuentes utilizadas

## Fuentes principales

- Transcripción secuencial de Semana 2 proporcionada en el chat.
- `SILABO_EL4301_2026-2.pdf`, sección 6.2.

## PPT

> Este punto no queda suficientemente desarrollado en el material disponible.

La PPT específica de Semana 2 aún no ha sido proporcionada/publicada.

## Verificación técnica complementaria

Se contrastaron únicamente los puntos ambiguos de la transcripción con documentación técnica de fabricantes y material técnico reconocido, especialmente:

- alcance de 1000BASE-T;
- ejemplos de SFP Gigabit de 550 m y 10 km;
- OS2 `9/125 µm` y atenuación del orden de `0.4 dB/km`;
- uso de `0.75 dB` como valor de referencia para una conexión óptica acoplada en determinados criterios de certificación;
- existencia de conectividad Ethernet industrial M8/M12.

> **Complemento técnico:** estas verificaciones no sustituyen la futura PPT ni la ficha exacta del proveedor utilizada por el profesor. Cuando estén disponibles, deben tener prioridad para reconstruir exactamente el ejercicio de clase.
