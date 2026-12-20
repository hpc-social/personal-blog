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
date: '2026-12-13 20:59:22'
layout: post
original_url: https://hpcpulse.substack.com/p/intel-vs-amd-in-hpc-how-cpu-architecture
slug: intel-vs-amd-in-hpc-how-cpu-architecture-affects-your-jobs
title: Intel vs AMD in HPC- How CPU Architecture Affects Your Jobs
---

<p></p>
<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!bWXY!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F872b0fe9-82d9-4aaf-8edf-d4d9faeefb02_6000x4000.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="971" src="https://substackcdn.com/image/fetch/$s_!bWXY!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F872b0fe9-82d9-4aaf-8edf-d4d9faeefb02_6000x4000.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>When working with High Performance Computing (HPC), we often focus on the number of CPU cores, available memory, GPUs and network performance.</p>
<p>But there is another important question that is sometimes overlooked:</p>
<p><strong>Does it matter whether an HPC server uses an Intel or AMD processor?</strong></p>
<p>The answer is yes.</p>
<p>Although both Intel and AMD processors can run scientific applications, simulations and other computational workloads, their architectures are not identical.</p>
<p>These differences can influence how an HPC cluster is configured, how applications use available resources and, ultimately, how long a job takes to complete.</p>
<p>For someone submitting jobs through Slurm, the difference might not always be visible. The same job script could run successfully on both Intel and AMD compute nodes, yet deliver different performance.</p>
<p>Let&#8217;s understand why.</p>
<h2>Intel Xeon vs AMD EPYC: What are we comparing?</h2><p>In the HPC environment, two processor families you will commonly encounter are Intel Xeon and AMD EPYC.</p>
<p>Both are designed for demanding workloads, including scientific computing, engineering simulations, research and AI infrastructure.</p>
<p>However, they use different processor designs and have different characteristics depending on their generation and model.</p>
<p>For example, consider two hypothetical compute nodes:</p>
<ul><li><p><strong>Node A:</strong> Intel Xeon with 32 physical CPU cores.</p>
</li><li><p><strong>Node B:</strong> AMD EPYC with 64 physical CPU cores.</p>
</li></ul><p>At first glance, the AMD node appears to offer twice as many physical cores.</p>
<p>Does that mean it will complete every HPC job twice as fast?</p>
<p>Not necessarily.</p>
<p>The actual performance depends on several factors, including CPU frequency, memory bandwidth, cache, application design and how efficiently the software uses available cores.</p>
<p>This is why comparing processors based only on core count can be misleading.</p>
<h2>1. Core count is only part of the story</h2><p><a href="https://hpcpulse.substack.com/p/how-cpus-and-gpus-work-understanding">We have previously discussed CPU cores and threads</a>, so let&#8217;s briefly connect that knowledge to processor selection.</p>
<p>A physical CPU core is an individual processing unit capable of executing instructions.</p>
<p>Modern processors also support technologies that allow multiple hardware threads to run on a single physical core.</p>
<p>Intel calls its technology Hyper Threading, while AMD uses Simultaneous Multithreading (SMT).</p>
<p>For example, a processor with 32 physical cores and two hardware threads per core can expose 64 logical CPUs to the operating system.</p>
<p>However, two logical CPUs sharing one physical core do not provide the same processing resources as two independent physical cores.</p>
<p>Why does this matter in HPC?</p>
<p>Imagine running a computational simulation that can effectively use 32 physical cores.</p>
<p>A processor with 32 physical cores could be a suitable match.</p>
<p>But if another processor has 64 physical cores, it could potentially provide more parallel processing capacity.</p>
<p>The important word here is <em>potentially</em>.</p>
<p>If the application cannot use additional cores efficiently, those extra cores might not provide much benefit.</p>
<p>For highly parallel workloads, core count can be important. For applications relying heavily on individual core performance, other processor characteristics may matter more.</p>
<h2>2. Memory bandwidth: When the CPU is waiting for data</h2><p>One of the most important considerations in HPC is memory bandwidth.</p>
<p>Think about a processor as a team of workers.</p>
<p>The CPU cores are the workers and system memory is where they collect the information needed to complete their tasks.</p>
<p>Now imagine having 64 workers but only a limited number of pathways to access the information they need.</p>
<p>Even though you have plenty of workers, they might spend time waiting for data.</p>
<p>This is similar to what happens when an application becomes limited by memory bandwidth.</p>
<p>Memory bandwidth describes how much data can be transferred between the processor and memory over a given period.</p>
<p>Some scientific applications continuously read and write large datasets. For these workloads, memory bandwidth can have a significant impact on performance.</p>
<p>Intel Xeon and AMD EPYC processors have different memory architectures depending on their generation and model.</p>
<p>The number of supported memory channels, memory type and supported memory speeds all influence available bandwidth.</p>
<p>This means that when selecting an HPC processor, we should consider more than the number of CPU cores.</p>
<p>We also need to ask:</p>
<ul><li><p>How much memory bandwidth is available?</p>
</li><li><p>How many memory channels does the processor support?</p>
</li><li><p>Is the application limited by CPU processing or memory access?</p>
</li></ul><p>A processor with more cores does not automatically deliver better performance if those cores are constantly waiting for data.</p>
<h2>3. NUMA: Why memory location matters</h2><p>Another important concept is NUMA, which stands for Non Uniform Memory Access.</p>
<p>This is particularly relevant when working with modern multi socket servers and larger AMD EPYC and Intel Xeon systems.</p>
<p>Let&#8217;s simplify it.</p>
<p>Imagine a server with two CPU sockets.</p>
<p>Each processor has access to its own local memory. However, it can also access memory connected to the other processor.</p>
<p>Accessing local memory is generally faster than accessing remote memory through another processor&#8217;s memory connection.</p>
<p>This is the basic idea behind NUMA.</p>
<p>Why does this matter?</p>
<p>Imagine an application running across 32 CPU cores.</p>
<p>If the application accesses memory located on a different NUMA node, it may experience additional memory access latency.</p>
<p>For memory intensive workloads, this can affect performance.</p>
<p>Both Intel and AMD systems support NUMA architectures, but their layouts can differ.</p>
<p>For example, AMD EPYC processors use a chiplet based design in many generations, where multiple CPU core complexes are connected within a processor package.</p>
<p>Intel Xeon processors also have their own internal designs for connecting cores, caches and memory controllers.</p>
<p>The exact NUMA layout depends on the processor generation, server configuration and BIOS settings.</p>
<p>For HPC administrators, understanding this layout is important when configuring CPU affinity, memory binding and job placement.</p>
<p>The goal is simple: keep an application&#8217;s CPU execution and memory access as efficient as possible.</p>
<h2>4. How does Slurm see Intel and AMD processors?</h2><p>Now let&#8217;s connect processor architecture to something HPC administrators and users work with every day: Slurm.</p>
<p>Slurm does not allocate resources based on whether a processor is manufactured by Intel or AMD.</p>
<p>It works with the resources reported by the operating system and the node configuration.</p>
<p>For example, Slurm can see:</p>
<ul><li><p>Available CPUs.</p>
</li><li><p>CPU topology.</p>
</li><li><p>Sockets.</p>
</li><li><p>Cores per socket.</p>
</li><li><p>Hardware threads.</p>
</li><li><p>Available memory.</p>
</li><li><p>Configured node features.</p>
</li></ul><p>Consider two compute nodes:</p>
<p>The first node uses an Intel Xeon processor with 32 physical cores, two hardware threads per core and 256 GB of memory. This gives the operating system 64 logical CPUs.</p>
<p>The second node uses an AMD EPYC processor with 64 physical cores, two hardware threads per core and 512 GB of memory. In this case, the operating system sees 128 logical CPUs.</p>
<p>These are hypothetical configurations, not specifications for particular processor models.</p>
<p>From Slurm&#8217;s perspective, both are compute nodes with available CPU and memory resources.</p>
<p>A user could submit the following job:</p>
<pre><code><code>#!/bin/bash
#SBATCH --job-name=simulation
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
#SBATCH --mem=32G
#SBATCH --time=02:00:00

./my_application</code></code></pre><p>The job requests one node, one task, 16 CPUs and 32 GB of memory.</p>
<p>Slurm can schedule this job on either node, provided both are eligible and have sufficient available resources.</p>
<p>However, the application might perform differently on each node.</p>
<p>Why?</p>
<p>Because 16 allocated CPUs do not necessarily represent identical processing capabilities across different processor models.</p>
<p>The processor frequency, cache, memory bandwidth and NUMA layout can all influence execution time.</p>
<p><strong>Slurm allocates resources, but the underlying processor determines how those resources actually perform.</strong></p>
<h2>5. Does the same Slurm job need different configurations on Intel and AMD?</h2><p>Not necessarily.</p>
<p>This is an important point for beginners.</p>
<p>In many cases, an application can run on both Intel and AMD processors using exactly the same Slurm submission script.</p>
<p>You do not normally need to rewrite your job script simply because the compute node uses a different CPU manufacturer.</p>
<p>However, the best resource configuration can depend on the application and processor architecture.</p>
<p>Let&#8217;s look at three practical examples.</p>
<p><strong>Example A: Single threaded application</strong></p>
<p>Imagine an application that mainly uses one CPU core.</p>
<p>You submit a job requesting 32 CPUs, but the application can only effectively use one.</p>
<p>The remaining allocated CPUs provide little or no benefit.</p>
<p>In this situation, individual core performance, CPU frequency and application optimisation become important.</p>
<p>Having more physical cores in the processor will not automatically improve the application&#8217;s execution time.</p>
<p><strong>Example B: Multi threaded application</strong></p>
<p>Now imagine an application that can use 32 CPU cores simultaneously.</p>
<p>Here, physical core count becomes more important.</p>
<p>An AMD EPYC node with 64 physical cores might offer more room for parallel workloads than an Intel Xeon node with 32 physical cores.</p>
<p>However, the actual performance still depends on how efficiently the application uses those cores.</p>
<p><strong>Example C: Memory intensive application</strong></p>
<p>Consider a scientific simulation that continuously accesses large amounts of memory.</p>
<p>In this situation, memory bandwidth and NUMA placement can become critical.</p>
<p>Giving the application additional CPU cores might not improve performance if the memory subsystem is already the bottleneck.</p>
<p>These examples demonstrate why HPC administrators need to understand the application before deciding how many resources to allocate.</p>
<h2>6. CPU binding: Making sure jobs use the intended cores</h2><p>We have discussed how processors can have different physical layouts.</p>
<p>But how do we make sure an application uses the CPU resources allocated to it efficiently?</p>
<p>This is where CPU binding becomes important.</p>
<p>CPU binding helps control which CPU cores a task can run on.</p>
<p>For example, an MPI application might run multiple processes across a compute node.</p>
<p>Without appropriate placement, tasks may not use the CPU topology as efficiently as expected.</p>
<p>Slurm provides CPU binding options to control task placement.</p>
<p>For example:</p>
<pre><code><code>srun --cpu-bind=cores ./my_application</code></code></pre><p>This asks Slurm to bind tasks to CPU cores.</p>
<p>There are also memory binding options that can help control where memory is allocated.</p>
<p>For example:</p>
<pre><code><code>srun --cpu-bind=cores --mem-bind=local ./my_application</code></code></pre><p>This requests CPU core binding and local memory binding, subject to the node topology and Slurm configuration.</p>
<p>Why is this useful?</p>
<p>Because an application running on an Intel node might have a different CPU and NUMA layout from one running on an AMD node.</p>
<p>Understanding the topology helps administrators make better decisions about task placement and resource allocation.</p>
<h2>7. What about software compatibility and CPU optimisation?</h2><p>There is another important difference that often gets overlooked: software compilation and optimisation.</p>
<p>Applications do not simply use every processor capability automatically.</p>
<p>They need software that can take advantage of the available hardware.</p>
<p>For example, modern processors support specialised instruction sets such as AVX and AVX-512.</p>
<p>These instructions allow processors to perform certain mathematical operations on multiple data elements simultaneously.</p>
<p>This is particularly useful in scientific computing and numerical simulations.</p>
<p>However, instruction set support varies between processor generations and models.</p>
<p>A binary compiled with instructions that are not supported by the target processor may fail to run.</p>
<p>Even when an application runs successfully, it might not be using the most suitable optimisation for that processor.</p>
<p>This is why HPC software environments often provide different compiler and library options.</p>
<p>Some commonly used tools include:</p>
<ul><li><p>GCC for general purpose compilation.</p>
</li><li><p>Intel oneAPI for Intel&#8217;s compiler and development ecosystem.</p>
</li><li><p>AMD AOCL for AMD&#8217;s optimised mathematical libraries.</p>
</li></ul><p>The important thing is not to assume that software optimised for one processor will automatically deliver the same performance on another.</p>
<p>For administrators managing shared HPC software environments, compiler options and library compatibility deserve attention.</p>
<h2>8. Can Intel and AMD nodes exist in the same HPC cluster?</h2><p>Absolutely.</p>
<p>An HPC cluster does not need to use processors from a single manufacturer.</p>
<p>You can have Intel based and AMD based compute nodes managed by the same Slurm controller.</p>
<p>For example, imagine an HPC cluster with three compute nodes.</p>
<p>The first node, <code>compute01</code>, uses an Intel Xeon processor with 32 physical cores.</p>
<p>The second node, <code>compute02</code>, uses an AMD EPYC processor with 64 physical cores.</p>
<p>The third node, <code>compute03</code>, also uses an AMD EPYC processor, but with 96 physical cores.</p>
<p>All three nodes can be managed by the same Slurm controller, even though they use different processor architectures and have different CPU capacities.</p>
<p>However, administrators can configure node features to allow users to select the hardware they need.</p>
<p>For example, an administrator could define features such as <code>intel</code> and <code>amd</code> in the Slurm node configuration.</p>
<p>Users could then request a particular processor family.</p>
<p>For Intel:</p>
<pre><code><code>#SBATCH --constraint=intel</code></code></pre><p>For AMD:</p>
<pre><code><code>#SBATCH --constraint=amd</code></code></pre><p>These examples assume that the corresponding features have already been configured by the administrator.</p>
<p>This becomes useful when certain applications perform better on a particular processor family or when software compatibility requires specific CPU capabilities.</p>
<p>It also allows administrators to manage different types of compute nodes without maintaining completely separate clusters.</p>
<h2>9. A practical example: Comparing the same job on Intel and AMD</h2><p>Let&#8217;s bring everything together.</p>
<p>Imagine you have an HPC cluster with two compute nodes:</p>
<ul><li><p>Intel node: 32 physical cores and 256 GB RAM.</p>
</li><li><p>AMD node: 64 physical cores and 512 GB RAM.</p>
</li></ul><p>A researcher submits the same simulation to both nodes using an identical Slurm job script.</p>
<p>The Intel node completes the job in 45 minutes.</p>
<p>The AMD node completes it in 30 minutes.</p>
<p>Does this mean AMD is always faster?</p>
<p>No.</p>
<p>We have only measured one particular application on two particular systems.</p>
<p>To understand the difference, an HPC administrator should investigate several things.</p>
<p><strong>First, check CPU utilisation.</strong></p>
<p>Is the application actually using all the allocated CPUs?</p>
<p>If the application only uses a few cores, the additional cores on the AMD node might not be the main reason for the difference.</p>
<p><strong>Second, check memory bandwidth.</strong></p>
<p>Is the application spending significant time waiting for memory?</p>
<p>A memory intensive application might behave differently depending on the memory architecture and configuration.</p>
<p><strong>Third, check NUMA placement.</strong></p>
<p>Are CPU tasks and memory allocations being placed efficiently?</p>
<p>Poor placement can affect performance even when sufficient resources are available.</p>
<p><strong>Fourth, check CPU frequency and instruction support.</strong></p>
<p>Are the processors running at different frequencies? Is the application using processor specific optimisations?</p>
<p><strong>Finally, check the application itself.</strong></p>
<p>Is it single threaded, multi threaded or MPI based? Does it scale efficiently as more CPU resources become available?</p>
<p>This is how performance testing should be approached.</p>
<p>Rather than assuming one processor is faster, we investigate what the application actually needs.</p>
<h2>So, which is better for HPC: Intel or AMD?</h2><p>There is no universal answer.</p>
<p>Both Intel Xeon and AMD EPYC processors are used in modern HPC environments.</p>
<p>The right choice depends on the workload, processor generation, system configuration and application requirements.</p>
<p>For example:</p>
<ul><li><p>Highly parallel workloads may benefit from a larger number of physical cores.</p>
</li><li><p>Applications with limited parallelism may depend more on individual core performance.</p>
</li><li><p>Memory intensive simulations may benefit from higher memory bandwidth.</p>
</li><li><p>Scientific applications may benefit from specific CPU instruction sets.</p>
</li><li><p>MPI applications may also depend heavily on network performance, communication patterns and CPU placement.</p>
</li></ul><p>The important thing is to understand what the application needs before choosing the hardware.</p>
<p>A processor with more cores is not automatically the better choice, just as a processor with a higher clock speed is not automatically faster for every workload.</p>
<h2>Final thoughts</h2><p>When working with HPC, it is easy to focus on Slurm resource requests such as CPUs, memory and execution time.</p>
<p>But behind every job is physical hardware with its own architecture, memory layout and processing capabilities.</p>
<p>Two compute nodes might offer the same number of CPUs but deliver different performance for the same application.</p>
<p>Understanding Intel and AMD processors helps us look beyond resource allocation and understand what is actually happening underneath.</p>
<p>For HPC administrators, this knowledge helps with compute node selection, Slurm configuration, CPU binding and performance troubleshooting.</p>
<p>For researchers and users, it helps explain why the same application can behave differently depending on where it runs.</p>
<p><strong>In HPC, knowing how many CPUs your job needs is important. Understanding what those CPUs can actually deliver is just as important.</strong></p>