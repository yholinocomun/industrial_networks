# Lección 1. Qué estamos comunicando y para qué

Base: **Sem1, pp. 3–24**. Primero comprende la función; después calcula el tráfico. [Volver a la ruta](00_LEEME.md).

## 1. Un ejemplo que usaremos como referencia

Imagina un tanque. Un sensor mide su nivel, un PLC decide si debe llenarlo y una válvula deja pasar agua. Una HMI permite al operador ver el estado. Un sistema de gestión registra cuánto se produjo.

La red transporta información diferente: una medida de nivel, una orden de apertura, una alarma de nivel alto o un registro de producción. Todos son datos, pero no tienen las mismas necesidades. Una orden de cerrar la válvula pierde utilidad si llega después del desborde.

Por eso una comunicación industrial combina **información, restricciones de servicio y consecuencias físicas u operacionales**. Importa que el dato sea correcto y, cuando el proceso lo exige, que llegue oportunamente. Mucha velocidad por sí sola no garantiza un tiempo máximo de respuesta.

## 2. Vocabulario sin mezclar conceptos

| Concepto | En el tanque |
|---|---|
| Dispositivo | El equipo físico: sensor, PLC, switch |
| Nodo | Un participante de la comunicación |
| Enlace | Una conexión entre dos interfaces |
| Segmento | Una parte delimitada de la red; sus límites dependen de la tecnología |
| Medio | Cobre, fibra o medio radioeléctrico por el que viaja la señal |
| Interfaz física | Cómo un equipo produce y recibe la señal |
| Protocolo | Reglas de formato, significado y procedimiento del intercambio |
| Dato de proceso | Nivel medido o posición de la válvula |
| Diagnóstico | Información sobre el estado del equipo o la comunicación |

**RS-485 y Modbus no son sinónimos.** RS-485 describe aspectos eléctricos; Modbus define operaciones y datos. Que dos personas tengan teléfonos compatibles no asegura que entiendan el mismo idioma: es una analogía útil, aunque una pila de protocolos tiene más niveles.

## 3. Tres preguntas independientes

1. **¿Quién inicia o produce la información?** Cliente–servidor, maestro–esclavo o productor–consumidor.
2. **¿Quién la recibe?** Unicast, multicast o broadcast.
3. **¿En qué sentidos se puede transmitir?** Simplex, half-duplex o full-duplex, que estudiaremos en semana 2.

No mezcles las respuestas. Broadcast no significa simplex y maestro–esclavo no es una topología de cableado.

En cliente–servidor, el cliente solicita y el servidor responde. En el bus serial clásico de Modbus, históricamente se llaman maestro y esclavo. En productor–consumidor, un productor pone a disposición un dato que pueden consumir otros nodos; no necesariamente recibe una solicitud individual por cada consumidor.

Unicast tiene un destinatario; multicast un grupo; broadcast todos los participantes del dominio correspondiente. «Todos» no significa todos los equipos del mundo ni necesariamente todos los de la planta.

## 4. Evolución y arquitectura de control

La evolución general de las diapositivas es cableado individual → buses digitales compartidos → Ethernet industrial → integración de información con IIoT. Las tecnologías anteriores siguen coexistiendo; la secuencia no significa que una haya desaparecido al aparecer la siguiente.

| Arquitectura | Dónde se decide | Consecuencia que debes entender |
|---|---|---|
| Centralizada | Un controlador concentra la lógica | Es fácil identificar la autoridad de control, pero su falla afecta mucho |
| Descentralizada | Subsistemas con autonomía | Cada parte puede resolver tareas propias |
| Distribuida | Varios controladores ejecutan tareas coordinadas | La comunicación entre ellos pasa a ser parte del funcionamiento |
| Híbrida | Control local con coordinación o supervisión central | Una pérdida de supervisión puede permitir conservar funciones locales, si así se diseñó |

Un sistema con varios PLC no es automáticamente tolerante a cualquier falla. Hay que preguntar qué sucede si falla un PLC, un enlace, el switch o la alimentación.

## 5. OT e IT

OT interactúa con el proceso físico: disponibilidad, integridad del mando y tiempos adecuados pueden ser decisivos. IT se centra en información y servicios del negocio, donde también importan disponibilidad e integridad, además de confidencialidad y escalabilidad. Las prioridades concretas dependen del riesgo; evita memorizar una jerarquía universal rígida.

Converger OT e IT permite compartir datos de producción. No significa que el lazo crítico de una válvula deba depender de una aplicación remota. El material insiste en conservar control local y fronteras de integración.

## 6. Cálculo resuelto: cuánto tráfico genera una variable

**Problema de Sem1 p. 14.** Un productor genera 100 bytes cada 10 ms y tres consumidores necesitan el mismo dato. Compara el tráfico que el productor inyecta mediante tres envíos unicast y un envío multicast. Se pide solo información útil, sin cabeceras.

**Paso 1. Explica la operación.** Una tasa es una cantidad dividida entre el tiempo empleado. Si la quieres en bit/s, convierte bytes a bits y milisegundos a segundos.

\[
100\ \text{bytes}\times8=800\ \text{bits},\qquad10\ \text{ms}=0.010\ \text{s}
\]

**Paso 2. Calcula un flujo.**

\[
R=\frac{800}{0.010}=80\,000\ \text{bit/s}=80\ \text{kbit/s}
\]

**Paso 3. Cuenta cuántas copias origina el productor.**

\[
R_{unicast}=3(80)=240\ \text{kbit/s}
\]

\[
R_{multicast}=80\ \text{kbit/s}
\]

**Interpretación.** El ahorro en la salida del productor es 160 kbit/s de payload. La red puede replicar el multicast en distintos puertos: esto no significa que todo el conjunto de enlaces transporte solamente una copia. Tampoco hemos contado overhead.

**Nuevo ejemplo resuelto.** Son 24 bytes cada 20 ms para cuatro consumidores:

\[
24(8)=192\ \text{bits};\quad20\ \text{ms}=0.020\ \text{s}
\]
\[
R=192/0.020=9600\ \text{bit/s}=9.6\ \text{kbit/s}
\]
\[
R_{unicast}=4(9.6)=38.4\ \text{kbit/s};\quad R_{multicast}=9.6\ \text{kbit/s}
\]

Si te piden bytes/s, no multipliques por 8: 24/0.020 = 1200 bytes/s. Usaremos k = 1000 en tasas de comunicación. Escribe siempre la unidad para no confundir bit/s con byte/s.

## 7. Comprueba comprensión

1. Un mensaje de cierre llega sin errores, pero demasiado tarde. ¿La comunicación cumplió su función?
2. El PLC consulta un sensor por un bus de dos hilos y espera su respuesta. Clasifica rol, destinatario y simultaneidad.
3. Un productor envía 40 bytes cada 10 ms a cinco consumidores. Calcula las dos tasas de salida.

**Respuestas razonadas.** 1: No cumplió el requisito temporal. 2: PLC cliente/maestro, sensor servidor/esclavo; unicast; half-duplex para ese bus. 3: 40×8/0.01 = 32 kbit/s; cinco unicast = 160 kbit/s; un multicast = 32 kbit/s de payload en la salida del productor.

**Antes de avanzar:** debes poder explicar por qué «dato correcto», «dato a tiempo» y «capacidad suficiente del enlace» son comprobaciones distintas.
