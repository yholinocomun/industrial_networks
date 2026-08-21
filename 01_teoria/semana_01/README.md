# Semana 01 — Fundamentos de comunicaciones industriales

Esta semana introduce el marco conceptual desde el cual se estudiará el resto del curso de **EL4301 — Redes Industriales**. El objetivo es comprender qué distingue a una comunicación industrial de una comunicación genérica y cómo las necesidades de automatización han impulsado la evolución desde el cableado directo hasta arquitecturas conectadas mediante Ethernet industrial e IIoT.

La presentación oficial establece como objetivos explicar la evolución de las comunicaciones industriales, comparar los requisitos técnicos de OT e IT, conocer terminología básica, interpretar los niveles funcionales 0–4 de ISA-95 y evaluar arquitecturas jerárquicas, distribuidas e híbridas. \[PPT, diapositiva 2]

El sílabo ubica esta semana dentro del bloque **6.1 Fundamentos de comunicaciones industriales**, que comprende evolución histórica, convergencia OT/IT, terminología de automatización y transición desde la pirámide ISA-95 hacia arquitecturas más planas asociadas con IIoT. \[Sílabo, sección 6.1]

## Objetivos

Al finalizar el estudio de esta semana se espera poder:

* explicar qué característica funcional hace que una comunicación sea considerada industrial;
* reconocer la evolución general de las comunicaciones industriales;
* relacionar el cableado punto a punto, los buses de campo, Ethernet industrial e IIoT como etapas de dicha evolución;
* distinguir los requisitos generales de los entornos OT e IT;
* utilizar correctamente la terminología básica presentada en la sesión;
* interpretar los niveles funcionales de la arquitectura ISA-95 tratados en clase;
* relacionar los niveles de campo, control, supervisión y gestión con los sistemas industriales correspondientes;
* diferenciar las arquitecturas de automatización estudiadas;
* reconocer que la información industrial está asociada no solo a datos, sino también a restricciones temporales y consecuencias operacionales.

\[PPT, diapositivas 2–3]  
\[Sílabo, sección 6.1]

## Temas tratados

### 1\. Comunicación industrial

La presentación establece como idea inicial que:

> Una comunicación es industrial cuando sirve a una función del proceso.

La comunicación puede transportar valores, estados, comandos, eventos, alarmas, diagnósticos o transacciones. Además, la comunicación industrial implica una relación entre fuente, codificación, medio, acceso, protocolo, destino y tratamiento de errores.

La presentación sintetiza esta idea mediante:

**Comunicación industrial = transferencia de información + restricciones de servicio + consecuencias operacionales o físicas**

\[PPT, diapositiva 3]

### 2\. Evolución de las comunicaciones industriales

La presentación organiza la evolución mediante cuatro etapas generales:

1. **Cableado directo / punto a punto**

   * control electromecánico;
   * relés y contactores;
   * señales individuales cableadas directamente entre dispositivos.

   \[PPT, diapositiva 5]

2. **Buses de campo**

   * aparición de redes industriales digitales;
   * incorporación de PLC;
   * comunicación entre controladores, sensores y actuadores;
   * el cableado punto a punto deja de ser la única alternativa.

   La presentación menciona **Modbus, 1979** como referencia histórica. \[PPT, diapositiva 6]

3. **Ethernet industrial**

   * incorporación de Ethernet al entorno industrial;
   * crecimiento de sistemas DCS y SCADA;
   * necesidad de comunicaciones rápidas y confiables;
   * progresiva integración de control, supervisión y análisis.

   \[PPT, diapositiva 7]

4. **IIoT, edge y nube**

   * incorporación de OPC UA, MQTT y esquemas publicación–suscripción;
   * presencia de edge computing y TSN;
   * orientación hacia fábricas conectadas, flexibles e inteligentes.

   \[PPT, diapositiva 8]

La secuencia conceptual puede visualizarse como:

```text
Cableado punto a punto
        ↓
Buses de campo
        ↓
Ethernet industrial
        ↓
IIoT + edge + nube
```

### 3\. Terminología básica de redes industriales

La presentación contiene una sección específica de terminología industrial. El documento principal de la clase desarrollará únicamente los conceptos efectivamente presentes en las fuentes y evitará incorporar términos únicamente porque aparezcan previstos en el sílabo.

\[PPT, sección “Terminología”]

### 4\. Convergencia OT/IT

La Semana 1 considera la comparación entre los requisitos de:

* **OT — Operational Technology**
* **IT — Information Technology**

Este tema forma parte explícita de los objetivos de la sesión y del contenido 6.1.2 del sílabo. \[PPT, diapositiva 2] \[Sílabo, sección 6.1.2]

El desarrollo detallado, las diferencias específicas y cualquier tabla comparativa se conservarán en `clases/clase\\\_01.md`, utilizando únicamente los criterios indicados por la presentación.

### 5\. ISA-95 y niveles funcionales

La presentación establece como objetivo interpretar los **niveles funcionales 0–4 de ISA-95**. \[PPT, diapositiva 2]

El sílabo relaciona este bloque con la terminología:

* proceso;
* campo;
* control;
* supervisión;
* MES;
* ERP.

También plantea la evolución desde la pirámide de automatización ISA-95 hacia arquitecturas más planas asociadas a IIoT. \[Sílabo, secciones 6.1.3–6.1.4]

### 6\. Arquitecturas de automatización

La presentación señala explícitamente el análisis de:

* arquitecturas jerárquicas;
* arquitecturas distribuidas;
* arquitecturas híbridas.

\[PPT, diapositiva 2]

Las características, ventajas, limitaciones y relaciones entre estas arquitecturas serán desarrolladas en el documento principal de la clase únicamente hasta el nivel que permita justificar el material oficial.

## Clases

* [`clases/clase\\\_01.md`](./clases/clase_01.md) — Desarrollo académico de **Fundamentos de comunicaciones industriales**.

> Estado actual: la presentación oficial ha sido identificada y revisada. No se dispone todavía, entre los materiales asociados inequívocamente a Semana 1, de una transcripción completa de la explicación oral del profesor.

## Material

### Material principal

* `slides/Sem1\\\_Fundamentos de comunicaciones industriales.pdf`

  * Presentación oficial de la sesión.
  * 26 diapositivas.
  * Tema principal: fundamentos de comunicaciones industriales.

### Material de referencia del curso

* `00\\\_curso/silabo/SILABO\\\_EL4301\\\_2026-2.pdf`

  * Define los resultados de aprendizaje y el alcance general del curso.
  * El bloque 6.1 corresponde a **Fundamentos de comunicaciones industriales**.

### Fuentes todavía necesarias para completar la reconstrucción oral

* transcripción completa de la clase correspondiente a Semana 1, si existe;
* notas adicionales o ejemplos desarrollados oralmente que no estén contenidos en las diapositivas.

## Ejercicios

Los ejercicios y actividades correspondientes a esta semana se organizarán en:

* [`ejercicios/ejercicios.md`](./ejercicios/ejercicios.md)

Dado el carácter conceptual del material identificado hasta ahora, los ejercicios podrán concentrarse en:

* clasificación de conceptos;
* interpretación de situaciones industriales;
* comparación entre alternativas;
* identificación de niveles de automatización;
* análisis de arquitecturas;
* justificación de decisiones.

No se incorporarán ejercicios numéricos si las fuentes de la semana no presentan métodos de cálculo que los sustenten.

## Repaso

Para consolidar la semana se utilizarán:

* [`repaso/resumen.md`](./repaso/resumen.md) — repaso de 5–10 minutos;
* [`repaso/preguntas.md`](./repaso/preguntas.md) — preguntas de active recall organizadas por nivel.

La secuencia de estudio recomendada dentro del repositorio es:

```text
clases/clase\\\_01.md
        ↓
repaso/resumen.md
        ↓
ejercicios/ejercicios.md
        ↓
repaso/preguntas.md
        ↓
autoevaluación
```

## Conexión con otras semanas

### Hacia Semana 2

La Semana 1 responde principalmente a preguntas como:

* ¿qué caracteriza una comunicación industrial?;
* ¿por qué evolucionaron las redes industriales?;
* ¿qué actores y niveles existen dentro de una arquitectura de automatización?

La siguiente etapa del curso, según el sílabo, introduce **interfaces de comunicación industrial**, incluyendo señales, interfaces seriales y medios físicos. \[Sílabo, sección 6.2]

La relación conceptual prevista es:

```text
Semana 1
Fundamentos y necesidades de comunicación
        ↓
Semana 2
Interfaces y medios que permiten implementar esas comunicaciones
```

Esta relación deberá validarse y detallarse utilizando el material real de Semana 2.

### Hacia Semana 3

El sílabo continúa con **topologías de red y arquitectura de la automatización industrial**, incluyendo topologías físicas y los modelos CIM e ISA-95. \[Sílabo, sección 6.3]

La Semana 3 retoma y amplía conceptos introducidos aquí, particularmente:

* organización de dispositivos;
* niveles de automatización;
* arquitectura industrial;
* ISA-95;
* distribución de los sistemas de control.

La relación general es:

```text
Fundamentos
    ↓
Interfaces y medios
    ↓
Organización de los nodos y arquitectura de red
```

## Estado de estudio

* \[x] Material oficial de Semana 1 revisado
* \[ ] Transcripción completa de la clase procesada
* \[ ] Documento principal `clases/clase\\\_01.md` completado
* \[ ] Ejercicios dominados
* \[ ] Preguntas de repaso completadas
* \[ ] Repaso final realizado

