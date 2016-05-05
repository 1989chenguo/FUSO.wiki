# What is FUSO?
FUSO is a fast multi-path transport loss recovery scheme for data centers, which attempts to be both "fast" and "cautious".
Currently, FUSO is a kernel transport implementation which is built upon [MPTCP’s Linux implementation (v0.90)](git://github.com/multipath-tcp/mptcp).

For more details about FUSO, please refer to our USENIX ATC 2016 paper "Fast and Cautious: Leveraging Multi-path Diversity for Transport Loss Recovery in Data Centers"

# How to use
## Installation
To get started fetch the MPTCP Linux kernel version used as the base for the patch set (here version v0.90):  
`$ git clone git://github.com/multipath-tcp/mptcp`  
`$ cd mptcp`  
`$ git checkout tags/v0.90`

Next, check out the patch files (or download them directly). Then copy them in the mptcp kernel folder and overwrite the original files.

Then, you need to compile and install the modified kernel. 

## Enabling FUSO
