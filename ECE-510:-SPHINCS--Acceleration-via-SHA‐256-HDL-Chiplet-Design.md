# Overall Goals of the Project
The goal of this project is to design and test a chiplet design for SHA-256 hashing function to accelerate SPHINCS+. Throughout the term of this project, I attempted various challenges related to this project, where each challenge progressed the project further. My goals for this project are defined based on the course's requirements:

- Benchmark a software implementation of SPHINCS+ and identify the bottleneck
- Design, build, and test a custom HW accelerator chip using SystemVerilog
- Synthesize the design to an ASIC/transistor level and obtain performance metrics, e.g. max frequency, number of transistors, power consumption, etc.
- Apply co-design and an iterative approach to improve the design throughout the term
- Evaluate the performance of the final system (SW + HW + communication) and provide evidence that the HW implementation is faster than the SW implementation.

This page will address the requirements listed above. For additional documentation, I also made a page for my condensed documentation from the challenges, which I may reference in this page.

### [To Additional Project Documentation](https://github.com/tnl3pdx/ece510-HwAIML/wiki/Project-Documentation-Overview)
### [Back to Navigation Menu](https://github.com/tnl3pdx/ece510-HwAIML/wiki/Navigation-Menu)

# What is SPHINCS+?

SPHINCS+ is an encrypted signature scheme designed as a post-quantum signature method. The algorithm utilizes tree structures and uses hashing as its main function. Since I was intrigued by this method being proposed as a post-quantum solution, I wanted to find ways to accelerate this algorithm. 

## What have others done?

In 2021, a SPHINCS+ co-processor was developed through an HDL implementation on an FPGA. 

> Q. Berthet, A. Upegui, L. Gantel, A. Duc and G. Traverso, "An Area-Efficient SPHINCS+ Post-Quantum Signature Coprocessor," 2021 IEEE International Parallel and Distributed Processing Symposium Workshops (IPDPSW), Portland, OR, USA, 2021, pp. 180-187, doi: 10.1109/IPDPSW52791.2021.00034. keywords: {Distributed processing;Quantum computing;Embedded systems;Small satellites;Standardization;Hardware;Nanoscale devices;FPGA;SPHINCS+;post-quantum cryptography;hash-based signature schemes},

# Software Implementation of SPHINCS+

For my initial approach, I wanted to generate a SPHINCS+ class using an LLM for my software implementation. I spent some time trying to get the algorithm to work and I was able to get my WOTS+ function to work. However, my FORS function implementation had trouble with producing the correct hash. (ADD REFERENCE). 

Since I did not have much time after 2 failed attempts with other project ideas, I looked for an open-source SPHINCS+ repository. I found a Python version of SPHINCS+ from [tottifi](https://github.com/tottifi) which can be found here: https://github.com/tottifi/sphincs-python. I used this code as my basis, so that I could get an understanding of what the main bottleneck of the algorithm is in software. 

## Profiling the Bottleneck

Using my knowledge from prior challenges and past iterations, I found the best way to profile was to create a profile class that uses decorators to profile certain functions in a codebase. I attached decorators to the sign and verify functions from the SPHINCS+ class. When running these functions, I was able to generate a call graph and profiling data to see which functions were called the most and what took the most execution time.

(ADD PROFILING RESULTS)

These results show that the hash function consumed the most time and was also called the most out of all the functions in the SPHINCS+ class. The SPHINCS+ class utilizes a SHA-256 hashing function to hash messages, and I decided that this was the component that I wanted to accelerate using an HDL implementation.

# HDL Design

My choice of HDL is SystemVerilog (SV) since I am accustomed to SV through prior classes. To begin development, I needed to understand fully how this algorithm works. From searching online, I found a very useful website that helps visualize the SHA-256 algorithm created by [dmarman](https://github.com/dmarman). 

Website Link: https://sha256algorithm.com/

## General Algorithm

The basis of SHA-256 is that you take an input message and load it into a message block. The message block maintains a length that is a multiple of 512. At the end of this message block, the algorithm puts a 32-bit integer of the total length of the original message. After this, the message block is broken up into chunks of 512 characters (or 16 lines). At the end of each chunk, there is a 64-bit integer that gets appended. Each chunk is loaded into a schedule that holds 64 lines, and an extension algorithm uses the message to produce the remaining 48 lines. Once the extension is done, the algorithm goes line-by-line through the message schedule and uses a variety of functions to update a set of working variables initialized with certain values. Once all lines have been scanned, the working variables are added to the current hash variables. If there are any other chunks in the queue, then those chunks are processed in the same way as the first, where at the end of each block, the working variables are added to the same current hash variables. After all blocks have been computed, 



# Block Diagram

![image](https://github.com/user-attachments/assets/ac81ad3d-e899-4c82-9f8e-c290010f427b)

