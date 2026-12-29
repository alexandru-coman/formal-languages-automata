# Formal Languages and Automata

![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Automata Theory](https://img.shields.io/badge/Automata_Theory-FF6F00?style=for-the-badge&logo=bookstack&logoColor=white)

## Overview

This repository contains academic implementations of core algorithms from **Formal Languages and Automata Theory**. The implementations explore foundational concepts in theoretical computer science, focusing on finite state machines and their operations.

## Implemented Algorithms

- **Lambda-NFA Evaluation (`lambda_nfa.cpp`)**: An implementation in C++ for evaluating Non-deterministic Finite Automata with lambda (ε) transitions. It processes strings to determine their acceptance based on state transitions and lambda closures.
- **DFA Intersection (`dfa_intersection.py`)**: A Python script demonstrating the construction of a deterministic finite automaton (DFA) that represents the intersection of two given DFAs, accepting the language $L(A) \cap L(B)$.
- **CYK Parser (`dfa_operations.py`)**: A Python implementation of the Cocke-Younger-Kasami algorithm. It reads a context-free grammar in Chomsky normal form and checks whether the grammar generates a given word.

## Academic Context

These implementations serve as educational tools and reference materials for studying automata theory, finite state machines, and regular and context-free languages. They are designed with a focus on correctness and algorithmic clarity rather than production-level performance.

## License

[MIT](./LICENSE)
