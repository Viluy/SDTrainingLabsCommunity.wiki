# Ditching the NovelAI Look

[TOC]

Last Updated: 11/5

## What is the Novel AI Look?
If you've seen a lot of pictures generated with the NovelAI model, you've probably noticed that they've all got a fairly similar look. Look at enough AI pictures, and they'll all start to look the same. This is a problem if you're looking to make cool art, because no matter how much effort you spend on your art, it's going to look similar to what everyone else makes. 

It's hard to describe what exactly it is. Is it the lighting? The shape of the face and the eyes? 
It's a lot of things, and the reasons for it are fairly complicated. But what matters is, how can you avoid it?

Right now, there are two ways that we know about: Hypernetworks and Prompts. But as more people start banging on this, doubtless new ways will be discovered. This guide will be updated as more is learnt about making art with NovelAI and other checkpoints. 

## Avoiding the NovelAI Look

### Hypernetworks

One great way to avoid the NovelAI look is the use of hypernetworks. Training a hypernetwork isn't hard, and it's a lot of fun. (You get to feel like a real AI programmer just by throwing a few images in a directory and hitting some buttons.) 
The current best guide for hypernetwork training is called the Tiny Guide, and it's available [here](https://github.com/AUTOMATIC1111/stable-diffusion-webui/discussions/2670)
If you've got a computer with at least 8GB of VRAM, try it out!

### Prompts
Prompting is the easy way to get rid of the NovelAI look. Try these prompts and see how they affect your output. 

TIPS: 
* Weighting is very important for stylistic prompts. If you're not getting the output you want, try changing your weights!
* The Prompt Matrix script is a great way to experiment with different combinations of keywords. Experiment with different combinations of the below to get the output you want. 

#### Positive Prompts 
* game cg
* anime screenshot
* cel shading 
* matte
* thick outline
* black outline  


#### Negative Prompts
* 3D 
