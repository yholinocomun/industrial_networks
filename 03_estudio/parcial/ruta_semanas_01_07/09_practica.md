# Cuaderno de práctica: 28 actividades

[Ruta](00_LEEME.md) · [Solucionario separado](10_solucionario.md).

Todos los ejercicios de esta página son propuestos para esta preparación; no son preguntas oficiales nuevas del profesor. Usa papel y calculadora. Antes de operar escribe: **datos → qué se pide → modelo/fórmula → unidades → sustitución → resultado → decisión**. No mires la solución hasta haber escrito al menos un intento.

## Semana 1

**1. Información y oportunidad.** Una alarma informa correctamente que el tanque llegó a su máximo, pero llega cinco segundos después del desborde. Explica por qué verificar solo errores de bits no basta. Compara con un registro diario de producción que llega cinco segundos tarde.

**2. Clasifica sin mezclar.** Un PLC consulta a un único medidor por un bus RS-485 de dos hilos; el medidor responde. Clasifica roles, destinatarios y modo de transmisión. Después explica qué cambia si un productor distribuye un mismo valor a un grupo de consumidores.

**3. Tasa útil.** Un productor genera 48 bytes cada 12 ms. Tres consumidores necesitan los datos. Calcula la tasa útil por flujo, el tráfico que inyecta el productor con tres unicast y con multicast. Expresa el resultado en kbit/s y aclara qué overhead no se consideró.

## Semana 2

**4. Escalamiento.** Un transmisor representa 2–12 bar mediante 4–20 mA. Se leen 10 mA. Calcula la presión y explica por qué ni 10/20 ni 10/16 son la fracción correcta del rango.

**5. Error de tensión.** Fuente de 10 V, R_out = 100 Ω, R_in = 100 kΩ. Cable: 50 m de recorrido y 60 Ω/km por conductor. Calcula resistencia de ida y retorno, tensión de entrada y error %FS. El máximo permitido es 0.1 %FS. Considera solo efectos resistivos.

**6. Señal diferencial.** V_A = 3.1 V y V_B = 1.7 V. Un ruido común suma 0.6 V a ambas. Calcula V_AB antes y después. Explica una limitación de esta inmunidad.

**7. Polling.** Diez equipos; query de 8 bytes, response de 13 bytes; 11 bits/carácter; R = 19200 bit/s; preparación 2 ms. Usa t_3.5 = 3.5×11/R y el solapamiento de la semana 2. ¿Cumple una ronda continua de 170 ms? Muestra t_query, t_response, silencio, transacción y ronda.

**8. Canal de cobre.** Ruta 87 m, reserva 3 m en cada extremo y patch cords 4 m totales. Límite 100 m. ¿Cumple? ¿Cuántos metros adicionales quedarían disponibles dentro de ese límite?

**9. Fibra.** Ruta 900 m, reserva 10 %, atenuación 0.4 dB/km, cuatro conexiones de 0.5 dB y dos empalmes de 0.1 dB. Tx mínimo −8 dBm; sensibilidad −19 dBm. Óptica y fibra compatibles, alcance nominal 2 km. Margen exigido 3 dB. Calcula longitud, pérdidas, presupuesto, recepción y margen. Para propagación usa n_g = 1.467 y c = 3×10⁸ m/s.

**10. Sin holgura.** Un enlace pierde 8 dB. El transmisor mínimo es −9 dBm y la sensibilidad −17 dBm. ¿Qué valor tiene el margen? ¿Cumple si el proyecto exige 3 dB?

**11. Tramos y equipos.** Una ruta de cobre de 430 m requiere 5 % de reserva instalada. Cada enlace acepta 100 m. Calcula enlaces mínimos y switches intermedios entre los dos equipos extremos, suponiendo que todos pueden colocarse donde resulte necesario.

## Semanas 3 y 4

**12. Falla y topología.** En una estrella se corta el cable de una estación. En una cadena se corta el enlace entre el segundo y tercer equipo. Compara el efecto sobre el resto y menciona el punto de falla común de la estrella.

**13. Capas.** Ubica estas funciones: a) señal diferencial; b) construcción/verificación de una trama FDL; c) encaminamiento IP; d) transporte TCP; e) Read Holding Registers. Explica por qué tener el cable correcto no resuelve una dirección de registro equivocada.

**14. Bases y tamaños.** Convierte 371 decimal a dos bytes hexadecimales; convierte 260H a decimal y a su residuo módulo 256; indica cuántos registros Modbus ocupa un FLOAT32. Muestra operaciones.

**15. FLOAT32.** Representa 18.75 a mano en IEEE-754 de 32 bits: binario, normalización, signo, exponente, fracción y bytes hexadecimales. No uses un conversor externo.

## Semana 5

**16. Lectura.** Servidor 7; leer tres Input Registers desde la referencia 30011. Sus valores son 10, 100 y 1000. Escribe solicitud y respuesta **antes del CRC**, identificando cada campo. Usa la convención 30001 → offset 0.

**17. Offset de fabricante.** El manual entrega explícitamente offset 25, dos registros y lectura FC04; servidor 126. Escribe el cuerpo de la petición. ¿Qué error cometerías si transmites 0018H como dirección?

**18. Escritura múltiple.** Servidor 2, escribir 100 y 200 en Holding Registers desde 40005. Usa FC16 decimal. Construye el cuerpo de solicitud y respuesta normal, sin CRC. ¿Por qué la respuesta tiene menos bytes?

**19. CRC manual.** Parte de FFFFH y procesa únicamente el byte 01 mediante las ocho iteraciones de CRC-16/MODBUS. Muestra el XOR inicial y cada paso. Esto es un ejercicio del algoritmo, no una trama Modbus completa. Después indica el orden de transmisión de un CRC numérico 0BC4H.

## Semana 6

**20. Segmentación.** Un maestro y 54 esclavos PROFIBUS DP deben cubrir 420 m a 1.5 Mbit/s. Usa 200 m y 32 cargas por segmento. Propón segmentos, repetidores y distribución de esclavos, contando las interfaces de los repetidores en cada segmento.

**21. SD1.** Construye `10 DA SA FC FCS 16` para destino 09H, origen 02H y FC 6CH. Calcula FCS a mano. ¿Cuántos bytes tiene el telegrama?

**22. SD2.** Respuesta desde esclavo 09H a maestro 02H, FC 08H. Datos: `41 A0 00 00 80`, donde los primeros cuatro bytes representan 20.0 y el último el estado. Calcula LE/LEr, FCS y longitud total; escribe la trama completa. Separa dato y calidad.

**23. SAP.** Verifica longitud y FCS de `68 06 06 68 83 82 6D 3C 3E 01 ED 16`. ¿Por qué no debes sumar 03 y 02 en lugar de 83 y 82? ¿Cuáles son las direcciones base?

**24. Alimentación PA.** Fuente/acondicionador de 18 V con capacidad de 200 mA; trunk 600 m, resistencia de lazo 44 Ω/km; seis transmisores de 12 mA y cuatro posicionadores de 18 mA. Concentra las cargas al final, ignora spurs. Calcula corriente, caída, tensión y margen sobre 9 V. ¿Permite declarar seguridad intrínseca?

## Semana 7

**25. AS-i: E/S y consumo.** Necesitas 176 entradas y 111 salidas. Solo se ofrecen módulos A/B de 4E/3S; puedes asignar libremente señales. Cada módulo consume 70 mA, incluidas sus cargas. Calcula módulos, E/S sobrantes y corriente. Hay 62 direcciones disponibles y una fuente de 4 A. ¿Qué comprobaciones pasan? ¿Qué falta para aprobar el conjunto?

**26. AS-i: tiempo ideal.** Adopta 14 bits de llamada, pausa de 2 bits, respuesta de 7 bits y pausa de 2 bits. Cada bit dura 6 μs. Calcula un intercambio y una ronda ideal de 20 intercambios. ¿Por qué ese resultado no describe automáticamente el plazo de una variable analógica transmitida en varias transacciones?

**27. H1: detecta qué falla.** Catorce instrumentos de 20 mA. Fuente 24 V/250 mA; trunk 800 m; catorce spurs de 80 m; resistencia de lazo 44 Ω/km; tensión mínima 9 V. Usa 1900 m totales y el límite de spur para 13–14 dispositivos: 90 m. Concentra la carga al final del trunk y desprecia otras caídas. Verifica longitud total, cada spur, corriente y tensión. No reduzcas la conclusión a un único «sí/no».

**28. Selección justificada.** Elige la tecnología más coherente entre Modbus RTU, PROFIBUS DP, AS-i y H1 para: a) módulos binarios sencillos de sensores/actuadores; b) periferia descentralizada con telegramas FDL; c) instrumentos con bloques AI/PID/AO distribuidos; d) medidor cuyo mapa entrega Holding Registers. Para cada elección menciona un dato adicional que verificarías antes de comprar equipos.

## Registro personal

Marca cada ejercicio: **sin ayuda / con pista / debo repetir**. Al corregir, anota el tipo de error: concepto, interpretación del enunciado, unidades, aritmética o conclusión. Repite el procedimiento desde una hoja en blanco; copiar la solución no reemplaza la práctica.
