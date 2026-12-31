# Rosnnel Moncada

Al estudiar el funcionamiento de un sistema digital me interesa relacionar lo que se escribe en un programa con lo que ocurre en el circuito que lo ejecuta. Si se utilizan dos sumas para calcular el promedio de tres muestras, por ejemplo, el resultado de la primera es uno de los datos que se requieren para efectuar la segunda. Para establecer en qué momento se puede realizar cada operación es necesario conocer cómo está organizado el circuito.

En agosto de 2025 inicié el desarrollo de RoSCore. Para describir los circuitos utilizo Verilog, lo cual me permite observar sus señales internas en simulación y posteriormente implementarlos en dispositivos de lógica programable (FPGA).

## [RoSCore V7.03](https://github.com/Rosnnel/RoSCore) · Procesador RISC-V configurable

Un procesador es un circuito que interpreta y ejecuta las instrucciones de un programa. Al modificar el programa se pueden realizar operaciones diferentes sobre los mismos datos. En RoSCore se puede observar cuándo se ejecutan dos sumas en un mismo ciclo de reloj y qué ocurre cuando la segunda [requiere el resultado de la primera](https://github.com/Rosnnel/RoSCore/blob/v7.03/rtl/Core/ROSCoreRV32IDualIssue.v#L508-L554).

## [RoSoC V7.03](https://github.com/Rosnnel/RoSoC) · Sistema basado en RoSCore

Para adquirir una medida o encender un indicador se requiere comunicar el procesador con el exterior. En RoSoC integré el procesador, las memorias y los circuitos de entrada y salida en un mismo dispositivo, conformando un sistema en un chip (SoC). En el ejemplo del puerto digital, la [dirección de escritura](https://github.com/Rosnnel/RoSoC/blob/v7.03/rtl/Bus/RoSoC_V7_MemoryMap.vh#L29-L30) determina si se configura el puerto o se modifica el dato de salida.

## [ANN modular en Verilog](https://github.com/Rosnnel/ANN-Modular-Verilog) · Red neuronal artificial

Para determinar si una variable se aproxima a un valor de referencia interesa conocer también sus valores anteriores. En la red neuronal que describí en Verilog se conservan cinco datos que se suministran a diez neuronas. Como cada una multiplica las entradas por sus respectivos pesos, se pueden realizar cincuenta productos en paralelo. En el [banco de pruebas](https://github.com/Rosnnel/ANN-Modular-Verilog/blob/f10e8b5692450dd8934fbbd323ad3e40765537e4/sim/ANNController_TB.sv#L39-L62) se comprueba que la salida se actualiza diez ciclos de reloj después de aceptar una muestra.

## [Portafolio de proyectos](https://github.com/Rosnnel/Portafolio)

En el portafolio se pueden consultar las versiones de [RoSCore](https://github.com/Rosnnel/RoSCore/blob/main/HISTORIA.md) y [RoSoC](https://github.com/Rosnnel/RoSoC/blob/main/HISTORIA.md), así como los desarrollos en control digital, procesamiento de señales y sistemas embebidos. En [RoSoC IDE](https://github.com/Rosnnel/rosoc-ide) se pueden observar las señales obtenidas al simular la ejecución de instrucciones y el funcionamiento de los módulos SPI, PWM y UART.

---

[Licencia de esta presentación](https://github.com/Rosnnel/Rosnnel/blob/main/LICENSE). Cada proyecto incluye sus propias condiciones de uso.
