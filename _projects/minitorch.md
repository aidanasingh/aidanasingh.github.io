---
layout: page
title: "MiniTorch: Efficient Deep Learning Library"
description: Made with Python, Numba, CUDA
year: 2024
img: assets/img/minitorch_cover.png
importance: 0.5
category: software
github: https://github.com/aidanasingh/MiniTorch
---

[MiniTorch](https://minitorch.github.io/) ([original repo](https://github.com/minitorch/minitorch)) is a teaching library that re-implements PyTorch's core abstractions from scratch. The template was created by [Sasha Rush](https://rush-nlp.com/) for his course at Cornell Tech; [my implementation](https://github.com/aidanasingh/MiniTorch) fills in the library and its hardware optimizations.

- Implemented all PyTorch functional abstractions in pure Python: tensors, autodiff, backpropagation, broadcasting.
- Optimized GPU code with just-in-time compilation, CUDA kernels and custom matrix algorithms.
