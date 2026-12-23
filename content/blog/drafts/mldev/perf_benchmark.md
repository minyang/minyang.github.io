---
title: "ML System Performance Benchmark"
tags:
  - "medical_robotics"
  - "ml"
  - "performance_benchmark"
  - "system_design"
categories:
  - "mldev"
draft: true
---

# ML System Performance Benchmark

TO REVIEW:

- https://www.nvidia.com/en-us/on-demand/session/gtcspring21-s33322/
- https://timdettmers.com/2018/12/16/deep-learning-hardware-guide/

## Why Performanc Benchmark?

- Guide business decision: Product managers need to think through compute power vs.
  features enabled (business value).  Need objective metrics and evidences to
  help build out the case and understand technologies
- Guide system design/arch choices: cost vs. benefit (which GPU to choose?)
  Problem: Application-/implementation-specific context/constraints always
  matter and blur discussions

## Goals

-  app-/implementation-/design-decision neutral/free ways to benchmark GPU
   performance


## Methods

GPU:
- A6000
- RTX 6000 ADA
- RTX 6000 Blackwell

|       | RTX A6000 | RTX 6000 ADA | RTX 6000 Blackwell |
|-------|--------|---------|-------|
| Website | [Link](https://www.nvidia.com/en-us/products/workstations/rtx-a6000) | [Link](https://www.nvidia.com/en-us/products/workstations/rtx-6000/) | [Link](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000-max-q/)
| Spec Sheet | [PDF](/assets/rtx-a6000.pdf) | [PDF](/assets/rtx-6000-ada.pdf) | [PDF](/assets/rtx-6000-blackwell.pdf)
| Architecture | Ampere | Ada Lovelace | [Blackwell](https://www.nvidia.com/content/dam/en-zz/Solutions/design-visualization/quadro-product-literature/NVIDIA-RTX-Blackwell-PRO-GPU-Architecture-v1.0.pdf) |
| GPU memory (GB) | 48 (GDDR6) | 48 (GDDR6) | 96 (GDDR7) |
| Memory Bandwidth (GB/s) | 768 | 960 | 1792 |
| CUDA Cores | 10,752 | 18,176 | 24,064 |
| Tensor Cores | 336 (3rd-gen) | 568 (4th-gen) | 752 (5th-gen) |
| Single-precision Performance (TFLOPS) | 38.7 | 91.1 | 109.7 |
| Tensor Performance (TFLOPS) | 309.7 | 1457.0 | ? |
| Multi-Instance GPU (MIG) | N/A | N/A | 4x 24GB, 2x 46GB, 1x 96GB |
| Power Consumption | 300W | 300W | 300W |
| Encode/decode | 1x NVENC, 2x NVDEC (+AV1 dec) | 3x NVENC, 3x NVDEC (+AV1 enc/dec) | 4x NVENC, 4x NVDEC |


## mixbench



## References

### Articles

- [MLPerf Inference Benchmark (2020)](https://arxiv.org/abs/1911.02549)
- [An HPC Benchmark Survey and Taxonomy for Characterization (2025)](https://arxiv.org/abs/2509.08347)
- [Which GPU(s) to Get for Deep Learning: My Experience and Advice for Using GPUs in Deep Learning](https://timdettmers.com/2023/01/30/which-gpu-for-deep-learning/#The_Most_Important_GPU_Specs_for_Deep_Learning_Processing_Speed) by Tim Dettmers
    - *Highly recommended*.  Contains comprehensive topics around GPU, ML,
      compute architecture, performance, etc.
    - Doubling the batch size increases throughput in terms of images/s (CNNs) by 13.6%.
- [Performance and Scalability](https://acenet-arc.github.io/ACENET_Summer_School_General/05-performance/index.html)

### Tools

- [mixbench](https://github.com/ekondis/mixbench): A GPU benchmark tool for evaluating GPUs and CPUs on
mixed operational intensity kernels (CUDA, OpenCL, HIP, SYCL, OpenMP))
    - [Paper](https://doi.org/10.1016/j.jpdc.2017.04.002)

### Benchmark Suite

- [Rodinia: Accelerating Compute-Intensive Applications with Accelerators](https://rodinia.cs.virginia.edu)
    - [GitHub](https://github.com/yuhc/gpu-rodinia) (archived)
    - [Paper](https://doi.org/10.1109/IISWC.2009.5306797)
    - [PDF](/assets/rodinia_iiswc09.pdf)
    - [Slides](/assets/rodinia_ASPLOS10_tutorial.pdf)
- [NeoRodinia]
    - [GitHub](https://github.com/passlab/NeoRodinia)
    - [Paper](https://sc23.supercomputing.org/proceedings/tech_poster/poster_files/rpost117s3-file3.pdf)

### Benchmark Results

- [AI Inference performance data from NVIDIA (including MLPerf results)](https://developer.nvidia.com/deep-learning-performance-training-inference/ai-inference)

### Data Sets

- ImageNet
- CoCo (?)
