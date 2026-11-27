# Compress to Impress: Pruning, Quantization, and Knowledge Distillation

**Group 1:** Sameer Rahil, Zain Abdullah Ahmad, Talha Asif  
Department of Computer Science, Lahore University of Management Sciences (LUMS)  
Advanced Topics in Machine Learning (Prof. Muhammad Tahir), Fall 2025, Programming Assignment 3

This was a group assignment. The code and the report are the joint work of all three members.

## Abstract

This paper studies three pillars of model compression (pruning, quantization, and knowledge distillation) under one reproducible recipe on VGG-11 for CIFAR-100. We implement magnitude-based unstructured and structured pruning with layerwise sensitivity scans and a per-layer sparsity schedule that hits about 70% overall sparsity while tracking accuracy, MACs, parameter bits, storage, and measured latency. We compare Grad-CAM maps before and after pruning to show where feature localization shifts as sparsity rises. Intuitively, pruning removes excess capacity and quantization adds controlled noise; together they let us "pay" with parameters or precision to buy speed and memory, and we map where that cost is gentlest for VGG-11. For quantization, we use PTQ and QAT across {fp16, bf16, int8, int4} and report scaling trends; for distillation, a VGG-16/19 teacher transfers to a VGG-11 student with logit/hint/contrastive variants to test whether bigger teachers actually help. We standardize seeds, data, and evaluation, and we publish scripts that reproduce every figure and table end-to-end.

## Contents

| File | What it covers |
|---|---|
| `ATML_PA3_Task_1.ipynb` | Task 1, pruning: unstructured and structured magnitude pruning, sensitivity scans, MACs and latency, Grad-CAM before and after |
| `ATML_PA3_Task2.ipynb` | Task 2, quantization: PTQ and QAT at FP16, BF16, INT8 and INT4, scaling trends, mixed precision and outliers |
| `ATML_PA3_Task3.ipynb` | Task 3, knowledge distillation: VGG-16 teacher to VGG-11 student, logit matching, other distillation methods, CRD and a larger teacher |
