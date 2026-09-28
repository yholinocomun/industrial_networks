# Lección 3. Cómo organizar los equipos y qué pasa si algo falla

Base: **Sem3, pp. 4–29**, y Sem1 pp. 15–24. [Ruta](00_LEEME.md).

## 1. Dos dibujos diferentes de la misma red

La topología física indica cómo están conectados los equipos. La lógica describe cómo circula la comunicación o cómo se accede al medio. Un cableado con forma de anillo no obliga a que todos los mensajes circulen permanentemente alrededor de él.

Un ejemplo del curso es MRP: existe un anillo físico, pero en operación normal se bloquea un enlace para evitar el bucle de datos. Ante una falla, el mecanismo puede habilitar el camino alternativo. Basta comprender esta función; aquí no configuraremos el protocolo.

El token de PROFIBUS también forma un anillo **lógico entre maestros**, aunque el cable sea un bus. El esclavo responde a su maestro; no recibe el token.

## 2. Comparación que debes poder justificar

| Topología | Estructura | Ventaja | Falla o costo a considerar |
|---|---|---|---|
| Bus | Un troncal compartido | Poco cable para nodos a lo largo de una línea | Una falla en el troncal puede afectar al segmento |
| Estrella | Cada nodo conecta a un centro | Diagnóstico y aislamiento por puerto | El switch central es crítico; requiere más enlaces |
| Línea/cadena | Equipos conectados sucesivamente | Aprovecha un recorrido lineal | Un corte o equipo intermedio puede aislar los siguientes |
| Anillo | Se cierra un recorrido | Puede ofrecer camino alternativo | Necesita un mecanismo adecuado para gestionar el anillo |
| Árbol | Varias ramas jerárquicas | Permite organizar áreas | Una falla del enlace superior afecta una rama completa |
| Malla | Múltiples caminos | Ofrece alternativas frente a fallas | Más interfaces, enlaces y gestión |
| Mixta | Combina estructuras | Se adapta a sectores distintos | Hay que analizar cada punto de dependencia |

No respondas «anillo = redundancia garantizada». El dibujo por sí solo no indica protocolo, tiempo de recuperación, alimentación ni tolerancia a fallas simultáneas.

## 3. Redundancia a la profundidad de la semana 3

MRP y DLR gestionan anillos. La frase de la diapositiva «DLR funciona lógicamente como estrella» no es una descripción general correcta: el supervisor bloquea tráfico en un camino durante funcionamiento normal y cambia ese estado frente a fallas. [ODVA, guía DLR, §3.2](https://www.odva.org/wp-content/uploads/2020/05/PUB00316R2_Guidelines-for-Using-Device-Level-Ring-DLR-with-EtherNetIP.pdf).

HSR transmite copias en ambos sentidos del anillo y el receptor elimina duplicados. PRP utiliza dos redes independientes y también acepta la primera copia y elimina la otra. La continuidad sin reconvergencia depende del tipo de falla contemplado y de que exista un camino sano. «0 ms de recuperación» no significa que una trama viaje en tiempo cero.

En PRP, dos cables conectados al mismo switch y la misma alimentación no equivalen necesariamente a dos redes independientes. En cualquier propuesta, identifica qué componente podría hacer fallar ambos caminos.

VLAN aparece en Sem3 como segmentación lógica de capa 2. Para esta preparación basta comprender que puede separar dominios de tráfico aun compartiendo infraestructura. No se necesita descomponer la etiqueta 802.1Q del examen anterior.

## 4. CIM e ISA-95: función antes que etiqueta

CIM busca integrar producción, control y gestión mediante información. La integración **vertical** conecta funciones de campo/control con supervisión, operaciones y negocio. La **horizontal** conecta procesos o líneas del mismo ámbito.

La pirámide simplificada de Sem3 p. 28 usa:

| Nivel en el esquema docente CIM | Referencia usada en clase |
|---|---|
| 0 | Proceso, sensores y actuadores |
| 1 | Controladores/PLC |
| 2 | HMI y SCADA de supervisión |
| 3 | MES, gestión de operaciones |
| 4 | ERP, planificación y negocio |

**Precisión para evitar confusiones:** esa asignación de equipos es una simplificación docente. En la descripción funcional de ISA-95, nivel 0 es el proceso físico; nivel 1, sensado y manipulación; nivel 2, supervisión y control; nivel 3, gestión de operaciones; nivel 4, planificación y logística. Un equipo puede apoyar varias funciones. Si te preguntan por la pirámide mostrada en clase, identifica explícitamente ese esquema; si te preguntan por ISA-95, describe las funciones. [ISA, descripción del modelo](https://www.isa.org/standards-and-publications/isa-standards/isa-95-standard).

No dibujes ISA-95 como una ruta obligatoria de paquetes. Una jerarquía funcional no obliga a atravesar físicamente cinco equipos ni define por sí sola dónde colocar switches.

## 5. Caso resuelto: elegir y defender una estrella

**Enunciado.** Ocho estaciones se encuentran alrededor de un gabinete. Se quiere localizar fácilmente qué conexión falla. Los recorridos individuales están dentro del límite del medio. ¿Qué topología propondrías y cuál es su debilidad?

**Razonamiento.** Una estrella conecta cada estación a un puerto del switch. Al fallar un cable de una estación, las demás conexiones pueden seguir disponibles. La localización por puerto facilita el diagnóstico. Su debilidad es la dependencia del switch y su alimentación. Si se exige supervivencia a la falla del centro, falta diseñar redundancia.

**Conteo manual.** Si el mismo switch conecta ocho estaciones y un PLC, necesita al menos 8 + 1 = 9 puertos disponibles para esos enlaces. No basta comprar «un switch de ocho puertos» porque hay ocho estaciones: el PLC también ocupa uno. Si se reserva otro puerto de subida, se necesitan diez.

## 6. Caso resuelto: falla en una línea

PLC → E/S1 → E/S2 → E/S3. Se corta el enlace E/S1–E/S2.

El PLC mantiene su enlace hacia E/S1. E/S2 y E/S3 quedan separadas de él si no existe otro camino. El funcionamiento físico de cada equipo y sus salidas tras perder comunicación depende de la configuración: no se puede deducir del dibujo que todas las válvulas cerrarán o permanecerán abiertas.

## 7. Preguntas para razonar

1. Un alumno afirma que toda red distribuida es inmune a fallas. Explica el error.
2. En PROFIBUS, ¿el anillo lógico implica un cable cerrado?
3. Una HMI muestra alarmas y un ERP planifica compras. Ubícalos en la pirámide simplificada del curso.
4. ¿Dos fibras de reserva dentro del mismo cable garantizan continuidad si se corta ese cable?

Respuestas: 1) pueden existir dependencias comunes. 2) no; el token circula entre maestros sobre el medio disponible. 3) HMI 2; ERP 4. 4) no, el mismo corte puede afectar ambas.
