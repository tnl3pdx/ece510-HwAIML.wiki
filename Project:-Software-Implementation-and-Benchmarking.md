## [Back to Main Project Page](https://github.com/tnl3pdx/ece510-HwAIML/wiki/Project:-SPHINCS-Acceleration-via-SHA%E2%80%90256-HDL-Chiplet-Design)
# Software Implementation of SPHINCS+

For my initial approach, I wanted to generate a SPHINCS+ class using an LLM for my software implementation. I spent some time trying to get the algorithm to work and I was able to get my WOTS+ function to work. However, my FORS function implementation had trouble with producing the correct hash. (ADD REFERENCE). 

Since I did not have much time after 2 failed attempts with other project ideas, I looked for an open-source SPHINCS+ repository. I found a Python version of SPHINCS+ from [tottifi](https://github.com/tottifi) which can be found here: https://github.com/tottifi/sphincs-python. I used this code as my basis, so that I could get an understanding of what the main bottleneck of the algorithm is in software. 

## Profiling the Bottleneck

Using my knowledge from prior challenges and past iterations, I found the best way to profile was to create a profile class that uses decorators to profile certain functions in a codebase. I attached decorators to the sign and verify functions from the SPHINCS+ class. When running these functions, I was able to generate a call graph and profiling data to see which functions were called the most and what took the most execution time.

(ADD PROFILING RESULTS)

These results show that the hash function consumed the most time and was also called the most out of all the functions in the SPHINCS+ class. The SPHINCS+ class utilizes a SHA-256 hashing function to hash messages, and I decided that this was the component that I wanted to accelerate using an HDL implementation.