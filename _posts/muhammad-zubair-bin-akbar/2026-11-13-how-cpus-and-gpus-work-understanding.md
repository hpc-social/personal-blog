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
date: '2026-11-13 16:04:07'
layout: post
original_url: https://hpcpulse.substack.com/p/how-cpus-and-gpus-work-understanding
slug: how-cpus-and-gpus-work-understanding-cores-threads-and-compute-architectures
title: How CPUs and GPUs Work- Understanding Cores, Threads and Compute Architectures
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!QHNu!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F94a8709b-f119-44be-8666-a36e40d63014_4000x3000.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="1092" src="https://substackcdn.com/image/fetch/$s_!QHNu!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F94a8709b-f119-44be-8666-a36e40d63014_4000x3000.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>When we talk about High Performance Computing (HPC), we often hear terms such as CPU cores, GPU threads, compute units, parallel processing and heterogeneous computing.</p>
<p>These terms are frequently used when discussing powerful servers, AI systems and scientific applications. But what do they actually mean?</p>
<p>How does a CPU execute instructions? Why are GPUs designed to handle thousands of threads? What makes a CPU different from a GPU? And why do some processors combine CPU and GPU resources within the same architecture?</p>
<p>To understand modern HPC systems, we first need to understand how processors execute work and how their computing resources are organised.</p>
<p>Let&#8217;s start with the basics.</p>
<h2>1. What Does a Processor Actually Do?</h2><p>At its simplest, a processor executes instructions.</p>
<p>Think about a computer program that needs to calculate the sum of two numbers:</p>
<pre><code><code>a = 10
b = 20
result = a + b</code></code></pre><p>The processor needs to execute instructions to retrieve the values, perform the addition and store the result.</p>
<p>A processor repeatedly performs operations such as fetching instructions, decoding them and executing them.</p>
<p>This is the fundamental job of a CPU or GPU, although their architectures and the way they organise execution are different.</p>
<p>A processor contains several hardware components that work together to execute instructions. These include execution units, registers, control logic and other supporting components.</p>
<p>The important question is how a processor handles multiple operations and tasks.</p>
<p>This brings us to cores and threads.</p>
<h2>2. Understanding CPU Cores and Threads</h2><h3>What is a CPU core?</h3><p>A CPU core is an individual processing unit within a processor.</p>
<p>You can think of a core as a worker who can independently execute instructions.</p>
<p>A CPU with eight physical cores has eight processing units capable of executing different instruction streams concurrently.</p>
<p>For example, imagine an HPC server with an eight core CPU. One core might execute part of a scientific calculation, another might handle a separate process, while other cores work on additional tasks.</p>
<p>This allows multiple workloads to make progress at the same time.</p>
<p>However, having more cores does not automatically make every application faster. The application must be designed to divide its work across multiple cores.</p>
<h3>What is a thread?</h3><p>A thread is an execution path within a program. It represents a sequence of instructions that can make progress independently of other threads.</p>
<p>Imagine processing a dataset containing one million records.</p>
<p>Instead of processing every record sequentially, an application could divide the dataset into smaller sections and assign each section to a different thread.</p>
<p>Each thread works on its assigned section. If the system has enough available processing resources, multiple threads can execute concurrently.</p>
<p>There is also an important distinction between software threads and hardware threads.</p>
<p>A software thread is created by an application or runtime. A hardware thread is an execution context supported by the CPU.</p>
<p>Modern CPUs can use Simultaneous Multithreading (SMT), allowing one physical core to maintain multiple hardware execution contexts.</p>
<p>For example, an eight core CPU with two way SMT may expose 16 logical CPUs to the operating system.</p>
<p>This does not mean the processor has 16 physical cores. The two hardware threads on each core share some of the same underlying execution resources.</p>
<h3>How does this relate to HPC?</h3><p>In HPC environments, applications frequently use technologies such as OpenMP and MPI.</p>
<p>OpenMP allows applications to create multiple threads that can execute across CPU cores within a shared memory system.</p>
<p>MPI allows separate processes to communicate, including across different compute nodes.</p>
<p>For example, a scientific application might use MPI to distribute work across four compute nodes and OpenMP to create multiple threads within each node.</p>
<p>This combination is commonly used in parallel HPC applications.</p>
<h2>3. Understanding GPUs and GPU Threads</h2><p>A GPU, or Graphics Processing Unit, is designed to handle large amounts of parallel computation.</p>
<p>Although GPUs were originally developed primarily for graphics processing, their ability to perform many similar calculations simultaneously made them extremely useful for scientific computing, simulations and AI.</p>
<p>A CPU is generally designed to handle a wide variety of tasks, including complex instructions and different execution paths.</p>
<p>A GPU, on the other hand, is designed to execute large numbers of operations in parallel.</p>
<p>Consider an application that needs to add two arrays containing one million numbers.</p>
<p>The calculation for each element is independent of the others.</p>
<p>A GPU can divide this work into thousands of smaller execution tasks, allowing many calculations to be performed concurrently.</p>
<h3>What is a GPU thread?</h3><p>A GPU thread represents an individual execution instance that performs instructions on its assigned data.</p>
<p>For example, one GPU thread might calculate the result for the first element of an array, while another calculates the second element.</p>
<p>Thousands of these threads can be organised and scheduled by the GPU.</p>
<p>In NVIDIA CUDA terminology, threads are grouped into blocks, and blocks are organised into a grid.</p>
<p>Threads are also executed in groups called warps. On NVIDIA GPUs, a warp typically contains 32 threads.</p>
<p>The hardware schedules these warps across its Streaming Multiprocessors (SMs).</p>
<p>It is important to understand that a GPU thread is not the same as a physical CPU core. Thousands of GPU threads do not require thousands of separate physical processing units.</p>
<p>Instead, the GPU hardware schedules and executes groups of threads across its available execution resources.</p>
<p>This is one of the reasons GPUs can support such a large number of parallel tasks.</p>
<h3>CPU threads vs GPU threads</h3><p>Although both CPUs and GPUs use threads, they organise and execute them differently.</p>
<p>CPU threads are generally designed to handle varied instruction sequences and more independent execution paths.</p>
<p>GPU threads are designed to support large scale parallelism, often performing similar operations across large collections of data.</p>
<p>For example, a CPU might handle the application logic, prepare data and coordinate the workload, while a GPU performs thousands of mathematical operations on that data.</p>
<p>Both are important, but they are optimised for different types of work.</p>
<h2>4. Why Do Different Processors Have Different Architectures?</h2><p>Now that we understand CPU cores and GPU threads, we can look at how processors are designed.</p>
<p>A compute architecture describes how processing resources are organised and how they interact with other components of a system.</p>
<p>One important difference between processor architectures is how many types of processing resources are available and how they access memory.</p>
<p>Let&#8217;s look at three common examples.</p>
<h2>5. CPU, Discrete GPU and Integrated GPU Architectures</h2><h3>CPU based architecture</h3><p>In a traditional CPU based system, the CPU performs the main processing operations.</p>
<p>It contains multiple cores, and each core can execute instructions independently.</p>
<p>The CPU also has its own memory controllers and cache hierarchy to support efficient data access.</p>
<p>This architecture is common in traditional servers and many HPC compute nodes.</p>
<h3>Discrete GPU architecture</h3><p>A discrete GPU is a separate processor installed in a system, usually connected through PCIe or another high speed interconnect.</p>
<p>It has its own processing resources and dedicated memory.</p>
<p>Imagine an HPC server containing a CPU and a separate GPU.</p>
<p>The CPU handles general application tasks, while the GPU handles workloads that benefit from massive parallel computation.</p>
<p>In this architecture, the CPU and GPU generally operate with separate physical memory spaces.</p>
<p>This means the application or its runtime needs to manage how data becomes available to each processor.</p>
<p>The separation between these memory spaces is an important architectural consideration when designing GPU accelerated applications.</p>
<h3>Integrated GPU and APU architecture</h3><p>An integrated GPU is built into the same processor package or system on chip as the CPU.</p>
<p>Many integrated GPU designs share system memory with the CPU.</p>
<p>An APU, or Accelerated Processing Unit, is a term commonly associated with AMD processors that combine CPU and GPU capabilities within one chip or package.</p>
<p>In these architectures, CPU and GPU compute resources can access a shared memory space, depending on the hardware design.</p>
<p>This can reduce the need to transfer data between completely separate physical memory spaces.</p>
<p>However, shared memory does not mean that CPU and GPU resources have identical performance characteristics. They may compete for memory bandwidth and other shared resources.</p>
<p>The important distinction is how the processing units and memory are organised, rather than simply whether the CPU and GPU are located on the same chip.</p>
<h2>6. What Is Heterogeneous Computing?</h2><p>Modern HPC and AI systems increasingly combine different types of processing resources.</p>
<p>This approach is called heterogeneous computing.</p>
<p>Instead of relying on only one type of processor, a system combines resources such as CPUs and GPUs so that each can perform the work it is best suited for.</p>
<p>For example, an AI training workload might use:</p>
<ul><li><p>CPU cores to manage the application and prepare data.</p>
</li><li><p>GPU compute units to perform mathematical operations.</p>
</li><li><p>Multiple GPUs to distribute larger workloads.</p>
</li><li><p>High speed networking to exchange information between GPUs across different servers.</p>
</li></ul><p>This combination allows applications to take advantage of different processor architectures.</p>
<p>It is also important to understand that heterogeneous computing is not limited to CPUs and GPUs. Modern systems can include other specialised processing resources such as AI accelerators and data processing units.</p>
<p>The objective is to improve overall system performance by selecting the right processing resources for different tasks.</p>
<h2>7. Why Does Memory Architecture Matter?</h2><p>Although this article focuses on processors, memory is an important part of understanding compute architecture.</p>
<p>A processor needs access to instructions and data before it can perform calculations.</p>
<p>However, different processor designs organise memory differently.</p>
<p>For example, a traditional CPU system uses system memory accessed through the CPU memory controllers.</p>
<p>A discrete GPU generally has its own dedicated memory, while many integrated GPU designs share system memory with the CPU.</p>
<p>These differences affect how applications are designed and how data moves through a system.</p>
<p>They also influence performance, particularly when a workload needs to move large amounts of data between processing resources.</p>
<p>Memory hierarchy, cache, bandwidth and High Bandwidth Memory (HBM) are important topics in their own right. We will explore these in more detail in a separate article.</p>
<h2>8. What Comes Next in Processor Design?</h2><p>Modern processor designs are becoming increasingly complex.</p>
<p>Traditional processors were often designed around a single large silicon die containing the main processing components.</p>
<p>However, manufacturing increasingly large and complex chips introduces challenges related to manufacturing yields, physical size, cost and power.</p>
<p>This is where chiplet architecture becomes important.</p>
<p>Instead of building everything into one large die, manufacturers can combine multiple smaller dies within a single package.</p>
<p>Different chiplets can perform different functions, such as CPU processing, GPU computation and I/O operations.</p>
<p>Advanced packaging technologies allow these components to communicate with one another at high speeds.</p>
<p>Some modern designs also combine compute chiplets with High Bandwidth Memory (HBM), bringing large memory bandwidth close to the processing resources.</p>
<p>These technologies are helping shape the next generation of HPC and AI processors.</p>
<p>We will explore chiplets, HBM and advanced processor packaging in upcoming articles.</p>
<h2>Conclusion</h2><p>Understanding modern processors starts with understanding how they execute work.</p>
<p>CPU cores provide processing resources for executing instruction streams, while threads allow applications to divide work into smaller execution paths.</p>
<p>GPUs take parallelism further by organising large numbers of threads across their available execution resources.</p>
<p>Different processor architectures also organise compute resources and memory in different ways. This includes traditional CPU systems, discrete GPUs and integrated CPU and GPU designs.</p>
<p>These fundamentals are important for anyone learning HPC because they help explain why some applications benefit from more CPU cores, why others perform better on GPUs, and why modern systems increasingly combine different processing architectures.</p>
<p>Before exploring advanced concepts such as chiplets, HBM and heterogeneous integration, it is important to understand how the processors themselves work.</p>
<p>That is the foundation of modern high performance computing.</p>