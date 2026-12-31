# Rosnnel Moncada

Diseño procesadores RISC-V y sistemas digitales en Verilog para su implementación en FPGA. Me interesa estudiar cómo influyen el conjunto de instrucciones, la organización del procesador y la interconexión de los periféricos en la ejecución de un programa.

## [RoSCore V7.03](https://github.com/Rosnnel/RoSCore)

RoSCore es un procesador RISC-V parametrizable y configurable que permite explorar la arquitectura de computadores. Sobre el conjunto base RV32I se pueden habilitar de manera independiente las extensiones **M** para multiplicación y división, **Zba** para el cálculo de direcciones y **Zbb** para la manipulación de bits.

El núcleo de 32 bits cuenta con cuatro etapas y una o dos vías de ejecución. Sus [dieciséis configuraciones](https://github.com/Rosnnel/RoSCore/tree/main/configs) permiten estudiar tanto el efecto de habilitar una extensión como el de ejecutar dos instrucciones en un mismo ciclo de reloj.

## [RoSoC V7.03](https://github.com/Rosnnel/RoSoC)

RoSoC es un sistema de interconexión de unidades funcionales que integra RoSCore con las memorias y los periféricos en una misma FPGA. Dispone de un puerto GPIO de 16 bits, dos temporizadores, seis salidas PWM, dos interfaces UART, una SPI y una I²C.

Para la adquisición y el procesamiento de señales se incluyen una interfaz para un conversor analógico a digital externo de 12 bits, un filtro CIC y una unidad de multiplicación y acumulación. En el [mapa de memoria](https://github.com/Rosnnel/RoSoC/blob/main/rtl/Bus/RoSoC_V7_MemoryMap.vh) se pueden consultar los registros mediante los cuales el programa accede a cada unidad.

## [ANN Modular](https://github.com/Rosnnel/ANN-Modular-Verilog)

ANN Modular es una arquitectura de red neuronal artificial descrita en Verilog que permite estudiar la implementación de una neurona en punto fijo y su interconexión con las demás neuronas de la red. En la capa oculta se realizan cincuenta multiplicaciones en paralelo. El [banco de pruebas](https://github.com/Rosnnel/ANN-Modular-Verilog/blob/f10e8b5692450dd8934fbbd323ad3e40765537e4/sim/ANNController_TB.sv#L39-L62) permite comprobar el resultado y los diez ciclos de reloj que transcurren entre la aceptación de una muestra y la actualización de la salida.

## [Portafolio de proyectos](https://github.com/Rosnnel/Portafolio)

En el portafolio reuní los desarrollos en control digital, procesamiento de señales y sistemas embebidos. En [RoSoC IDE](https://github.com/Rosnnel/rosoc-ide) se pueden observar las señales obtenidas en las simulaciones.

Inicié el desarrollo de RoSCore en agosto de 2025. Las versiones anteriores del [procesador](https://github.com/Rosnnel/RoSCore/blob/main/HISTORIA.md) y del [sistema](https://github.com/Rosnnel/RoSoC/blob/main/HISTORIA.md) se pueden consultar en sus respectivas cronologías.

---

[Licencia de esta presentación](https://github.com/Rosnnel/Rosnnel/blob/main/LICENSE). Cada proyecto incluye sus propias condiciones de uso.
