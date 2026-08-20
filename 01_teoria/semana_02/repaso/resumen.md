# Resumen — Semana 02

## 1. Panorama general

Semana 2 estudia cómo seleccionar y validar físicamente un enlace Ethernet industrial.

El caso principal parte de una comunicación entre edificios de aproximadamente `1200 m`, `1 Gbit/s`, con fuerte ruido electromagnético y sin posibilidad de instalar switches intermedios.

La solución se construye en este orden:

```text
requisitos
   ↓
descartar alternativas
   ↓
seleccionar fibra y SFP
   ↓
calcular longitud
   ↓
calcular pérdidas
   ↓
presupuesto óptico
   ↓
potencia recibida
   ↓
margen
   ↓
retardo
   ↓
conclusión
```

[Clase, sección: ejercicio de enlace óptico]

---

## 2. Conceptos que debo saber

- RJ45;
- M12;
- M8;
- LC;
- switch industrial;
- SFP;
- cobre Ethernet;
- fibra multimodo;
- fibra monomodo;
- OS2;
- atenuación;
- conexión óptica;
- empalme;
- sensibilidad;
- presupuesto óptico;
- margen óptico;
- retardo de propagación.

---

## 3. Definiciones esenciales

| Concepto | Definición corta |
|---|---|
| RJ45 | Conector común en Ethernet sobre cobre. |
| M12 | Conector circular industrial; en clase se resalta su fijación mecánica. |
| M8 | Conector industrial compacto. |
| LC | Conector de fibra utilizado en el ejercicio. |
| SFP | Transceptor insertable que vincula el puerto del switch con el medio óptico. |
| OS2 | Categoría de fibra monomodo, típicamente 9/125 µm. |
| Atenuación | Reducción de potencia de la señal. |
| Sensibilidad Rx | Mínima potencia de recepción requerida por el receptor según especificación. |
| Presupuesto óptico | Máxima pérdida disponible entre Tx mínimo y sensibilidad Rx. |
| Margen | Presupuesto que queda después de descontar las pérdidas. |
| Retardo | Tiempo de propagación de la señal por el enlace. |

---

## 4. Comparaciones esenciales

### RJ45 vs M12

| RJ45 | M12 |
|---|---|
| práctico para patching | fijación mecánica industrial |
| fácil conexión/desconexión | conexión roscada según el ejemplo |
| habitual en cobre Ethernet | usado en equipos industriales |

### Cobre vs fibra en el ejercicio

| Cobre | Fibra |
|---|---|
| 100 m por enlace 1000BASE-T | puede superar 1.2 km con óptica apropiada |
| exigiría equipos intermedios | puede ser punto a punto entre switches |
| ambiente EMI desfavorable | apropiada frente a EMI |
| descartado | seleccionado |

### Multimodo vs monomodo del proveedor

| Multimodo | Monomodo |
|---|---|
| 550 m | 10 km |
| no cumple 1200 m | sí cumple |
| descartado | continúa |

> No memorizar `550 m` como límite universal de fibra multimodo.

---

## 5. Fórmulas

### Longitud de diseño

$$
L=L_0(1+r)
$$

### Pérdida de fibra

$$
A_f=\alpha L
$$

### Pérdida de conectores

$$
A_c=N_c a_c
$$

### Pérdida total

$$
A_T=A_f+A_c+A_s
$$

### Presupuesto óptico

$$
B=P_{Tx,\min}-P_{Rx,\text{sens}}
$$

### Potencia recibida

$$
P_{Rx}=P_{Tx}-A_T
$$

### Margen

$$
M=B-A_T
$$

### Velocidad en fibra

$$
v=\frac{c}{n_g}
$$

### Retardo

$$
t_p=\frac{L}{v}
$$

---

## 6. Ejemplo que debo poder resolver

### Datos

$$
L_0=1200\text{ m}
$$

$$
r=0.05
$$

$$
\alpha=0.4\text{ dB/km}
$$

$$
N_c=4
$$

$$
a_c=0.75\text{ dB}
$$

$$
P_{Tx,\min}=-9.5\text{ dBm}
$$

$$
P_{Rx,\text{sens}}=-20\text{ dBm}
$$

### Resultados

$$
L=1260\text{ m}=1.26\text{ km}
$$

$$
A_f=0.504\text{ dB}
$$

$$
A_c=3.0\text{ dB}
$$

$$
A_T=3.504\text{ dB}\approx3.5\text{ dB}
$$

$$
B=10.5\text{ dB}
$$

$$
P_{Rx}\approx-13.0\text{ dBm}
$$

$$
M\approx7.0\text{ dB}
$$

$$
t_p\approx6.16\ \mu s
$$

---

## 7. Relaciones importantes

```text
distancia grande
      ↓
cobre deja de cumplir
      ↓
se evalúa fibra
      ↓
transceptor debe alcanzar distancia
      ↓
se calculan pérdidas
      ↓
se compara con presupuesto óptico
```

```text
Tx mínimo
   ↓
pérdidas del enlace
   ↓
potencia recibida
   ↓
sensibilidad Rx
```

```text
2 fibras activas
      +
2 fibras de reserva
      ↓
OS2 4F
```

---

## 8. Errores frecuentes

- pensar que Ethernet siempre significa RJ45;
- llamar “distancia máxima del Cat 6” al límite de 1000BASE-T sin contexto;
- atribuir 550 m a toda fibra multimodo;
- pensar que OS2 equivale automáticamente a outdoor;
- aprobar un enlace solo porque el SFP anuncia 10 km;
- olvidar conectores o empalmes;
- confundir dB y dBm;
- usar 0.75 dB como constante universal para LC;
- no revisar compatibilidad SFP/fibra/conector;
- confundir número de conectores físicos con número de eventos de conexión;
- ignorar la inconsistencia de la transcripción sobre 3 vs 4 conexiones.

---

## 9. Checklist de dominio

- [ ] Puedo explicar por qué M12 puede preferirse frente a RJ45 en una conexión industrial.
- [ ] Puedo explicar para qué sirve un SFP.
- [ ] Puedo justificar por qué el cobre se descarta en el caso de 1200 m.
- [ ] Puedo explicar por qué no debo generalizar los 550 m de la opción multimodo.
- [ ] Puedo justificar la elección de OS2 en el ejercicio.
- [ ] Puedo calcular el 5 % de reserva.
- [ ] Puedo calcular pérdida por fibra.
- [ ] Puedo sumar pérdidas por conexiones.
- [ ] Puedo calcular presupuesto óptico.
- [ ] Puedo calcular potencia recibida.
- [ ] Puedo calcular margen.
- [ ] Puedo decidir si el enlace cumple.
- [ ] Puedo calcular el retardo de propagación.
- [ ] Puedo explicar las ambigüedades detectadas en la transcripción.

---

## 10. Resumen ultra corto

1. No todo Ethernet usa RJ45.
2. M12 destaca por fijación mecánica; M8 por compactación.
3. El enlace del ejercicio es `1200 m`, `1 Gbit/s`, entre edificios y con alto EMI.
4. 1000BASE-T se limita a `100 m`, por lo que el cobre se descarta sin equipos intermedios.
5. La opción multimodo de `550 m` no cumple; la monomodo de `10 km` sí pasa el filtro de distancia.
6. Se selecciona OS2 `9/125 µm`, 4F, con `0.4 dB/km`.
7. `1200 × 1.05 = 1260 m`.
8. Pérdida total reconstruida: `≈3.5 dB`.
9. Presupuesto: `10.5 dB`; potencia recibida: `≈-13 dBm`; margen: `≈7 dB`.
10. El enlace es aceptable y el retardo es del orden de `6 µs`.
