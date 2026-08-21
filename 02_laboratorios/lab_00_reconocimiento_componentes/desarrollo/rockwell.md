# Rockwell Automation --- Arquitectura de control industrial

## Laboratorio L1: Reconocimiento de componentes

## 1. Introducción

Este documento presenta el reconocimiento de los componentes Rockwell
Automation instalados en el tablero del laboratorio de Redes
Industriales.

La arquitectura Rockwell observada está compuesta principalmente por:

-   PLC ControlLogix.
-   PLC CompactLogix.
-   PLC Micro800.
-   Módulos de comunicación.
-   Módulos de entradas y salidas.
-   Fuentes de alimentación.
-   Redes industriales Ethernet/IP, HART y PROFIBUS.

------------------------------------------------------------------------

# 2. Arquitectura general Rockwell

La estructura de control industrial se puede representar como:

``` text
Sensores / Actuadores
          |
          |
Módulos de entrada y salida
          |
          |
PLC Rockwell
          |
          |
EtherNet/IP
          |
          |
HMI / Variadores / Sistemas superiores
```

El PLC recibe señales de sensores mediante módulos de entrada, ejecuta
el programa de control y envía órdenes mediante módulos de salida hacia
los actuadores.

------------------------------------------------------------------------

# 3. PLC Allen-Bradley ControlLogix

![ControlLogix](../evidencias/fotos/ControlLogix.jpeg)

## 3.1 Descripción

El ControlLogix pertenece a la familia de PLC de gama alta de Rockwell
Automation.

Características:

-   Alta capacidad de procesamiento.
-   Arquitectura modular.
-   Expansión mediante tarjetas.
-   Alta capacidad de comunicación.
-   Uso en procesos industriales complejos.

Es utilizado en aplicaciones como:

-   Minería.
-   Plantas industriales.
-   Procesos continuos.
-   Sistemas distribuidos de automatización.

------------------------------------------------------------------------

## 3.2 Identificación del equipo

Modelo observado:

**ControlLogix 5573**

------------------------------------------------------------------------

## 3.3 Módulos identificados

  Elemento               Identificación
  ---------------------- -------------------------------------
  Power Supply           Fuente de alimentación ControlLogix
  Processor              Logix5573
  Communication Module   EtherNet/IP
  Communication Module   PROFIBUS
  Communication Module   HART
  Input Modules          Analog Input HART
  Output Modules         Analog Output HART

------------------------------------------------------------------------

## 3.4 Clasificación

  Característica   Clasificación
  ---------------- ---------------------
  Fabricante       Rockwell Automation
  Familia          ControlLogix
  Gama             Alta
  Arquitectura     Modular

------------------------------------------------------------------------

# 4. PLC Allen-Bradley CompactLogix

![CompactLogix](../evidencias/fotos/compact_logix.jpg)

## 4.1 Descripción

CompactLogix es un controlador de gama media de Rockwell Automation.

Características:

-   Arquitectura modular compacta.
-   Menor tamaño que ControlLogix.
-   Capacidad de comunicación Ethernet/IP.
-   Aplicaciones industriales medianas.

Es una alternativa cuando no se requiere la capacidad completa de un
ControlLogix.

------------------------------------------------------------------------

## 4.2 Identificación

Modelo observado:

**CompactLogix L3ER**

------------------------------------------------------------------------

## 4.3 Módulos identificados

  Elemento        Identificación
  --------------- -----------------------
  Processor       CompactLogix L3ER
  Communication   EtherNet/IP
  Input Module    Digital Input 24 VDC
  Output Module   Digital Output 24 VDC
  Power Supply    Fuente 24 VDC

------------------------------------------------------------------------

## 4.4 Clasificación

  Característica   Clasificación
  ---------------- ---------------------
  Fabricante       Rockwell Automation
  Familia          CompactLogix
  Gama             Media
  Arquitectura     Modular compacta

------------------------------------------------------------------------

# 5. PLC Allen-Bradley Micro800

![Micro800](../evidencias/fotos/Micro800.jpeg)

## 5.1 Descripción

La familia Micro800 corresponde a PLC compactos de gama baja.

Características:

-   Bajo costo.
-   Estructura compacta.
-   Entradas y salidas integradas.
-   Aplicaciones pequeñas.

Está orientado a máquinas pequeñas y automatización básica.

------------------------------------------------------------------------

## 5.2 Identificación

Familia observada:

**Micro800**

------------------------------------------------------------------------

## 5.3 Características principales

  Elemento         Identificación
  ---------------- ---------------------
  Processor        Micro800
  Comunicación     Ethernet industrial
  Input Modules    Entradas digitales
  Output Modules   Salidas digitales
  Power Supply     24 VDC

------------------------------------------------------------------------

## 5.4 Clasificación

  Característica   Clasificación
  ---------------- ---------------------
  Fabricante       Rockwell Automation
  Familia          Micro800
  Gama             Baja
  Arquitectura     Compacta

------------------------------------------------------------------------

# 6. Comparación de PLC Rockwell

  -----------------------------------------------------------------------
  Familia           Gama              Arquitectura      Aplicación
  ----------------- ----------------- ----------------- -----------------
  ControlLogix      Alta              Modular           Procesos
                                                        industriales
                                                        complejos

  CompactLogix      Media             Modular compacta  Máquinas y
                                                        procesos medianos

  Micro800          Baja              Compacta          Aplicaciones
                                                        pequeñas
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 7. Redes industriales Rockwell

## EtherNet/IP

Es la principal red industrial utilizada por Rockwell.

Permite comunicación entre:

-   PLC.
-   HMI.
-   Variadores.
-   Módulos remotos.

------------------------------------------------------------------------

## PROFIBUS

Permite comunicación con dispositivos industriales compatibles.

En el laboratorio se observa un módulo de comunicación PROFIBUS
instalado en ControlLogix.

------------------------------------------------------------------------

## HART

Utilizado principalmente para instrumentación industrial.

Permite comunicación con dispositivos como:

-   Sensores inteligentes.
-   Transmisores industriales.

------------------------------------------------------------------------

# 8. Fuentes de alimentación

Las fuentes convierten la alimentación eléctrica de entrada a 24 VDC
utilizada por:

-   PLC.
-   Módulos.
-   Sensores.
-   Actuadores.

Ejemplos observados:

-   PSU ControlLogix.
-   Fuente Allen-Bradley 24 VDC.

------------------------------------------------------------------------

# 9. Arquitectura final Rockwell

``` text
Sensor
  |
  |
Módulo de entrada
  |
  |
ControlLogix / CompactLogix / Micro800
  |
  |
Módulo de salida
  |
  |
Actuador

Comunicación:
EtherNet/IP
HART
PROFIBUS
```

------------------------------------------------------------------------

# 10. Conclusiones

Los equipos Rockwell del laboratorio representan diferentes niveles de
automatización:

-   ControlLogix representa la solución de mayor capacidad y expansión.
-   CompactLogix representa una solución intermedia con buena capacidad
    industrial.
-   Micro800 representa una solución económica para máquinas pequeñas.

La arquitectura modular permite adaptar el controlador según los
requerimientos del proceso, agregando módulos de comunicación, entradas
y salidas según la aplicación.
