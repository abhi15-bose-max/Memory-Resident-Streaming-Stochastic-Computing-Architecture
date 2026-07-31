# Memory-Resident Streaming Stochastic Computing Architecture (MRSSC)

Memory-Resident Streaming Stochastic Computing Architecture (MRSSC) is an FPGA-oriented stochastic computing framework that replaces conventional runtime stochastic number generation with an offline-generated stochastic bitstream library.

Instead of generating stochastic bitstreams during execution using RNGs, LFSRs or comparators, MRSSC precomputes deterministic scrambled Sobol bitstreams offline, stores them in ROM, loads them once into local stream buffers, and performs computation as a fixed-latency streaming operation.

---

## Key Idea

Traditional stochastic computing:

Binary Input
→ SNG
→ Comparator
→ Bitstream
→ Stochastic Arithmetic

MRSSC:

Offline Python
→ Bitstream Library
→ ROM
→ Local Stream Buffers
→ Streaming MAC Array

No runtime stochastic number generation is required.

---

## Repository Structure
