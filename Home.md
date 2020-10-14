<img src="https://cloud.githubusercontent.com/assets/1355460/15376410/b6224b0a-1d09-11e6-9b18-77a8d03eb03d.png" width="300">

## Blinky: Java Code Instrumenter and Execution Tracer

Welcome to the Blinky wiki!

Blinky is an instrumenter and execution tracer for software systems that compile to Java Bytecode and target the Java Virtual Machine for execution.

Blinky has the capability to log the execution of any source- or byte-code instruction being executed during a software run. In addition, it also logs auxiliary execution events for the entry, exit, and competition of method invocations, method declarations, and compile-time source- and byte-code instructions. Execution event logs that indicate method exits may take the form of return or throw instructions.

## INSTALLATION & USAGE INSTRUCTIONS

### Installation
The installation of Blinky is currently based on Maven.
To install, 

1. Make sure that you have installed Maven (3.3.3) in your device.  
2. Clone [blinky-core](https://github.com/spideruci/blinky-core) and [blinky-config](https://github.com/spideruci/blinky-config).
3. Change into the blinky-config folder and run `mvn package`.
4. Change into the blinky-core folder and run `mvn package -DskipTests -q`. This should create three Jar files in the target directory under the blinky-core module (check `blink/blinky-core/target`).
5. If you find blinky-core-0.0.1-SNAPSHOT-jar-with-dependencies.jar in your ./target folder, that would mean you have successfully installed and compiled the blink-core and could start to write your own profiler.