---
title: Writing a simple device driver
tags: [Linux]
style: fill
color: 
description: We are going to see what are device drivers, types and related cmd utils while writing a basic char driver
---

## What are device drivers
A device driver is a specific software that interact with and control an hardware. Let's say suppose you found a piece of hardware that no one knows ( like an alien tech fell out of sky :) ) but it has an manual saying if you give it these instrcutions when connected to your computer then it would perfrom certain actions or if something happens then it would send some info. Then to use that device we would then needed to write a driver to send or recieve something from the device.

### Types of device drivers
well there a are differnt types of device drivers. The below are the ones I could think off
-Character drivers
-Block drivers
-Network drivers

## Things that are good to know before writing an driver
- The piece of code that we write is going to run kernel mode (well there are aslo some user space drivers but we will assume that we are writing kernel device drivers in this case). So that mean the wouldn't be any protection or security that is genreally provided by the kernel for an user space program. So we have to write the code very carefully.

- As the code we write is used inside kernel there won't we any libc functions or data structures that we typically use. We can only use whatever is provied in the kernel source. The module that we write can be is going to be compiler and linked with the help the kernel Makefile. The kernel has its own build system and it's own way how to deal with whole build process.

- The linux kernel generally thinks or tries to treat an hardware like a file. So each hardware would be associated with a file entry somewhere. So when an user perform some actions on that file the kernel triggers its correspoding driver which then handles whatever that needs to handeled. It kinda makes seems if you think about it, all the files operations like open, read, write etc... are basically how we interact with a hardware device for general usecases.

## Le Plan
We are going to write the a basic

