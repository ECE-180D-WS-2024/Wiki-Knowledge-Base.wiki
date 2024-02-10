# A Crash Course in Quantum Computing

## Introduction:  

The current hard limits on computational power would be shattered by the realization of a large-scale, coherent quantum computer. Quantum algorithms such as Shor’s and Grover’s are able to crack RSA encryption or search an unsorted array in O($\sqrt{N}$) time. While this field may appear difficult and unintuitive (which, at times, it most certainly is), gaining a surface level understanding of the conventions and fundamentals requires only reading this article! Similar to studying standard computing, abstractions are key. By abstracting away the mathematics, physics, and implementation of quantum circuits (analogous to the transistor level), quantum circuits become a new and accessible tool to analyze and develop quantum algorithms.

## Background - quantum mechanics:

While quantum mechanics is a major field of study in physics, only a small portion is necessary to understand quantum circuits. Quantum computing is, at its core, simply computers with qubits. A regular bit may take the values of 0 or 1 only, whereas a **qubit** may take a **superposition** of |0> and |1>. All this means is that the bit may be in both states with some probability. Qubits can be represented via numerous means, but the actual implementation is unimportant for the layer of abstraction we are concerned with.

A brief aside on notation: |0> and |1> are called **“kets”**. There are also **“bras”**, denoted <0| and <1|. Together this comprises **“bra-ket notation”** (also called **Dirac notation**). In quantum mechanics, kets denote wavefunctions in a general Hilbert space. For quantum computing, they may be considered as two dimensional vectors.

|0> = $\begin{pmatrix} 1 \\ 0 \end{pmatrix}$`, and |1> = $\begin{pmatrix} 0 \\ 1 \end{pmatrix}$.

 These are the two **basis states** that comprise a qubit. A general qubit may be in a superposition of these two basis states, so it may be denoted as |$\psi$> = $\alpha$|0> + $\beta$|1>, or |$\psi$> = $\begin{pmatrix} \alpha \\ \beta \end{pmatrix}$.

Recall that a ket (wavefunction) is related to the probability of a qubit being in a state. In general, $\alpha$ and $\beta$ are complex numbers. The probability is given by the magnitude squared of the coefficients of each basis state. Since probabilities must sum to 1, then $|\alpha|^2 + |\beta|^2 = 1$. This is called **normalizing** the wavefunction. After all, if there is a 50% chance to find the qubit in state |0>, then there must be a 50% chance to find the state in |1>.

A great visualization tool for qubits is the **Bloch sphere**. You can think of a qubit as a vector on a sphere, of constant radius 1 (this comes from the normalization requirement). The |1> state points in the +z direction (straight up), and the |0> state points in the -z direction (straight down). Another important region is the equator, which is an equal superposition of |0> and |1>. The different directions the state may point in is simply a difference in relative phase between $\alpha$ and $\beta$. Since the probabilities are unaffected by a phase (they are related to the magnitudes of $\alpha$ and $\beta$), the entire equator is the equal superposition. In the next section, we will cover quantum gates. These are **operators**, which can be envisioned as rotations on the Bloch sphere. They simply move a qubit from one state to another.

![bloch_sphere](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/assets/108026048/b1a0159e-dc7b-4a8e-8b44-d4a99924e052)

Measurement is the final step in a quantum circuit. When measuring a qubit, there is a $|\alpha|^2$ chance that |0> will be measured, and a $|\beta|^2$ chance that |1> will be measured. While there is some debate, the majority of leading physicists believe that this measurement is <ins>truly random</ins>. Once a state is measured, it collapses into the resulting basis state. That is, if a 1 is measured, then the state must be in |1> <ins>immediately</ins> after measurement.

## Quantum circuits:

Quantum circuit diagrams may appear intimidating at first, but they are an incredibly clear and useful tool to visualize quantum circuits. Here is an example diagram (we will break down the components, so don't try to grasp it all immediately):
![simple_quantum_circuit](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/assets/108026048/dd2317e4-d91a-4a5a-a3ab-491abf9a44da)

A circuit for a full program is more complex; even just 4 bits may seem overwhelming:
![grovers_4_bit](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/assets/108026048/231adb2b-d38d-4edf-bbef-a8f0a37f4c0a)

In quantum circuit diagrams, time is the x axis, and moves from left to right. Quantum circuits have 3 components: initialization, quantum gates, and measurement. So, initialization involves the left inputs, and measurement occurs at the right outputs. Only experimentalists are concerned with the initialization, but in brief, an ensemble (i.e. MANY copies of identical initial qubits) must be prepared, and the quantum circuit run MANY times in succession to determine the statistical averages of the system. Measurement occurs as the very final step in a quantum circuit, as it destroys the qubits (destroys is not to be taken literally, it just collapses the state in 0 and 1 qubits, but the previous states are completely lost).

Quantum gates are the core building blocks of quantum circuits. They are analogous to typical logic gates, such as AND and OR.

## Grover’s algorithm:

  
  

## Shor’s algorithm:

  

## Conclusion:
While quantum computing is a complex and rich, yet nascent field of study, learning the basics is straightforward. A focus on abstraction is vital for any progress in computer science to be made, and quantum computing is certainly no exception. The field is research focused, with opportunities in industry at tech companies such as Google and IBM. However, it faces difficulties which has led to a pessimistic outlook by many. Maintaining coherent states becomes exponentially more challenging with higher qubit systems, and the technology required is only available in cutting edge research labs. However, this is akin to the beginnings of computers - massive, bulky machines which have seen unimaginable reductions in size and improvements in capabilities. Thus, quantum computing maintains a hope to crush the current restrictions on common algorithms, and may find its way as a niche substitute for specific algorithms that could be exploited to launch humanity's technological capability forwards.

### Sources:
https://quantum.country/qcvc#part-I   
https://akyrillidis.github.io/notes/quant_post_7
https://quantumcomputing.stackexchange.com/questions/1440/what-would-a-very-simple-quantum-program-look-like
