# A guide to concepts in stac circuits.

Stac circuits are unlike circuits in any other quantum circuit library. This guide will introduce you to the many new features of stac circuits. These features, which sometimes might feel like limitations, are designed to give structure to quantum error-correction circuits, which allows us to understand them better.

## An error-correction circuit example
Let us take the repetition code as a simple example. In this code, one qubit is encoded into three qubits. Therefore, we need three 'data' qubits. Additionally, we need two 'syndrome' qubits that will be used to check if an error has occured or not. We now create a circuit that first encoded a logical qubit into the repetition code and then does syndrome measurements on it.

Assuming, you have installed stac, lets import it.

```python
import stac
```

### Create the circuit and add qubits to it
We can create a stac circuit as follows.

```python
circ = stac.Circuit()
```
This circuit is currently empty. We first have to add some qubits into it. Lets add two registers of qubits to store the data (d) and syndrome (s) qubits.

```python
circ.append_register(stac.QubitRegister('d', 0, 3))
circ.append_register(stac.QubitRegister('s', 0, 2))
```

Here, in `stac.QubitRegister`: the first argument labels the type of register; the second argument is the concatenation level, which we can ignore for now but it should be 0; and the third argument specifies the number of qubits in the register.

To see the structure of the registes in a stac circuit, do the following.

```python
circ.register.structure()
```
```
0 level0 × 2 
   0 d × 3 
   1 s × 2 
```

The first line tells us that at level 0, there are two registers. In the second and third line, the 0 and 1 are the indices of the registers, and 3 and 2 are the number of qubits in each of these registers.

### Address of the qubits
To address the qubits in our operations, we need to know their address. The structure above allows us to infer the structure of each qubit. The addresses of each of the five qubits are

* (0, 0, 0)
* (0, 0, 1)
* (0, 0, 2)
* (0, 1, 0)
* (0, 1, 1)

Here, these numbers are in the form (level, register index, qubit index). From the structure, we know that all qubits were at level 0. But the 'd' register has index 0 and 's' register has index 1. Finally the qubits are indexed linearly inside each register.

### The circuit operations
The encoding circuit can be created in the following way.

```python
circ.append('CX', (0,0,0), (0,0,1))
circ.append('CX', (0,0,0), (0,0,2))
```

Here, the first qubit is the control qubit and the second the target qubit. 

### Virtual vs physical qubits
In stac, there is a distinction between virtual and physical qubits. What we have seen so far are virtual qubits. Before we can draw or simulate our circuit, we need to specify how each of these virtual qubits are mapped the physical qubits. This is important because there might be constraints on the operations between distant physical qubits.

To start off with, lets just choose a simple linear mapping between the virtual and physical qubits. So we map

* (0, 0, 0) -> 0
* (0, 0, 1) -> 1
* (0, 0, 2) -> 2
* (0, 1, 0) -> 3
* (0, 1, 1) -> 4

This is accomplished by

```python
circ.map_to_physical_layout('linear')
```
```
bidict({(0, 0, 0): 0, (0, 0, 1): 1, (0, 0, 2): 2, (0, 1, 0): 3, (0, 1, 1): 4})
```

Lets draw the circuit now.

```python
circ.draw()
```
![circuit diagram](img/img_2023_05_24_15_40_21.png)





