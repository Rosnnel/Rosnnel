# Rosnnel Moncada

Diseño procesadores RISC-V y sistemas digitales en Verilog para su implementación en FPGA. En agosto de 2025 inicié el desarrollo de RoSCore con el propósito de estudiar la relación entre las instrucciones que conforman un programa y los circuitos que intervienen en su ejecución.

## [RoSCore V7.03](https://github.com/Rosnnel/RoSCore)

RoSCore es un procesador RISC-V parametrizable y configurable que permite explorar la arquitectura de computadores. Con una misma descripción en Verilog se puede implementar un núcleo de 32 bits con una o dos vías de ejecución y estudiar en qué condiciones dos instrucciones se pueden ejecutar simultáneamente. En la [etapa de decodificación](https://github.com/Rosnnel/RoSCore/blob/v7.03/rtl/Core/ROSCoreRV32IDualIssue.v#L508-L554) se puede observar cómo se identifica si una instrucción requiere el resultado de la anterior.

## [RoSoC V7.03](https://github.com/Rosnnel/RoSoC)

RoSoC es un sistema de interconexión de unidades funcionales que permite integrar RoSCore con memorias, periféricos y unidades de procesamiento de señales en una misma FPGA. Al ejecutar un programa se puede seguir una transferencia desde que el procesador genera la [dirección de un registro](https://github.com/Rosnnel/RoSoC/blob/v7.03/rtl/Bus/RoSoC_V7_MemoryMap.vh#L29-L30) hasta que se modifica el estado de los pines de un puerto digital.

## [ANN Modular](https://github.com/Rosnnel/ANN-Modular-Verilog)

ANN Modular es una arquitectura de red neuronal artificial descrita en Verilog que permite estudiar la implementación de una neurona en punto fijo y su interconexión con las demás neuronas de la red. En la capa oculta se realizan cincuenta multiplicaciones en paralelo. El [banco de pruebas](https://github.com/Rosnnel/ANN-Modular-Verilog/blob/f10e8b5692450dd8934fbbd323ad3e40765537e4/sim/ANNController_TB.sv#L39-L62) permite comprobar el resultado y los diez ciclos de reloj que transcurren entre la aceptación de una muestra y la actualización de la salida.

## [Portafolio de proyectos](https://github.com/Rosnnel/Portafolio)

En el portafolio reuní los desarrollos en control digital, procesamiento de señales y sistemas embebidos. También se pueden consultar las versiones de [RoSCore](https://github.com/Rosnnel/RoSCore/blob/main/HISTORIA.md) y [RoSoC](https://github.com/Rosnnel/RoSoC/blob/main/HISTORIA.md) y examinar las señales de simulación en [RoSoC IDE](https://github.com/Rosnnel/rosoc-ide).

---

[Licencia de esta presentación](https://github.com/Rosnnel/Rosnnel/blob/main/LICENSE). Cada proyecto incluye sus propias condiciones de uso.
