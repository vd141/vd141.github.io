---
title: GIOS Syllabus Week
date:
  created: 2026-08-30
tags:
  - Notes
  - Operating Systems
---

## All About Processes
What is a process?
    - an instance of running program (there can be several instances, as we will see later)
    - also known as a task or a job

What are the components of a process?
    - data to process, register state occupying memory
    - its state, represented by the stack position or program counter
    - hardware resources, like I/O or memory

What's the difference between an application/program and a process?
    - an application is static - it's not running and is stored on disk or in flash memory
    - a process is an active application - it is loaded in memory
    - a program can be run multiple times - each running program is a process
    
Are all processes running?
    - not necessarily. a process can be waiting. in this case, it is active, but not running
    - a process would wait, for example, if the cpu were working on a different task, or if user input is required

What are a processes characteristics?
    - 

What is the difference between virtual and physical address space?
    - a virtual address space is the memory that the process runs on, from the programmer's perspective. two processes can be using the same address space, but that is because they are both using virtual addresses. they are not actually using the same hardware address
    - the physical address is the address on the underlying hardware that is actually being used by a process. 
    - a page table maps the virtual address of a process to the hardware address
    - 
