# RV-Sparse: Coding Challenge

This is an implementation of `sparse_multiply` function the RV-Spars coding 
challenge(LFX internship).

# Summary

Pretty often in matrix multiplication we come across matrices which contain a 
large number of zero-valued elements. Performing computation on these wastes 
both memory and compute time. Different storage formats have been proposed to 
address the problem like `COO, CSR, ELL, JDS`. One such format is 
`(CSR) Compressed Sparse Row`. This reduces the time complexity from 
`O(rows x cols)` to `O(number of non zero entries)`

To learn more about `CSR` I have referred to the following resources
- [Wikipedia/Sparse_matrix](https://en.wikipedia.org/wiki/Sparse_matrix)
- [https://youtu.be/H6YGKNukGMo?si=fVfRU7_0xBm6TwIv]

# Running 

To run and check the implementation use the following cmd

```bash
gcc -lm -o run challenge.c
./run
```