# Ejercicios — Semana 02

## A. Ejercicios desarrollados en clase

# Ejercicio A1 — Selección de medio para enlace Ethernet industrial entre edificios

## Problema

Se requiere conectar dos edificios mediante Ethernet industrial a `1 Gbit/s`.

Condiciones:

- distancia nominal: `1200 m`;
- fuerte presencia de ruido electromagnético;
- parte del recorrido es exterior;
- cada edificio tiene alimentación propia;
- se desea conectar un switch en cada extremo;
- no se permiten switches/equipos activos intermedios;
- se requiere crecimiento futuro;
- el proveedor ofrece soluciones de cobre y fibra.

[Clase, sección: planteamiento del caso]

---

## A1.1 Descarte de cobre

El enlace de cobre considerado trabaja con un máximo de `100 m` por tramo.

$$
N=\frac{1200}{100}=12
$$

Se necesitarían 12 enlaces y 11 equipos intermedios.

Como el proyecto no permite esos equipos:

$$
\boxed{\text{cobre descartado}}
$$

> Corrección técnica: el valor de 100 m se interpreta en el contexto de 1000BASE-T, no como una propiedad universal de cualquier uso de Cat 6.

---

## A1.2 Evaluación de transceptores de fibra

### Multimodo

Alcance indicado:

$$
550\text{ m}
$$

Como:

$$
1200>550
$$

se descarta la opción.

### Monomodo

Alcance indicado:

$$
10\,000\text{ m}
$$

Como:

$$
1200<10\,000
$$

cumple el criterio de distancia.

También se comprueba:

$$
1000\text{ Mbit/s}=1\text{ Gbit/s}
$$

Por tanto, se selecciona la alternativa monomodo para continuar el diseño.

---

## A1.3 Selección de cable

Se utiliza:

$$
\boxed{\text{OS2 monomodo}}
$$

Datos:

- `9/125 µm`;
- `0.4 dB/km`.

Para el enlace dúplex se necesitan 2 fibras activas.

Se reserva otro par:

$$
2F+2F=4F
$$

Por tanto:

$$
\boxed{\text{OS2 4F}}
$$

---

## A1.4 Longitud de diseño

$$
L=1200(1.05)
$$

$$
\boxed{L=1260\text{ m}=1.26\text{ km}}
$$

---

## A1.5 Pérdida por fibra

$$
A_f=0.4(1.26)
$$

$$
\boxed{A_f=0.504\text{ dB}}
$$

---

## A1.6 Pérdida por conectores

Se utiliza:

$$
a_c=0.75\text{ dB}
$$

La reconstrucción coherente con el resultado final requiere 4 eventos de conexión:

$$
A_c=4(0.75)=3.0\text{ dB}
$$

> Nota: la transcripción contiene una ambigüedad “tres LC”, pero tres eventos producirían `2.754 dB` de pérdida total y no el `≈3.5 dB` indicado al final. Este punto debe corroborarse cuando se disponga del diagrama original.

---

## A1.7 Empalmes

$$
A_s=0
$$

---

## A1.8 Pérdida total

$$
A_T=0.504+3.0+0
$$

$$
\boxed{A_T=3.504\text{ dB}\approx3.5\text{ dB}}
$$

---

## A1.9 Presupuesto óptico

Datos reconstruidos:

$$
P_{Tx,\min}=-9.5\text{ dBm}
$$

$$
P_{Rx,\text{sens}}=-20\text{ dBm}
$$

$$
B=P_{Tx,\min}-P_{Rx,\text{sens}}
$$

$$
B=-9.5-(-20)
$$

$$
\boxed{B=10.5\text{ dB}}
$$

---

## A1.10 Potencia recibida

$$
P_{Rx}=P_{Tx}-A_T
$$

$$
P_{Rx}=-9.5-3.504
$$

$$
\boxed{P_{Rx}\approx-13.0\text{ dBm}}
$$

Comparación:

$$
-13.0>-20
$$

El nivel recibido supera la sensibilidad mínima usada en el ejercicio.

---

## A1.11 Margen

$$
M=B-A_T
$$

$$
M=10.5-3.504
$$

$$
\boxed{M\approx7.0\text{ dB}}
$$

---

## A1.12 Retardo de propagación

Con:

$$
n_g=1.466
$$

$$
v=\frac{3\times10^8}{1.466}
$$

$$
v\approx2.046\times10^8\text{ m/s}
$$

Para `1260 m`:

$$
t_p=\frac{1260}{2.046\times10^8}
$$

$$
\boxed{t_p\approx6.16\ \mu s}
$$

---

## A1.13 Resultado

La solución seleccionada es, conceptualmente:

```text
Switch industrial
      │
     SFP
      │
panel/conectividad óptica
      │
   OS2 4F
      │
panel/conectividad óptica
      │
     SFP
      │
Switch industrial
```

Cumple según los datos utilizados:

- distancia;
- velocidad;
- ausencia de equipos intermedios;
- presupuesto óptico.

---

# B. Ejercicios de práctica

## Nivel básico

### Ejercicio B1 — Reserva de cable

> Ejercicio propuesto para práctica; no pertenece al material original.

Una ruta mide `650 m`. Se utiliza una reserva del `5 %`.

Calcule la longitud de diseño.

---

### Ejercicio B2 — Atenuación de fibra

> Ejercicio propuesto para práctica; no pertenece al material original.

Una fibra de `1.8 km` presenta `0.4 dB/km`.

Calcule la atenuación producida por la fibra.

---

### Ejercicio B3 — Conectores

> Ejercicio propuesto para práctica; no pertenece al material original.

Un enlace posee 6 eventos de conexión de `0.5 dB` cada uno.

Calcule la pérdida por conexiones.

---

### Ejercicio B4 — Número de fibras

> Ejercicio propuesto para práctica; no pertenece al material original.

Un enlace utiliza un par de fibras para operación dúplex y se desea dejar un segundo par completo como reserva.

¿Cuántas fibras debe contener como mínimo el cable?

---

## Nivel intermedio

### Ejercicio I1 — Presupuesto óptico

> Ejercicio propuesto para práctica; no pertenece al material original.

Un transceptor tiene:

$$
P_{Tx,\min}=-7.5\text{ dBm}
$$

y:

$$
P_{Rx,\text{sens}}=-18.5\text{ dBm}
$$

Calcule el presupuesto óptico.

---

### Ejercicio I2 — Pérdida total

> Ejercicio propuesto para práctica; no pertenece al material original.

Datos:

- longitud: `1.5 km`;
- atenuación: `0.35 dB/km`;
- 4 conexiones de `0.6 dB`;
- 2 empalmes de `0.1 dB`.

Calcule la pérdida total.

---

### Ejercicio I3 — Potencia recibida y margen

> Ejercicio propuesto para práctica; no pertenece al material original.

Un transceptor tiene:

- $P_{Tx,\min}=-8$ dBm;
- sensibilidad: `-20 dBm`.

La pérdida total es `5.2 dB`.

Calcule:

1. presupuesto;
2. potencia recibida;
3. margen;
4. indique si cumple.

---

### Ejercicio I4 — Retardo

> Ejercicio propuesto para práctica; no pertenece al material original.

Una fibra mide `2 km` y tiene:

$$
n_g=1.468
$$

Use:

$$
c=3\times10^8\text{ m/s}
$$

Calcule el retardo de propagación.

---

## Nivel aplicado

### Ejercicio A2 — Selección entre cobre y fibra

> Ejercicio propuesto para práctica; no pertenece al material original.

Una planta necesita conectar dos edificios separados `420 m`.

Condiciones:

- 1 Gbit/s;
- no se permiten equipos activos intermedios;
- hay motores y variadores en la ruta;
- el proveedor ofrece 1000BASE-T y un SFP óptico de 2 km.

Justifique qué alternativa debería continuar a la fase de cálculo.

No basta con escribir “fibra”.

---

### Ejercicio A3 — ¿El alcance nominal basta?

> Ejercicio propuesto para práctica; no pertenece al material original.

Un SFP tiene alcance nominal de `10 km`.

El enlace mide `4 km`.

Datos:

- fibra: `0.4 dB/km`;
- 8 conexiones de `0.75 dB`;
- 4 empalmes de `0.1 dB`;
- $P_{Tx,\min}=-9$ dBm;
- sensibilidad `-17 dBm`.

Determine si el enlace es aceptable según el presupuesto óptico.

---

### Ejercicio A4 — Diseño con crecimiento

> Ejercicio propuesto para práctica; no pertenece al material original.

Se necesita hoy un enlace dúplex convencional entre dos switches.

El responsable de mantenimiento exige que exista un enlace de reserva completo sin reemplazar el cable troncal.

1. ¿Cuántas fibras mínimas debería tener el cable?
2. Explique la razón.
3. ¿La cantidad de fibras modifica por sí sola la atenuación del par activo? Justifique.

---

# Soluciones

## Solución B1

$$
L=650(1.05)
$$

$$
\boxed{L=682.5\text{ m}}
$$

---

## Solución B2

$$
A_f=1.8(0.4)
$$

$$
\boxed{A_f=0.72\text{ dB}}
$$

---

## Solución B3

$$
A_c=6(0.5)
$$

$$
\boxed{A_c=3.0\text{ dB}}
$$

---

## Solución B4

Par activo:

$$
2F
$$

Par de reserva:

$$
2F
$$

Total:

$$
\boxed{4F}
$$

---

## Solución I1

$$
B=-7.5-(-18.5)
$$

$$
\boxed{B=11.0\text{ dB}}
$$

---

## Solución I2

### Fibra

$$
A_f=1.5(0.35)=0.525\text{ dB}
$$

### Conectores

$$
A_c=4(0.6)=2.4\text{ dB}
$$

### Empalmes

$$
A_s=2(0.1)=0.2\text{ dB}
$$

### Total

$$
A_T=0.525+2.4+0.2
$$

$$
\boxed{A_T=3.125\text{ dB}}
$$

---

## Solución I3

### Presupuesto

$$
B=-8-(-20)=12\text{ dB}
$$

### Potencia recibida

$$
P_{Rx}=-8-5.2=-13.2\text{ dBm}
$$

### Margen

$$
M=12-5.2=6.8\text{ dB}
$$

### Comprobación

$$
-13.2>-20
$$

Por tanto:

$$
\boxed{\text{cumple}}
$$

con:

$$
\boxed{M=6.8\text{ dB}}
$$

---

## Solución I4

$$
v=\frac{3\times10^8}{1.468}
$$

$$
v\approx2.04496\times10^8\text{ m/s}
$$

$$
t_p=\frac{2000}{2.04496\times10^8}
$$

$$
t_p\approx9.78\times10^{-6}\text{ s}
$$

$$
\boxed{t_p\approx9.78\ \mu s}
$$

---

## Solución A2

1000BASE-T no puede cubrir `420 m` mediante un único enlace convencional de `100 m`.

Como no se permiten equipos activos intermedios, esa alternativa queda descartada.

El SFP óptico de `2 km` sí supera el requisito de distancia:

$$
420<2000
$$

Además, el ambiente presenta fuentes de EMI.

Por tanto:

$$
\boxed{\text{la fibra debe continuar a la fase de verificación}}
$$

Aún faltaría comprobar:

- compatibilidad;
- pérdidas;
- potencia recibida;
- margen.

---

## Solución A3

### Fibra

$$
A_f=4(0.4)=1.6\text{ dB}
$$

### Conectores

$$
A_c=8(0.75)=6.0\text{ dB}
$$

### Empalmes

$$
A_s=4(0.1)=0.4\text{ dB}
$$

### Total

$$
A_T=1.6+6.0+0.4
$$

$$
\boxed{A_T=8.0\text{ dB}}
$$

### Presupuesto

$$
B=-9-(-17)=8.0\text{ dB}
$$

### Margen

$$
M=8.0-8.0=0\text{ dB}
$$

### Potencia recibida

$$
P_{Rx}=-9-8=-17\text{ dBm}
$$

El enlace llega exactamente al límite de sensibilidad utilizado.

Con el modelo ideal:

$$
M=0
$$

No existe holgura.

**Conclusión de ingeniería**

No debería considerarse una solución robusta con estos datos, porque cualquier pérdida adicional consumiría el enlace. El ejercicio muestra precisamente por qué el alcance nominal no es suficiente.

---

## Solución A4

1. Dos fibras para el enlace activo y dos para el enlace completo de reserva:

   $$
   \boxed{4F}
   $$

2. Se conserva un par independiente para contingencia o crecimiento.

3. No. La existencia de más fibras dentro del mismo cable no suma automáticamente pérdida al par que está transmitiendo. El presupuesto del enlace se calcula sobre el camino óptico efectivamente utilizado.
