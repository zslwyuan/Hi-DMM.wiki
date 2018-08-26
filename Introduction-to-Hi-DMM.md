Welcome to the Hi-DMM wiki!

Hi-DMM is an open-source tool for high-performance dynamic memory management(DMM) in high-level synthesis(HLS) 

Hi-DMM is designed to be coupled with VivadoHLS, an HLS platform developed by Xilinx. Hi-DMM can automatically analyze the source code of HLS module and transform it, equipping the HLS-generated accelerator with high-performance DMM allocators, which are based on buddy tree allocation scheme and its proposed variants. The highlights of Hi-DMM are as follows.

1) It is a part of HLS methodology. The DMM components,including allocators and heap memories, are described in C and are synthesizable with commercial HLS tools like Vivado-HLS.

2) HLS accelerators can access Hi-DMM allocator via HLS handshake protocol. Most of the proposed DMM components are automatically configured for adaption to the characteristics of source code, e.g., memory allocation granularity and HLS directives.

3) It achieves high-performance memory allocation. The buddy-tree allocators search the allocable addresses by using bit-vector (BV) computation and maintain the information in parallel. Preallocation scheme, look-up table, and mini-heap are involved to minimize memory allocation latency.

    **If user involves Hi-DMM in their work, please cite our paper:**

    **Hi-DMM: High-Performance Dynamic Memory Management in High-Level Synthesis**

    **DOI (identifier) 10.1109/TCAD.2018.2857040**

This work was supported by the Hong Kong Research Grants Council General Research Funds under Grant 16245116. This article was presented in the International Conference on Compilers, Architecture, and Synthesis for Embedded Systems (CASES) 2018 and appears as part of the ESWEEK-TCAD special issue.