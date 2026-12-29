# Rosnnel Moncada

En agosto de 2025 inicié el diseño de RoSCore, un microprocesador RISC-V descrito en Verilog. Una de las razones por las que me interesa implementar estos sistemas en FPGA es la posibilidad de relacionar cada instrucción de un programa con el circuito que la ejecuta.

## [RoSCore V7.03](https://github.com/Rosnnel/RoSCore) · Procesador RISC-V configurable

El procesador cuenta con cuatro etapas y se puede configurar con una o dos vías de ejecución. Al incorporar la segunda vía es posible realizar dos sumas en un mismo ciclo de reloj. Si la segunda suma requiere el resultado de la primera, el procesador [detecta esta dependencia](https://github.com/Rosnnel/RoSCore/blob/v7.03/rtl/Core/ROSCoreRV32IDualIssue.v#L508-L554) y emite inicialmente una sola instrucción.

## [RoSoC V7.03](https://github.com/Rosnnel/RoSoC) · Sistema basado en RoSCore

Al integrar el procesador con las memorias y los periféricos se puede seguir el efecto de una instrucción sobre un pin de la FPGA. Para configurar el pin como salida y posteriormente escribir un dato en él se ejecutan dos instrucciones `sw`. La [dirección de escritura](https://github.com/Rosnnel/RoSoC/blob/v7.03/rtl/Bus/RoSoC_V7_MemoryMap.vh#L29-L30) determina cuál de los dos registros del puerto se modifica.

## [ANN modular en Verilog](https://github.com/Rosnnel/ANN-Modular-Verilog) · Red neuronal artificial

Cada una de las diez neuronas de la capa oculta recibe las mismas cinco entradas. Como los productos de las entradas por sus respectivos pesos son independientes, las cincuenta multiplicaciones se realizan simultáneamente. En el [banco de pruebas](https://github.com/Rosnnel/ANN-Modular-Verilog/blob/f10e8b5692450dd8934fbbd323ad3e40765537e4/sim/ANNController_TB.sv#L39-L62) se comprueba que la salida se actualiza diez ciclos de reloj después de aceptar una muestra.

## [Portafolio de proyectos](https://github.com/Rosnnel/Portafolio)

En el portafolio se pueden consultar las versiones de [RoSCore](https://github.com/Rosnnel/RoSCore/blob/main/HISTORIA.md) y [RoSoC](https://github.com/Rosnnel/RoSoC/blob/main/HISTORIA.md), así como los desarrollos en control digital, procesamiento de señales y sistemas embebidos. En [RoSoC IDE](https://github.com/Rosnnel/rosoc-ide) se pueden observar las señales obtenidas al simular la ejecución de instrucciones y el funcionamiento de los módulos SPI, PWM y UART.

---

[Licencia de esta presentación](https://github.com/Rosnnel/Rosnnel/blob/main/LICENSE). Cada proyecto incluye sus propias condiciones de uso.
