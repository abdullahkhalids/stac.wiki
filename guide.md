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
To address the qubits in our operations, we need to know their address. The structure above allows us to infer the structure of each qubit. The addresses of each of the five qubits are the following tuples:

* (0, 0, 0)
* (0, 0, 1)
* (0, 0, 2)
* (0, 1, 0)
* (0, 1, 1)

Here, these numbers are (level, register index, qubit index). From the structure, we know that all qubits were at level 0. But the 'd' register has index 0 and 's' register has index 1. Finally the qubits are indexed linearly inside each register.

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
![circuit diagram](img/repenc.svg)

You can see the mapping of virtual qubits to physical qubits and the operations in the circuit.

Note: it is not necessary to call `map_to_physical_layout` before drawing of simulating the circuit. If you don't, stac will automatically use the linear mapping.

### Adding the syndrome measurements
Just to complete our example, let us add the syndrome measurements. These are given as

```python
circ.append('TICK') # just to divide distinct parts of the circuit
for i in range(2):
	circ.append('H', (0, 1, i))
	circ.append('CZ', (0, 1, i), (0, 0, i))
	circ.append('CZ', (0, 1, i), (0, 0, i+1))
	circ.append('H', (0, 1, i))
```

For this simple example, the benefits of this tuple address notation is perhaps not apparent. Once we create circuits for larger codes, we find that we no longer have to play 'index golf' when creating these circuits. 

The encoding + syndrome circuit looks like

```python
circ.draw()
```
![repetition code](img/repencsynd.svg)


## An alternate way of laying out the circuit
Note that in the syndrome circuit, the control gates reach out across two qubits to hit the third. Suppose we are working on a hardware that only allows gates upto distance two away. In this case, we will have to remap the circuit. Lets create a new circuit for illustration purposes.

```python
syndcirc = stac.Circuit()
syndcirc.append_register(stac.QubitRegister('d', 0, 3))
syndcirc.append_register(stac.QubitRegister('s', 0, 2))

for i in range(2):
    syndcirc.append('H', (0, 1, i))
    syndcirc.append('CZ', (0, 1, i), (0, 0, i))
    syndcirc.append('CZ', (0, 1, i), (0, 0, i+1))
    syndcirc.append('H', (0, 1, i))
```

Now, let us create a map for this. We will basically reimplement the `map_to_physical_layout` method. First we need to create 5 physical qubits. For this we use

```python
syndcirc.physical_register.elements = [stac.PhysicalQubit(i, i, []) for i in range(syndcirc.num_qubits)]
```
Here the first argument of PhysicalQubit is the index of the qubit and second argument is the coordinate. Here the coordinate is just an int, but it can also be a tuple to represent hardware where the qubits are laid out in a 2D or 3D grid.

Next step is to assign each of these physical qubits to a virtual qubit. At the same time, we store the same assignment in the `layout_map`.

```python
import bidict
syndcirc.layout_map = bidict.bidict()

syndcirc.register[(0,0,0)].constituent_register = syndcirc.physical_register.elements[0]
syndcirc.layout_map[(0,0,0)] = 0

syndcirc.register[(0,1,0)].constituent_register = syndcirc.physical_register.elements[1]
syndcirc.layout_map[(0,1,0)] = 1

syndcirc.register[(0,0,1)].constituent_register = syndcirc.physical_register.elements[2]
syndcirc.layout_map[(0,0,1)] = 2

syndcirc.register[(0,1,1)].constituent_register = syndcirc.physical_register.elements[3]
syndcirc.layout_map[(0,1,1)] = 3

syndcirc.register[(0,0,2)].constituent_register = syndcirc.physical_register.elements[4]
syndcirc.layout_map[(0,0,2)] = 4
```

Now, we can draw.

```python
syndcirc.draw()
```
![Remapped](img/repsyndremap.svg)


## Geometric append
There is one more way of constructing circuits. Once, we have mapped all virtual qubits to physical qubits, we can use the `geo_append` method to address physical qubits directly.

To see this in action, lets recreate the above circuit in this way.

```python
geocirc = stac.Circuit()
geocirc.append_register(stac.QubitRegister('d', 0, 3))
geocirc.append_register(stac.QubitRegister('s', 0, 2))

geocirc.physical_register.elements = [stac.PhysicalQubit(i, i, []) for i in range(syndcirc.num_qubits)]

geocirc.layout_map = bidict.bidict()

geocirc.register[(0,0,0)].constituent_register = geocirc.physical_register.elements[0]
geocirc.layout_map[(0,0,0)] = 0

geocirc.register[(0,1,0)].constituent_register = geocirc.physical_register.elements[1]
geocirc.layout_map[(0,1,0)] = 1

geocirc.register[(0,0,1)].constituent_register = geocirc.physical_register.elements[2]
geocirc.layout_map[(0,0,1)] = 2

geocirc.register[(0,1,1)].constituent_register = geocirc.physical_register.elements[3]
geocirc.layout_map[(0,1,1)] = 3

geocirc.register[(0,0,2)].constituent_register = geocirc.physical_register.elements[4]
geocirc.layout_map[(0,0,2)] = 4
```

Now we can apply the operations.

```python
for i in [1, 3]:
    geocirc.geo_append('H', i)
    geocirc.geo_append('CZ', i, i-1)
    geocirc.geo_append('CZ', i, i+1)
    geocirc.geo_append('H', i)
	
geocirc.draw()
```
![Geometric](img/repgeo.svg)

