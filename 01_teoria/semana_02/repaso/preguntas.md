# Preguntas de repaso — Semana 02

Las preguntas están organizadas para practicar **active recall**. Intenta responder sin mirar la sección de respuestas.

---

## Nivel 1 — Memoria

1. ¿Qué tres conectores Ethernet/industriales se mencionan al inicio de la clase?
2. ¿Qué característica mecánica de M12 destaca el profesor?
3. ¿Qué conector óptico aparece en el ejercicio?
4. ¿Qué función cumple un módulo SFP?
5. ¿Cuál es la distancia nominal del enlace principal?
6. ¿Qué velocidad requiere el enlace?
7. ¿Qué porcentaje adicional de cable se utiliza como reserva?
8. ¿Qué tipo de fibra se selecciona finalmente?
9. ¿Cuál es la atenuación de fibra utilizada en el cálculo?
10. ¿Cuál es la sensibilidad del receptor utilizada en la reconstrucción del ejercicio?

---

## Nivel 2 — Comprensión

11. ¿Por qué decir “la red es Ethernet” no determina por sí solo qué conector utilizar?
12. ¿Por qué el ambiente con variadores, motores y celdas de media tensión favorece la evaluación de fibra?
13. ¿Por qué el profesor intenta evitar empalmes?
14. ¿Por qué el alcance nominal de 10 km de un SFP no basta para aprobar el enlace?
15. Explica con tus palabras qué representa el margen óptico.

---

## Nivel 3 — Comparación

16. Compara RJ45 y M12 según el enfoque de la clase.
17. Compara la solución de cobre y la de fibra para el enlace de 1200 m.
18. Compara la opción multimodo de 550 m y la monomodo de 10 km.
19. Diferencia `dB` y `dBm` dentro del ejercicio.
20. Diferencia “OS2” de “cable apto para exterior”.

---

## Nivel 4 — Aplicación

21. Un enlace Ethernet de cobre debe recorrer 350 m y se permite instalar equipos intermedios. Si cada enlace puede tener 100 m, ¿cuántos tramos mínimos se necesitan y cuántos equipos intermedios serían necesarios?

22. Un recorrido nominal es de 800 m y se pide 5 % de reserva. ¿Cuántos metros de cable se deben considerar?

23. Una fibra tiene una atenuación de `0.4 dB/km` y mide `2.1 km`. ¿Cuál es su pérdida por fibra?

24. Un enlace tiene `0.8 dB` de pérdida en fibra, cuatro conexiones de `0.5 dB` y un empalme de `0.1 dB`. ¿Cuál es la pérdida total?

25. Un transceptor tiene `P_Tx,min = -8 dBm`, sensibilidad `-19 dBm` y el enlace pierde `4 dB`. Calcula:
   - presupuesto óptico;
   - potencia recibida;
   - margen.

---

## Nivel 5 — Análisis

26. Se dispone de un transceptor multimodo de 550 m y uno monomodo de 10 km. El enlace requiere 450 m, 1 Gbit/s y se encuentra dentro de una misma nave. ¿Se puede concluir automáticamente que debe seleccionarse el monomodo? Justifica.

27. Un SFP se anuncia para 10 km y el enlace mide solo 2 km, pero contiene numerosos paneles y empalmes. Explica qué información adicional necesitas antes de aprobar el diseño.

28. Una empresa propone comprar exactamente 1200 m de cable porque la distancia en plano es 1200 m. Explica por qué la clase no recomienda esta decisión y qué otros aspectos revisarías antes de emitir la orden de compra.

---

# Respuestas

## Nivel 1

1. RJ45, M12 y M8.
2. Su fijación mecánica/roscada, que ayuda a mantener el conector asegurado.
3. LC.
4. Adaptar el puerto SFP del switch al medio físico/transmisión correspondiente; en el caso, a fibra óptica.
5. 1200 m.
6. 1 Gbit/s o 1000 Mbit/s.
7. 5 %.
8. Fibra monomodo OS2.
9. `0.4 dB/km`.
10. Aproximadamente `-20 dBm`.

## Nivel 2

11. Porque Ethernet define una familia de tecnologías de red y puede utilizar distintos medios y conectores. La interfaz real depende del equipo y de la aplicación.
12. Porque la fibra transmite la información ópticamente y es una alternativa muy favorable frente a interferencia electromagnética.
13. Porque cada empalme introduce una pérdida adicional que reduce el margen del enlace.
14. Porque el enlace real incluye pérdidas de fibra, conectores, paneles y empalmes. Debe comprobarse que la potencia recibida permanezca por encima de la sensibilidad.
15. Es la holgura de pérdida que queda después de restar las pérdidas reales al presupuesto óptico disponible.

## Nivel 3

16. RJ45 se asocia en la explicación con patching y facilidad de conexión/desconexión; M12 con una conexión industrial mecánicamente más asegurada.
17. El cobre considerado queda limitado a 100 m por enlace y exigiría equipos activos intermedios; la fibra con el transceptor apropiado puede realizar el enlace directamente entre los switches.
18. La opción multimodo concreta no alcanza 1200 m; la monomodo de 10 km sí supera el requisito. Esto no significa que toda MMF esté limitada universalmente a 550 m.
19. dB expresa una relación de ganancia/pérdida; dBm expresa un nivel absoluto de potencia referido a 1 mW.
20. OS2 describe una categoría óptica de fibra monomodo. Outdoor describe propiedades constructivas/ambientales del cable completo.

## Nivel 4

21. 
   $$
   \lceil350/100\rceil=4
   $$
   tramos. Se necesitan 3 equipos intermedios entre cuatro enlaces consecutivos.

22.
   $$
   800(1.05)=840\text{ m}
   $$

23.
   $$
   A=0.4(2.1)=0.84\text{ dB}
   $$

24.
   $$
   A_T=0.8+4(0.5)+0.1
   $$
   $$
   A_T=2.9\text{ dB}
   $$

25.
   Presupuesto:
   $$
   B=-8-(-19)=11\text{ dB}
   $$

   Potencia recibida:
   $$
   P_{Rx}=-8-4=-12\text{ dBm}
   $$

   Margen:
   $$
   M=11-4=7\text{ dB}
   $$

## Nivel 5

26. No. Ambos pueden superar la distancia si sus especificaciones lo permiten. Deben compararse compatibilidad, costo, fibra disponible, conectores, margen, crecimiento y demás restricciones. La clase enseña a seleccionar por requisitos, no por “mayor alcance = mejor”.

27. Se necesitan al menos:
   - potencia mínima de transmisión;
   - sensibilidad del receptor;
   - atenuación de la fibra;
   - número y pérdida de conexiones;
   - número y pérdida de empalmes;
   - otras pérdidas relevantes.

   Con eso se calcula el presupuesto y la potencia recibida.

28. Porque la ruta real puede contener curvas, desvíos, subidas/bajadas y reserva de mantenimiento. La clase usa 5 %, por lo que:
   $$
   1200(1.05)=1260\text{ m}
   $$
   Además debe verificarse que el cable sea constructivamente adecuado para el recorrido, especialmente si es exterior.
