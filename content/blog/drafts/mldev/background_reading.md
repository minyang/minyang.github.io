---
title: "Background Reading"
categories:
  - "mldev"
draft: true
---

# Background Reading Materials for ML

Motivation: I vaguely understand what ML/AI is, how technologies have been
evolving, and where the industry is going.
+ Need to make decisions that would require deeper understanding and insights on
  both HW/SW for ML/AI, CPU and GPU, how GPU works, etc.

This post summarizes a list of topics/areas that I read up on

## BIG Thinking

- [Scaling Laws - O1 Pro Architecture, Reasoning Training Infrastructure, Orion and Claude 3.5 Opus “Failures”](https://newsletter.semianalysis.com/p/scaling-laws-o1-pro-architecture-reasoning-training-infrastructure-orion-and-claude-3-5-opus-failures)


## ML/AI Primer

- Transformer
    - [How Transformers Work: A Detailed Exploration of Transformer Architecture](https://www.datacamp.com/tutorial/how-transformers-work)
    - https://www.ibm.com/think/topics/transformer-model
- Tensor Memory Accelerator (TMA)

## Hardware

- Which GPU to Choose?
    - [Which GPU(s) to Get for Deep Learning: My Experience and Advice for Using GPUs in Deep Learning](https://timdettmers.com/2023/01/30/which-gpu-for-deep-learning) by Tim Dettmers
- [A Full Hardware Guide to Deep Learning](https://timdettmers.com/2018/12/16/deep-learning-hardware-guide/)

 In general, the requirements for memory are roughly the following:

Research that is hunting state-of-the-art scores: >=11 GB
Research that is hunting for interesting architectures: >=8 GB
Any other research: 8 GB
Kaggle: 4 – 8 GB
Startups: 8 GB (but check the specific application area for model sizes)
Companies: 8 GB for prototyping, >=11 GB for training

## NVidia GPU

- [A history of NVidia stream multiprocessor (GPU architectures)](https://fabiensanglard.net/cuda)

## AGI

- https://timdettmers.com/2025/12/10/why-agi-will-not-happen/#:~:text=China’s%20philosophy%20is,highest%20productivity%20gain.

## Tensor Core

### NVidia

- Tensor Cores - [Blog articles](https://developer.nvidia.com/blog/tag/tensor-cores)
- The [article](https://developer.nvidia.com/blog/programming-tensor-cores-cuda-9) that originally introduced Tensor Core

Support for GPU architectures:

- [Tesla V100 GPU](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)
- [A100 Tensor Core GPU Architecture](https://images.nvidia.com/aem-dam/en-zz/Solutions/data-center/nvidia-ampere-architecture-whitepaper.pdf)
- Ada
- Blackwell

Other sites:
- https://modal.com/gpu-glossary/device-hardware/tensor-core
- [NVIDIA Tensor Core Evolution: From Volta To Blackwell](https://newsletter.semianalysis.com/p/nvidia-tensor-core-evolution-from-volta-to-blackwell) (6/22/2025)

### Google TPU

Tensor Processing Units (TPUs)

- https://docs.cloud.google.com/tpu/docs/system-architecture-tpu-vm
- https://thechipletter.substack.com/p/googles-first-tpu-architecture
- https://thechipletter.substack.com/p/googles-first-tensor-processing-unit
- [An in-depth look at Google’s first Tensor Processing Unit (TPU)](https://cloud.google.com/blog/products/ai-machine-learning/an-in-depth-look-at-googles-first-tensor-processing-unit-tpu) (5/12/2017)

From [Google Cloud - TPU](https://cloud.google.com/tpu):

A GPU is a specialized processor originally designed for manipulating computer graphics. Their parallel structure makes them ideal for algorithms that process large blocks of data commonly found in AI workloads. Learn more.

A TPU is an application-specific integrated circuit (ASIC) designed by Google for neural networks. TPUs possess specialized features, such as the matrix multiply unit (MXU) and proprietary interconnect topology that make them ideal for accelerating AI training and inference.

## Memory Cache


### CPU Cache

- [CPU Caches and Why You Care](https://www.aristeia.com/TalkNotes/codedive-CPUCachesHandouts.pdf) (by Scott Meyers)


### GPU Cache


### Cache overhead

CPU

GPU

Ballpark ratio of overhead

### Cache-aware Programming



## Data Types

*As such, these data types do not provide speedups but rather improve ease of use of low precision for training.*

FP4/8/16/32/64, pros/cons, how much accuracy degradation would occur when
downgrading models to use lower precision as representation unit, eventually to
boost up inference performance at run-timme

- IEEE floating point paper (classic)
- https://arxiv.org/abs/1511.04561

### FP16

Currently, if you want to have stable backpropagation with 16-bit floating-point numbers (FP16), the big problem is that ordinary FP16 data types only support numbers in the range [-65,504, 65,504].

### BrainFloat 16 (BF16)

??


### TF32 (32-bit TensorFloat)

*you get near FP32 stability while giving the speedups close to FP16. The good thing is, to use these data types, you can just replace FP32 with TF32 and FP16 with BF16 — no code changes required!*


## Resource Management and Job Scheduling

- [Google Dynamic Workload Scheduler](https://cloud.google.com/blog/products/compute/introducing-dynamic-workload-scheduler) (12/6/2023)

## Performance Benchmark

- [Performance and Scalability](https://acenet-arc.github.io/ACENET_Summer_School_General/05-performance/index.html)
    - Strong scaling vs. weak scaling
    - [Memory Wall](https://en.wikipedia.org/wiki/Random-access_memory#Memory_wall)

## Business Decisions

## Websites / Blogs

- [Andrej Karpathy](https://karpathy.ai)
- [Tim Dettmers](https://timdettmers.com)

- [GPU Glossary](https://modal.com/gpu-glossary)
