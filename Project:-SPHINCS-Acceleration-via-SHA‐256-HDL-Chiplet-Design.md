[Back to Navigation Menu](https://github.com/tnl3pdx/ece510-HwAIML/wiki)

# Overall Goals of the Project
The goal of this project is to design and test a chiplet design for SHA-256 hashing function to accelerate SPHINCS+. Throughout the term of this project, I attempted various challenges related to this project, where each challenge progressed the project further. My goals for this project are defined based on the course's requirements:

- Benchmark a software implementation of SPHINCS+ and identify the bottleneck
- Design, build, and test a custom HW accelerator chip using SystemVerilog
- Synthesize the design to an ASIC/transistor level and obtain performance metrics, e.g. max frequency, number of transistors, power consumption, etc.
- Apply co-design and an iterative approach to improve the design throughout the term
- Evaluate the performance of the final system (SW + HW + communication) and provide evidence that the HW implementation is faster than the SW implementation.

This wiki will address the requirements listed above. For additional documentation, I also made a page for my condensed documentation from the challenges, which may be referenced in this page.

[To Additional Project Documentation](https://github.com/tnl3pdx/ece510-HwAIML/wiki/Project-Documentation-Overview)

# Project Sections

This menu provides navigation to each component of the project:

## [Software Implementation and Benchmarking](https://github.com/tnl3pdx/ece510-HwAIML/wiki/Project:-Software-Implementation-and-Benchmarking)

## [HDL Design](https://github.com/tnl3pdx/ece510-HwAIML/wiki/Project:-HDL-Design)

## [Synthesis of HDL Design](https://github.com/tnl3pdx/ece510-HwAIML/wiki/Project:-Synthesis-of-HDL-Design)

## [Final Results and Performance Metrics](https://github.com/tnl3pdx/ece510-HwAIML/wiki/Project:-Final-Results-and-Performance-Metrics)

## [Final Thoughts](https://github.com/tnl3pdx/ece510-HwAIML/wiki/Project:-Final-Thoughts)

Note: for codesign and iterative approach, this is addressed across the first 3 sections.

# What is SPHINCS+?

SPHINCS+ is an encrypted signature scheme designed as a post-quantum signature method. The algorithm utilizes tree structures and uses hashing as its main function. Since I was intrigued by this method being proposed as a post-quantum solution, I wanted to find ways to accelerate this algorithm. 

## What have others done?

In 2021, a SPHINCS+ co-processor was developed through an HDL implementation on an FPGA. 

> Q. Berthet, A. Upegui, L. Gantel, A. Duc and G. Traverso, "An Area-Efficient SPHINCS+ Post-Quantum Signature Coprocessor," 2021 IEEE International Parallel and Distributed Processing Symposium Workshops (IPDPSW), Portland, OR, USA, 2021, pp. 180-187, doi: 10.1109/IPDPSW52791.2021.00034. keywords: {Distributed processing;Quantum computing;Embedded systems;Small satellites;Standardization;Hardware;Nanoscale devices;FPGA;SPHINCS+;post-quantum cryptography;hash-based signature schemes},

## What I plan to do differently?

I want to create this chip to be optimized for SPHINCS+. Through my profiling, I found that the SPHINCS+ algorithm only uses certain-sized messages which I can design around. 

# Block Diagram for Various Iterations

## Original (Iteration #1 and #2)
![image](https://github.com/user-attachments/assets/36577b29-98ef-4044-8759-1cfd2942c1c1)

## Improved V1 (Iteration #3)

![image](https://github.com/user-attachments/assets/3af5fc34-ff4e-45b4-b9ad-041dbeefd223)

## Improved V2 (Iteration #4) (Final)

![image](https://github.com/user-attachments/assets/a1c7f7b2-386b-440d-9fd8-38b47c4004a3)

