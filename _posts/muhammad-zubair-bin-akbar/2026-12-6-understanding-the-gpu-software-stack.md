---
author: Muhammad Zubair Bin Akbar
author_tag: muhammad-zubair-bin-akbar
blog_subtitle: 'Making complex computing simple.


  Exploring HPC, Linux, Slurm, Cloud, GPUs and AI through practical guides, engineering
  insights and real world knowledge.


  Founded by Muhammad Zubair Bin Akbar.'
blog_title: HPC Pulse | Muhammad Zubair Bin Akbar
blog_url: https://hpcpulse.substack.com
category: muhammad-zubair-bin-akbar
date: '2026-12-06 16:22:35'
layout: post
original_url: https://hpcpulse.substack.com/p/understanding-the-gpu-software-stack
slug: understanding-the-gpu-software-stack-from-your-application-to-the-gpu-hardware
title: Understanding the GPU Software Stack- From Your Application to the GPU Hardware
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!v4yx!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F26f878df-db85-47d9-a81a-5566cf0c2037_5956x4136.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="1011" src="https://substackcdn.com/image/fetch/$s_!v4yx!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F26f878df-db85-47d9-a81a-5566cf0c2037_5956x4136.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>When people start learning about GPU computing, they usually come across names like CUDA, ROCm, HIP, cuBLAS, rocBLAS, HSA Runtime, and GPU drivers.</p>
<p>All these technologies are important, but there is one question that often gets overlooked:</p>
<p><strong>When you run an application that uses a GPU, how does your application actually communicate with the physical GPU?</strong></p>
<p>Does PyTorch talk directly to the GPU? Does CUDA control everything? Where do libraries and drivers fit into the picture? And why does AMD have something called HSA Runtime?</p>
<p>These are all parts of the same bigger picture: the GPU software stack.</p>
<p>In this article, let&#8217;s break down this architecture layer by layer, starting with the application and working our way down to the physical GPU hardware.</p>
<p>We will use NVIDIA CUDA and AMD ROCm as examples, keeping things as simple as possible.</p>
<h2>First, what is the GPU software stack?</h2><p>Think about your computer for a moment.</p>
<p>When you open an application, it doesn&#8217;t normally communicate directly with your processor or other hardware. It relies on the operating system, drivers, and other software components to make everything work.</p>
<p>GPU computing follows a similar concept.</p>
<p>A GPU application needs several software components to work together before its instructions can be executed by the physical GPU.</p>
<p>These components form what we call the GPU software stack.</p>
<p>A simplified view looks like this:</p>
<p><strong>Application</strong></p>
<p>PyTorch, TensorFlow, scientific applications, custom GPU programs</p>
<p>&#8595;</p>
<p><strong>GPU Libraries</strong></p>
<p>cuBLAS, cuDNN, rocBLAS, MIOpen</p>
<p>&#8595;</p>
<p><strong>GPU Runtime</strong></p>
<p>CUDA Runtime, HIP Runtime</p>
<p>&#8595;</p>
<p><strong>Lower level GPU Interfaces and Runtime</strong></p>
<p>CUDA Driver API, HSA Runtime (ROCr)</p>
<p>&#8595;</p>
<p><strong>GPU Kernel Driver</strong></p>
<p>NVIDIA GPU driver, AMD amdgpu and KFD</p>
<p>&#8595;</p>
<p><strong>GPU Hardware</strong></p>
<p>NVIDIA GPUs, AMD Instinct GPUs</p>
<p>Each layer has a different responsibility. Some make programming easier, others manage execution, and others provide the interface to the physical hardware.</p>
<p>Let&#8217;s understand what each one does.</p>
<h2>1. Application: Where everything starts</h2><p>The application is the software that actually needs GPU computing power.</p>
<p>For example, imagine someone training an AI model using PyTorch.</p>
<p>They write Python code, load their dataset, define a neural network, and tell PyTorch to use the GPU.</p>
<p>Other examples include TensorFlow applications, scientific simulations, engineering applications, and custom GPU programs written in C++.</p>
<p>At this stage, the developer is mainly concerned with what they want to calculate, rather than how the GPU performs the calculation internally.</p>
<p>For example, they might request a matrix multiplication, which is one of the most common operations in AI workloads.</p>
<p>But how does the application know how to perform that operation efficiently on the GPU?</p>
<p>This is where the next layer comes in.</p>
<h2>2. GPU Libraries: Ready made tools for complex calculations</h2><p>Imagine you need to perform a mathematical operation that involves millions of calculations.</p>
<p>You could write all the code yourself, but that would take considerable time and effort.</p>
<p>Instead, you can use an existing library that already contains optimised functions for performing these operations.</p>
<p>That is exactly what GPU libraries provide.</p>
<p>They contain pre written, optimised functions that applications can use for common computational tasks.</p>
<p>For example, consider matrix multiplication.</p>
<p>Instead of developing a complete implementation from scratch, an application can use an existing GPU library to perform the operation efficiently.</p>
<p>Here are some examples:</p>
<p><strong>NVIDIA:</strong></p>
<ul><li><p>cuBLAS: Optimised mathematical operations, including matrix multiplication.</p>
</li><li><p>cuDNN: GPU accelerated operations commonly used in deep learning.</p>
</li><li><p>cuFFT: Fast Fourier Transform operations.</p>
</li></ul><p><strong>AMD:</strong></p>
<ul><li><p>rocBLAS: Optimised mathematical operations, including matrix multiplication.</p>
</li><li><p>MIOpen: Deep learning primitives and operations.</p>
</li><li><p>rocFFT: Fast Fourier Transform operations.</p>
</li></ul><p>You might notice that NVIDIA and AMD offer libraries with similar purposes.</p>
<p>They are designed to solve similar computational problems, although their implementations and supported hardware differ.</p>
<p>One important point: these libraries do not replace the application. They provide specialised functionality that applications and frameworks can call when needed.</p>
<p>Think of them as a collection of ready made tools that save developers from reinventing the wheel.</p>
<h2>3. GPU Runtime: Managing communication and execution</h2><p>Now we reach one of the most important parts of the GPU software stack.</p>
<p>The runtime provides an interface that allows applications and libraries to interact with the GPU computing environment.</p>
<p>It handles many of the operations required to get work ready for the GPU.</p>
<p>For example:</p>
<ul><li><p>Allocating memory on the GPU.</p>
</li><li><p>Copying data between CPU and GPU memory.</p>
</li><li><p>Launching GPU kernels.</p>
</li><li><p>Managing execution streams.</p>
</li><li><p>Handling synchronisation between operations.</p>
</li></ul><p>But what exactly is a GPU kernel?</p>
<p>A kernel is simply a function that is executed on the GPU.</p>
<p>For example, imagine you want to add two large arrays containing millions of numbers.</p>
<p>Instead of asking the CPU to perform every addition one by one, a GPU kernel can distribute the work across many GPU processing elements.</p>
<p>The runtime helps organise and launch that work.</p>
<p>Now let&#8217;s look at how NVIDIA and AMD approach this.</p>
<p><strong>NVIDIA: CUDA Runtime</strong></p>
<p>NVIDIA provides the CUDA Runtime API, commonly known as the CUDA Runtime.</p>
<p>It gives developers a relatively straightforward way to manage GPU memory, launch kernels, and interact with CUDA enabled GPUs.</p>
<p><strong>AMD: HIP Runtime</strong></p>
<p>AMD provides HIP, which stands for Heterogeneous computing Interface for Portability.</p>
<p>HIP offers a programming interface similar to CUDA and allows developers to write GPU applications for AMD hardware.</p>
<p>It is also useful when porting applications originally developed for CUDA.</p>
<p>One important distinction: HIP is not the entire ROCm platform. It is one of the programming interfaces available within the broader ROCm ecosystem.</p>
<p>Think of the runtime as the coordinator that helps applications organise and submit work for GPU execution.</p>
<h2>4. Lower level interfaces: CUDA Driver API and HSA Runtime</h2><p>This is where beginners often start getting confused, particularly when exploring AMD ROCm.</p>
<p>Although NVIDIA and AMD follow similar overall concepts, their underlying software architectures are not identical.</p>
<p>Let&#8217;s look at them separately.</p>
<p><strong>NVIDIA: CUDA Driver API</strong></p>
<p>Underneath the CUDA Runtime, NVIDIA provides another interface called the CUDA Driver API.</p>
<p>The CUDA Driver API offers lower level control over GPU operations.</p>
<p>It handles things such as GPU contexts, loading GPU code, managing modules, and launching kernels.</p>
<p>You might wonder why NVIDIA needs two interfaces.</p>
<p>The reason is flexibility.</p>
<p>The CUDA Runtime provides a more convenient programming interface, while the Driver API gives developers and software frameworks more direct control over GPU resources and execution.</p>
<p>Most developers do not need to interact with the Driver API directly because the CUDA Runtime handles many of these details.</p>
<p>However, applications can also use the Driver API directly.</p>
<p><strong>AMD: HSA Runtime (ROCr)</strong></p>
<p>AMD takes a different approach.</p>
<p>Within the ROCm ecosystem, you will come across something called the HSA Runtime, commonly known as ROCr.</p>
<p>But what does HSA mean?</p>
<p>HSA stands for Heterogeneous System Architecture.</p>
<p>The idea behind HSA is to provide an architecture and programming model that supports different types of processors, particularly CPUs and GPUs, working together.</p>
<p>The ROCr Runtime provides lower level interfaces for managing GPU devices, memory, execution queues, and submitting work for execution.</p>
<p>In simple terms, HIP provides a convenient programming interface, while ROCr provides lower level runtime functionality for interacting with the GPU execution environment.</p>
<p>This is why you often see HSA and ROCr mentioned when exploring the AMD ROCm software stack.</p>
<p>The important thing to remember is that CUDA Driver API and HSA Runtime are not identical technologies. They serve related roles in their respective ecosystems, but their designs and responsibilities differ.</p>
<h2>5. GPU Driver: Connecting software to hardware</h2><p>Now we move closer to the physical GPU.</p>
<p>Just like your network card, storage controller, or other hardware devices, a GPU needs a driver so that the operating system can interact with it.</p>
<p>The GPU driver provides the necessary operating system level support for GPU operations.</p>
<p>It manages hardware resources and exposes interfaces that the GPU software environment can use.</p>
<p>Let&#8217;s look at both platforms.</p>
<p><strong>NVIDIA GPU Driver</strong></p>
<p>NVIDIA provides its GPU driver software to support communication between the operating system and NVIDIA GPUs.</p>
<p>The driver includes kernel level components and user space components that work together to support GPU computing.</p>
<p>The CUDA Driver API is part of this software environment.</p>
<p><strong>AMD amdgpu Driver</strong></p>
<p>On Linux, AMD uses the amdgpu kernel driver to provide operating system support for its GPUs.</p>
<p>There is also an important component called the Kernel Fusion Driver, or KFD.</p>
<p>KFD provides the kernel level interface used by the HSA Runtime for GPU compute operations.</p>
<p>This is an important distinction:</p>
<p>ROCr is a user space runtime, whereas amdgpu and KFD provide kernel level support.</p>
<p>Think of the GPU driver as the bridge between the software environment and the physical hardware.</p>
<p>Without the appropriate driver support, the GPU software stack cannot properly interact with the device.</p>
<h2>6. GPU Hardware: Where the actual computation happens</h2><p>Finally, we reach the physical GPU.</p>
<p>Everything we have discussed so far exists to make it possible for applications to use the GPU hardware.</p>
<p>A GPU contains a large number of processing elements designed to execute many operations in parallel.</p>
<p>It also has its own memory, commonly called VRAM, where data required for GPU workloads can be stored.</p>
<p>For example, when training an AI model:</p>
<p>The model parameters and input data need to be made available to the GPU.</p>
<p>The GPU executes the mathematical operations required by the model.</p>
<p>The resulting calculations are then made available to the application.</p>
<p>Examples of GPU hardware include NVIDIA H100, H200 and B200 GPUs, as well as AMD Instinct MI300X and MI350 GPUs.</p>
<p>At this point, all the software layers above have helped prepare and submit the work that the GPU hardware needs to execute.</p>
<h2>Putting everything together: What happens when you run a GPU application?</h2><p>Let&#8217;s bring everything together using a practical example.</p>
<p>Imagine you have a PyTorch application that performs matrix multiplication using an NVIDIA GPU.</p>
<p>What happens behind the scenes?</p>
<p><strong>First</strong>, you run your PyTorch application and request a matrix multiplication.</p>
<p><strong>Second</strong>, PyTorch uses an appropriate GPU library, such as cuBLAS, to perform the mathematical operation.</p>
<p><strong>Third</strong>, the CUDA Runtime manages the necessary memory operations and GPU kernel launch.</p>
<p><strong>Fourth</strong>, the CUDA Driver API provides the lower level interface for GPU execution.</p>
<p><strong>Fifth</strong>, the NVIDIA GPU driver provides the operating system and hardware interface.</p>
<p><strong>Finally</strong>, the GPU executes the matrix multiplication and produces the results.</p>
<p>The results eventually become available to your application.</p>
<p>The same general concept applies to AMD GPUs, but the software components are different.</p>
<p>For example, an AMD based application might use PyTorch with ROCm, rocBLAS, HIP Runtime, ROCr Runtime, and the AMD GPU driver.</p>
<p>There is one important detail worth remembering: this is a simplified conceptual flow, not a strict sequence of separate components. Applications can interact with different layers directly, and libraries may call runtime APIs themselves.</p>
<p>The main idea is that the application does not normally need to manage every hardware level detail. The software stack takes care of much of that complexity.</p>
<h2>Why should HPC engineers understand these layers?</h2><p>Understanding the GPU software stack is not only useful for application developers.</p>
<p>It is particularly important for HPC engineers and system administrators who deploy, maintain, and troubleshoot GPU enabled infrastructure.</p>
<p>Imagine a few common situations.</p>
<p><strong>Your application cannot detect the GPU.</strong></p>
<p>The problem could be related to the application, framework installation, GPU visibility, or driver configuration.</p>
<p><strong>A CUDA or HIP application fails to start.</strong></p>
<p>You may need to investigate missing runtime libraries, incompatible dependencies, or driver compatibility.</p>
<p><strong>The GPU is detected, but the application fails during execution.</strong></p>
<p>The issue might be related to the runtime, lower level execution environment, or GPU driver.</p>
<p><strong>Your GPU is available, but performance is lower than expected.</strong></p>
<p>The problem could involve inefficient GPU kernels, library versions, memory transfers, or hardware utilisation.</p>
<p>Understanding the different layers gives you a much better starting point when investigating these issues.</p>
<p>It also helps explain why installing a GPU driver alone does not necessarily give you a complete GPU computing environment.</p>
<p>You may still need the appropriate runtime, libraries, compiler toolchain, and application dependencies.</p>
<h2>Final thoughts</h2><p>GPU computing is often introduced through programming frameworks such as PyTorch, TensorFlow, CUDA, and ROCm.</p>
<p>However, there is an entire software architecture underneath these technologies that makes GPU acceleration possible.</p>
<p>Once you understand how applications interact with libraries, runtimes, drivers, and eventually the physical GPU, many previously confusing concepts start to make sense.</p>
<p>You don&#8217;t need to understand every internal detail straight away.</p>
<p>Start by understanding what each layer does and why it exists.</p>
<p>That foundation will make it much easier to explore CUDA, ROCm, GPU programming, and modern AI infrastructure in greater depth.</p>
<p>Because understanding GPU computing is not just about knowing what a GPU can do. It is also about understanding all the software that makes it possible.</p>
<div><hr /></div>