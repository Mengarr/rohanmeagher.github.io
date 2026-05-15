---
title: "Evaluating Sim-to-Real Performance"
summary: "Exploring Sim-to-Real transfer with the SO-101 arm and various VLA models"
showTableOfContents: true 
date: 2026-05-14
draft: true
---
Now with all my saved money from my [previous project](/projects/zero-cost-vla-experimentation) i can afford to by a SO-101 arm! With this arm, the first thing I want to do is evaluate where and how large the gaps are in the Sim-to-Real transfer. 

## Goals
- Create (as identical as possible) fine tuning datasets in isaac sim and IRL
    - Fine tune the model on sim data
    - Fine tune the model on IRL data
    - Evaluate both fine tuned models on same IRL test set   
- Use SAGE to lower sim-to-real gap: https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/15-strategy4-sage.html

## Convert custom URDF to USD
- Will need to model UGREEN camera mounts

## Camera Calibration and Characterisation
- Calibrate extrinsic parameters (lens distortion etc) and obtain intrinsic parameters (focal length etc)

