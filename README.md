# qSim
Simple quantum circuit simulator project for my university course on OS and system programming

## Description
This program simulates a quantum circuit: inputs are a file with the initial state of the circuit defined by the init directive and the number of qubits defined by the qubits directive, and a file with the with the circuit gates defined by the define directive and the order of the circuit defined by the circ directive.
The program prints the final state of the circuit on stdout.
Matrix multiplication is done with multithreading, and the number of active threads active in a given moment is specified by the user at command line.

## User manual
Compile by running make command, run ./qsim specifying the input files and the number of threads.
Run make clean to delete object files and the executable

