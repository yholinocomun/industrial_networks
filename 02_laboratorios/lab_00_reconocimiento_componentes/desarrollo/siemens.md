# Siemens --- Arquitectura de control industrial

## Laboratorio L1: Reconocimiento de componentes

## 1. Introducción

Este documento presenta el reconocimiento de los componentes Siemens
instalados en el tablero del laboratorio de Redes Industriales.

El objetivo es identificar la arquitectura de automatización:

-   Controladores PLC SIMATIC.
-   Unidad Terminal Remota (RTU).
-   Módulos de entradas y salidas.
-   Sistemas HMI.
-   Variadores de frecuencia.
-   Redes industriales asociadas.

La identificación se realiza siguiendo la estructura:

``` text
Power Supply
      |
Processor / CPU
      |
Communication Module
      |
Input Modules
      |
Output Modules
```

------------------------------------------------------------------------

# 2. Arquitectura general Siemens

La arquitectura industrial Siemens observada en el laboratorio sigue el
siguiente esquema:

``` text
Sensores y actuadores
          |
          |
      ET200SP
          |
       PROFINET
          |
          |
       PLC S7-1500
          |
          |
   HMI / Variador / SCADA
```

El PLC ejecuta la lógica de control, mientras que las RTU permiten
distribuir las señales de entrada y salida cerca del proceso.

------------------------------------------------------------------------

# 3. Controlador Siemens SIMATIC S7-1500

![Siemens S7-1500](../evidencias/fotos/S7-1500.jpeg)

## 3.1 Descripción

El SIMATIC S7-1500 corresponde a la gama alta de controladores Siemens.

Características:

-   Arquitectura modular.
-   Alta capacidad de procesamiento.
-   Alta capacidad de comunicación.
-   Expansión mediante módulos.
-   Aplicaciones industriales complejas.

En el laboratorio se identifica:

**CPU 1516-3 PN/DP**

------------------------------------------------------------------------

## 3.2 Identificación de módulos

  Elemento               Identificación
  ---------------------- ----------------------------------
  Power Supply           6EP1333-4BA00
  Processor              SIMATIC S7-1500 CPU 1516-3 PN/DP
  Communication Module   PROFINET + PROFIBUS DP integrado
  Input Modules          DI 32x24VDC
  Output Modules         DQ 32x24VDC/0.5A

------------------------------------------------------------------------

## 3.3 Clasificación

  Característica   Clasificación
  ---------------- -----------------
  Fabricante       Siemens
  Familia          SIMATIC S7-1500
  Gama             Alta
  Arquitectura     Modular

------------------------------------------------------------------------

# 4. Controlador Siemens SIMATIC S7-300

![Siemens S7-300](../evidencias/fotos/S7-300.jpeg)

## 4.1 Descripción

El SIMATIC S7-300 es una familia de PLC modular utilizada ampliamente en
aplicaciones industriales.

Actualmente es una familia antigua y descontinuada por Siemens.

En su época fue un controlador de gama media, pero comparado con los
equipos actuales posee menor capacidad de procesamiento.

------------------------------------------------------------------------

## 4.2 Identificación del equipo

Modelo observado:

**CPU 314C-2 PN/DP**

------------------------------------------------------------------------

## 4.3 Identificación de módulos

  Elemento               Identificación
  ---------------------- ------------------------
  Power Supply           PS307 5A DC24V
  Processor              CPU 314C-2 PN/DP
  Communication Module   PROFINET / PROFIBUS DP
  Input Modules          DI digitales
  Output Modules         DO digitales

------------------------------------------------------------------------

## 4.4 Clasificación

  Característica   Clasificación
  ---------------- --------------------------------
  Fabricante       Siemens
  Familia          SIMATIC S7-300
  Gama actual      Baja (por comparación moderna)
  Arquitectura     Modular

------------------------------------------------------------------------

# 5. Controlador Siemens SIMATIC S7-1200

![Siemens S7-1200](../evidencias/fotos/S7-1200.jpeg)

## 5.1 Descripción

El SIMATIC S7-1200 es un PLC compacto orientado a aplicaciones pequeñas
y medianas.

Características:

-   Arquitectura compacta.
-   Menor costo.
-   Entradas y salidas integradas.
-   Comunicación Ethernet/PROFINET.

Modelo observado:

**CPU 1215C DC/DC/DC**

------------------------------------------------------------------------

## 5.2 Identificación de módulos

  Elemento               Identificación
  ---------------------- -------------------------------
  Power Supply           24 VDC integrada
  Processor              CPU 1215C DC/DC/DC
  Communication Module   Ethernet / PROFINET integrado
  Input Modules          DI integradas
  Output Modules         DO integradas

------------------------------------------------------------------------

## 5.3 Módulo adicional observado

Se identifica:

**CM 1243-2 AS-i Master**

Función:

Permite comunicación con dispositivos AS-Interface.

------------------------------------------------------------------------

## 5.4 Clasificación

  Característica   Clasificación
  ---------------- -----------------
  Fabricante       Siemens
  Familia          SIMATIC S7-1200
  Gama             Baja actual
  Arquitectura     Compacta

------------------------------------------------------------------------

# 6. Unidad Terminal Remota Siemens ET200SP

![Siemens ET200SP](../evidencias/fotos/ET200.jpeg)

## 6.1 Descripción

El ET200SP es una RTU (Remote Terminal Unit).

Su función es:

-   Concentrar señales de sensores y actuadores.
-   Ampliar las entradas y salidas del PLC.
-   Comunicar información hacia el controlador principal.

El ET200SP no ejecuta la lógica principal como un PLC.

------------------------------------------------------------------------

## 6.2 Arquitectura

``` text
Sensores
    |
    |
 ET200SP
    |
 PROFINET
    |
    |
 PLC S7-1500
```

------------------------------------------------------------------------

## 6.3 Identificación de módulos

  Elemento               Identificación
  ---------------------- --------------------------------------------
  Power Supply           24 VDC
  Processor              No posee procesador principal
  Communication Module   IM155-6PN HF
  Input Modules          DI 8x24VDC/0.5A HF + AI 2xU/I 2-/4-wire HS
  Output Modules         DQ 8x24VDC/0.5A HF + AQ 2xU/I HS

------------------------------------------------------------------------

# 7. Variador de frecuencia Siemens

## SINAMICS G120

El variador de frecuencia permite controlar motores eléctricos
trifásicos.

Funciones:

-   Control de velocidad.
-   Control de arranque y parada.
-   Comunicación con PLC.

Arquitectura:

``` text
PLC Siemens
      |
      |
PROFINET / Ethernet industrial
      |
      |
SINAMICS G120
      |
      |
Motor trifásico
```

------------------------------------------------------------------------

# 8. Interfaces HMI Siemens

## TP1500

Panel HMI de mayor tamaño.

Funciones:

-   Supervisión del proceso.
-   Visualización de variables.
-   Interacción operador-máquina.

------------------------------------------------------------------------

## KTP700

Panel HMI compacto.

Funciones:

-   Operación local.
-   Visualización básica.

------------------------------------------------------------------------

# 9. Switches industriales Siemens

## SCALANCE

Familia de switches industriales Siemens.

Función:

Interconectar dispositivos Ethernet industriales.

Equipos conectados:

-   PLC.
-   HMI.
-   Variadores.

------------------------------------------------------------------------

# 10. Comparación de familias Siemens

  Función                 Modelo Siemens
  ----------------------- ----------------
  PLC gama alta           S7-1500
  PLC modular histórico   S7-300
  PLC compacto            S7-1200
  RTU                     ET200SP
  Variador                SINAMICS G120
  HMI grande              TP1500
  HMI pequeño             KTP700
  Switch industrial       SCALANCE

------------------------------------------------------------------------

# 11. Conclusiones

Los equipos Siemens del laboratorio representan una arquitectura
industrial completa.

Los principales elementos son:

-   S7-1500 como controlador principal.
-   ET200SP como sistema remoto de entradas y salidas.
-   S7-300 y S7-1200 como familias adicionales de PLC.
-   SINAMICS G120 para control de motores.
-   HMI para interacción operador-máquina.
-   SCALANCE para comunicación Ethernet industrial.

La arquitectura permite integrar sensores, actuadores, controladores y
sistemas de supervisión dentro de una red industrial.
