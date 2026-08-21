# L1 --- Reconocimiento de componentes y arquitectura de control industrial

## 1. Introducción

La práctica L1 tiene como objetivo reconocer los componentes principales
que forman parte de un sistema de automatización industrial. El análisis
se centra principalmente en los componentes ubicados dentro del tablero
eléctrico: protecciones, dispositivos de potencia, controladores PLC,
RTU, HMI, switches industriales y módulos de comunicación.

La arquitectura general de un sistema industrial es:

``` text
Sensores / Actuadores
          |
          |
Módulos de entradas y salidas
          |
          |
PLC / RTU
          |
          |
Red industrial
          |
          |
HMI / SCADA / Sistemas superiores
```

------------------------------------------------------------------------

# 2. Redes industriales tipo hardware

Las redes industriales tipo hardware utilizan un medio físico definido
para la comunicación.

Ejemplos:

  Red                   Medio físico
  --------------------- ------------------------------------
  Ethernet industrial   Cable Ethernet industrial
  HART                  Cableado eléctrico del instrumento
  PROFIBUS              Cable dedicado de comunicación
  PROFINET              Ethernet industrial Siemens

Los dispositivos industriales pueden incorporar módulos de comunicación
según la aplicación.

------------------------------------------------------------------------

# 3. Componentes eléctricos del tablero

## 3.1 Transformador de aislamiento

Función:

-   Recibir una tensión de entrada, por ejemplo 220 VAC.
-   Transformarla a niveles adecuados para los equipos de control.
-   Proporcionar aislamiento eléctrico.

------------------------------------------------------------------------

## 3.2 Interruptor termomagnético

Función:

-   Protección contra cortocircuitos.
-   Desconexión del circuito cuando existe una corriente anormal.
-   Protección de equipos conectados aguas abajo.

------------------------------------------------------------------------

## 3.3 Guardamotor

Protege principalmente motores eléctricos.

Actúa frente a:

-   Cortocircuitos.
-   Sobrecorrientes.
-   Bloqueo mecánico del eje del motor.

Ejemplo:

Si una bomba se bloquea, el motor aumenta su consumo de corriente. El
guardamotor desconecta la alimentación para evitar daños.

------------------------------------------------------------------------

## 3.4 Contactor

Es un dispositivo electromecánico utilizado para controlar cargas de
potencia en corriente alterna.

Funcionamiento:

PLC → bobina del contactor → cierre de contactos → alimentación del
motor.

------------------------------------------------------------------------

## 3.5 Bornera

La bornera permite organizar y separar conexiones eléctricas.

Ventajas:

-   Facilita mantenimiento.
-   Permite cambiar sensores sin manipular directamente el PLC.
-   Ordena el cableado del tablero.

------------------------------------------------------------------------

## 3.6 Bornera fusible

Agrega protección mediante un fusible.

Función:

-   Proteger salidas del PLC.
-   Evitar daños cuando un actuador consume más corriente de la
    permitida.

Ejemplo:

PLC (0.5 A permitido) → falla del actuador (3 A) → fusible abierto → PLC
protegido.

------------------------------------------------------------------------

## 3.7 Controlador de potencia

Se utiliza cuando una carga necesita más corriente que la disponible en
una salida del PLC.

Ejemplo:

PLC → controlador de potencia → resistencia calefactora.

El controlador amplifica la potencia entregada a la carga.

------------------------------------------------------------------------

## 3.8 Variador de frecuencia

Permite controlar la velocidad de motores eléctricos trifásicos.

Métodos según motor:

  Motor                Control
  -------------------- ------------------------
  Corriente continua   PWM
  AC monofásico        TRIAC u otros métodos
  AC trifásico         Variador de frecuencia

Ejemplos:

-   Rockwell: PowerFlex.
-   Siemens: SINAMICS G120.

------------------------------------------------------------------------

# 4. PLC (Controlador lógico programable)

Los PLC pueden clasificarse de dos formas.

------------------------------------------------------------------------

## 4.1 Clasificación por gama

### Gama alta

Características:

-   Mayor procesamiento.
-   Mayor memoria.
-   Más comunicaciones.
-   Mayor expansión.

Ejemplo:

-   Rockwell ControlLogix.
-   Siemens S7-1500.

------------------------------------------------------------------------

### Gama media

Características:

-   Capacidad intermedia.
-   Aplicaciones industriales medianas.

Ejemplo:

-   Rockwell CompactLogix.
-   Siemens S7-300 (históricamente gama media).

------------------------------------------------------------------------

### Gama baja

Características:

-   Menor costo.
-   Menor capacidad.
-   Aplicaciones simples.

Ejemplo:

-   Rockwell Micro850.
-   Siemens S7-1200.

------------------------------------------------------------------------

## 4.2 Clasificación por arquitectura

### PLC compacto

Características:

-   CPU, fuente y entradas/salidas integradas.
-   Menor expansión.

Ejemplo:

Siemens S7-1200.

------------------------------------------------------------------------

### PLC modular

Características:

-   Módulos independientes.
-   Permite agregar tarjetas.

Ejemplo:

Siemens S7-1500.

------------------------------------------------------------------------

# 5. Controladores Siemens identificados

## S7-1500

-   Gama alta.
-   Modular.
-   CPU 1516-3 PN/DP.
-   Comunicación PROFINET/PROFIBUS.
-   Módulos DI y DQ.

------------------------------------------------------------------------

## S7-300

-   Familia antigua.
-   Actualmente descontinuada.
-   Arquitectura modular.

------------------------------------------------------------------------

## S7-1200

-   Gama baja actual.
-   Compacto.
-   CPU 1215C DC/DC/DC.
-   Entradas y salidas integradas.

------------------------------------------------------------------------

# 6. RTU (Remote Terminal Unit)

Una RTU permite llevar señales de sensores y actuadores ubicados lejos
del tablero principal.

Arquitectura:

``` text
Sensores
   |
   |
RTU
   |
Red industrial
   |
PLC
```

Características:

-   Reduce cableado.
-   Permite distribuir entradas y salidas.
-   Puede tener o no procesador.

------------------------------------------------------------------------

## FLEX I/O (Rockwell)

Funciona como RTU.

Características:

-   Modular.
-   Comunicación Ethernet/IP.
-   Expansión de entradas y salidas.

------------------------------------------------------------------------

## ET200SP (Siemens)

Es la RTU de Siemens.

Características:

-   Comunicación PROFINET.
-   Módulo IM155-6PN HF.
-   Entradas digitales DI.
-   Salidas digitales DQ.
-   Entradas/salidas analógicas.

------------------------------------------------------------------------

# 7. HMI y SCADA

## HMI

Human Machine Interface.

Función:

-   Comunicación operador-máquina.
-   Visualización de variables.
-   Control local.

Ejemplos:

Rockwell: - PanelView Plus 7. - PanelView 800.

Siemens: - TP1500. - KTP700.

------------------------------------------------------------------------

## SCADA

Sistema de supervisión a nivel planta.

Diferencia:

  HMI                   SCADA
  --------------------- ---------------------------
  Cerca de la máquina   Sala de control
  Una máquina           Varias máquinas
  Panel industrial      Computadoras industriales

------------------------------------------------------------------------

# 8. Switches industriales

Función:

Interconectar dispositivos Ethernet industriales.

Equipos conectados:

-   PLC.
-   HMI.
-   Variadores.

Tipos:

## Gestionable

Permite:

-   VLAN.
-   Segmentación.
-   Control de tráfico.

## No gestionable

-   Sin configuración.
-   Todos los equipos pertenecen a la misma red.

Ejemplos:

Rockwell: - Stratix.

Siemens: - SCALANCE.

------------------------------------------------------------------------

# 9. Arquitecturas finales

## Rockwell

``` text
ControlLogix
     |
FLEX I/O
     |
PanelView
     |
PowerFlex
     |
Switch Ethernet
```

## Siemens

``` text
S7-1500
     |
ET200SP
     |
SIMATIC HMI
     |
SINAMICS G120
     |
SCALANCE
```

------------------------------------------------------------------------

# 10. Idea principal de L1

El objetivo es reconocer:

1.  Qué componente existe.
2.  Qué función cumple.
3.  Cómo se comunica.
4.  Cómo se integra dentro de la arquitectura industrial.

El tablero eléctrico contiene la electrónica de control y protección,
mientras que la máquina contiene sensores y actuadores del proceso.
