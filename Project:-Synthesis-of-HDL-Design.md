[Back to Main Project Page](https://github.com/tnl3pdx/ece510-HwAIML/wiki/Project:-SPHINCS-Acceleration-via-SHA%E2%80%90256-HDL-Chiplet-Design)


# OpenLane 2 Experience

## Congestion Issues with Iteration #1/#2

## Circular Errors for Iteration #4

Currently, the address from the compression loop and message controller is not registered. This kept throwing this warning in the Verilator linting log during synthesis.

![image](https://github.com/user-attachments/assets/cd51ebfc-f744-45c7-b9ae-6d2af6ee58b1)

It seemed that my current use of the read address is not ideal, as the behavior that I want my program to do is that when an address is applied, it gets the data right away. To fix this, I had to register the 

# Trying Out OpenRAM
