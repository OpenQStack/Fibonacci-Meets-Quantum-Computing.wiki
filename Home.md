Welcome to the Fibonacci-Meets-Quantum-Computing wiki!

**Fibonacci Quantum Error Correction Scheme**

This repository contains the full implementation and benchmarking tools for Knill’s Fibonacci quantum error correction (QEC) scheme, developed for use on near-term quantum computing platforms. The project is implemented using Qiskit and is designed to evaluate fault-tolerant behavior in a resource-constrained environment.

The Fibonacci scheme employs a recursive, modular architecture composed entirely of Clifford-group operations and ancillary qubits. This design is intended to be compatible with the operational constraints of current quantum hardware while still demonstrating fault-tolerant behavior.

**Overview**

The physical error rates of existing quantum hardware continue to exceed the threshold values required by most conventional QEC codes. This project explores the potential of the Fibonacci code, which is structured to minimize circuit depth and resource overhead. The code demonstrates an inherent suppression of logical error rates that is approximately invariant with respect to the underlying physical noise level, suggesting a form of noise-agnostic performance.

Logical performance is tested under several noise models, including depolarizing, bit-flip, and coherent errors. To analyze results with statistical rigor, the simulation incorporates advanced techniques including rare-event sampling, large-deviation theory, and Bayesian inference.

**Key Features**

Implementation of the Fibonacci quantum error correction scheme using Qiskit
Simulation under depolarizing, coherent, and bit-flip noise models
Logical error tracking through multi-level sampling, clustering, and Bayesian estimation
Fault-tolerance benchmarking with low-resolution error rates enhanced by rare-event techniques
Fully reproducible analysis pipeline with code and data included
Repository Contents

The repository is organized to facilitate both understanding and extension. Source code for encoding, decoding, and error injection is accompanied by configuration scripts for running simulations. Output data and statistical analysis tools are also included.

**Documentation**

The following pages provide further details on specific aspects of the project:

Theory Overview
Implementation Details
Simulation Framework
Noise Models
Benchmarking Results
Statistical Methodology
Reproducibility and Extensions

**Contribution**

This repository is intended as a resource for researchers exploring low-overhead quantum error correction. Contributions that extend the implementation to new noise models, optimize performance, or integrate with experimental platforms are welcome. Please see the contributing guidelines for more details.
