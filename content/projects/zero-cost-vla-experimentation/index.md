---
title: "Zero* Cost VLA Experimentation with Isaac Sim"
summary: "Exploring free* cloud based experimentation of SOTA VLA models."
showTableOfContents: true 
date: 2026-05-14
draft: true
---
*TODO Add hero image of isaac sim*
{{< badge >}}
New article!
{{< /badge >}}

<!-- Comments:
- Isacc synthetic manipulation? https://build.nvidia.com/nvidia/isaac-gr00t-synthetic-manipulation 
- Nikodem Bartnik Isacc sim goated tutorial: https://www.youtube.com/watch?v=tQziqSx-F80
- LycheeAI is goated: https://www.youtube.com/@LycheeAI, nvidia omniverse https://www.youtube.com/watch?v=huVV6BejyDs
- NVIDIA docs, 'train an SO-101 from sim-to-real with isaac sim': https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/10-groot.html
- NVIDIA guide 'policy based control with groot N1': https://docs.nvidia.com/learning/physical-ai/getting-started-with-isaac-for-healthcare/latest/training-healthcare-robots-from-scratch/04-model-flywheel/03-deploy.html
- Using Moveit (inverse K) to control robot in isaac sim: https://www.youtube.com/watch?v=gLMvNKducy8
- LycheeAI URDF to Isaac sim: https://www.youtube.com/watch?v=KCHmYvYF_6c 
- Unsloth for easy finetuning of VLM's https://unsloth.ai/
-->
Before commiting to purchasing any robotic arms or spend any money I wanted to have a go at playing around with SOTA open source VLA's. You may say "but rohan, I can run all of this on my 4090 :sunglasses:", good for you, but i dont have one :broken_heart:. Lucky for me there is a relatively easy way to do this! Obviously once you run out of AWS credits, this is no longer free experimentation, but with $200 credit you should get ~66 hr of free play [^1]. 

Note *this is not a verbose guide*, but feel free to follow along regardless :blush:

[^1]: Given [current on-demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/) of *g6e.4xlarge* instances at the time of the writing of this article. 

## Running Isacc Sim in the CLoud
There are many cloud hosting services that allow you to remote desktop into a GUI based linux instance, however in this project we will be using AWS. AWS has a few benifits, namely:
- Preconfigured AWI for isacc sim from NVIDIA
- $200 in free compute credits (if you do all their introductory tasks)


> [!NOTE]- For new AWS users:
> [Setting up an AWS account](https://signin.aws.amazon.com/signup?request_type=register)  is easy, however, in order to use the larger compute instances required for this project, you will need to apply for a [quota increase](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html), and up [upgrade your account](us-east-1.console.aws.amazon.com/billing/home?region=us-east-1#/freetier/upgrade) to a paid account.

Using the free [NVIDIA Isaac Sim AMI](https://aws.amazon.com/marketplace/pp/prodview-bl35herdyozhw) we can launch our instance using the default configuration, following the instructions from NVIDIA. Additionally, the NICE DCV client is required which can be downloaded from [here](https://aws.amazon.com/hpc/dcv/), again, follow the instructions from NVIDIA to RDP into the machine. 

*TODO Insert image of desktop with caption 'we're in!'*

## Importing S0-101 ARM into isacc sim
- Import USD

## Teleop S0-101 ARM 
- Use Zenoh DDS for ROS2 to connect our local ROS2 pub to the AWS ROS2 sub https://www.youtube.com/watch?v=fS0_rbQ6KKA
- Isaac Sim Specific Note
Isaac Sim uses ROS2 natively via its ROS2 bridge extension. Your joystick topic can feed directly into a joint controller or action graph node — no special adapter needed as long as you're publishing sensor_msgs/Joy and have a subscriber node in Isaac mapping axes to joint targets.
*TODO insert excalibre whiteboard diagram of the data pipeline*

## Camera Setup on Isacc Sim
https://www.youtube.com/watch?v=yuV8AYAeW_c

## Pick and place task with VLA
- Use ROS2 backbone for bridging the VLA with Isaac SIM
### OpenVLA-OFT
### PI-0.5
### GR00T N1
### ACT
- Pick and place blocks with non fine tuned VLA, we should get pretty bad performance

## Fine tune VLA 
Scroll down to Practical Considerations here for some fine tuning guides for gr00t n1 https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/10-groot.html






