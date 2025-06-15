[Back to Main Project Page](https://github.com/tnl3pdx/ece510-HwAIML/wiki/Project:-SPHINCS-Acceleration-via-SHA%E2%80%90256-HDL-Chiplet-Design)


# OpenLane 2 Experience

## Congestion Issues with Iteration #1/#2

During my initial iterations of the HDL implementation, I was able to get it to a point where my simulation worked, so that I could start synthesizing. However, it would always stop at the routing stage of the OpenLane process. I took a look back at my code, and I found that I had a major oversight, being that I initiated the large memory arrays such as my k-value ROM, message schedule, and message buffer as simply large registers that do not have a clock. I had a suspicion that these were the cause of my OpenLane difficulties. As described in this [section](https://github.com/tnl3pdx/ece510-HwAIML/wiki/Project:-HDL-Design#iteration-2-fixing-array-length), I was able to fix many of my routing problems after implementing the clocked RAM modules. 

With these problems resolved, I was able to produce a design with a 15 ns clock. I tried to get down to 10 ns, but the OpenLane synthesis failed due to some timing violations when using the faster clock.

## Circular Errors for Iteration #4

Currently, the address from the compression loop and message controller is not registered. This kept throwing this warning in the Verilator linting log during synthesis.

![image](https://github.com/user-attachments/assets/cd51ebfc-f744-45c7-b9ae-6d2af6ee58b1)

After I fixed those issues as described in this section, I was able to maintain the 15 ns clock in my next synthesis via OpenLane. 

# Trying Out OpenRAM
