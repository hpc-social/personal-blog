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
date: '2026-12-27 11:54:54'
layout: post
original_url: https://hpcpulse.substack.com/p/understanding-linux-cpu-scheduling
slug: understanding-linux-cpu-scheduling-and-process-affinity-in-hpc-environments
title: Understanding Linux CPU Scheduling and Process Affinity in HPC Environments
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!P0T8!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb6ccd2a0-a29f-423a-b8fc-d4938e0ae4f7_7008x4672.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="971" src="https://substackcdn.com/image/fetch/$s_!P0T8!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb6ccd2a0-a29f-423a-b8fc-d4938e0ae4f7_7008x4672.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>Modern High Performance Computing environments are built around powerful processors with dozens or even hundreds of CPU cores. These systems are designed to execute demanding scientific simulations, engineering applications, AI workloads and large scale parallel computations.</p>
<p>However, having access to a large number of CPU cores does not automatically mean that an application will use them efficiently.</p>
<p>Imagine a compute node with two processor sockets and 128 CPU cores. Several users submit computational jobs, each requesting a certain number of cores. The Linux operating system must decide which processes run on which CPU cores, when they run and how available processing resources are shared.</p>
<p>These decisions are part of Linux CPU scheduling.</p>
<p>In HPC environments, another important concept comes into play: process affinity. It determines which CPU cores a process or thread is allowed to use.</p>
<p>Understanding these two concepts helps explain why some HPC applications perform better than others, even when they run on similar hardware.</p>
<h2>What Is CPU Scheduling?</h2><p>CPU scheduling is the mechanism Linux uses to decide which process or thread gets access to a CPU core and when.</p>
<p>A Linux system can run hundreds or thousands of processes, but the number of available CPU cores is limited. The operating system therefore needs a way to manage access to those resources.</p>
<p>Think of a busy research laboratory with several scientists sharing a limited number of workstations. Each scientist needs access to a workstation to complete their work. Someone must coordinate who gets access and for how long.</p>
<p>Linux CPU scheduling performs a similar job.</p>
<p>When a process is ready to execute, it becomes eligible for CPU time. The Linux scheduler selects runnable tasks and assigns them to available CPU cores.</p>
<p>If multiple tasks are competing for the same resources, the scheduler manages their execution according to scheduling policies, priorities and system conditions.</p>
<p>The objective is to keep the system responsive while making effective use of available processing resources.</p>
<h2>How Does the Linux Scheduler Work?</h2><p>Linux uses a scheduling subsystem to manage runnable tasks across available CPU cores.</p>
<p>One important component is the Completely Fair Scheduler, traditionally known as CFS.</p>
<p>CFS has historically managed normal scheduling tasks by distributing CPU time fairly among competing processes. Modern Linux kernels have also introduced the EEVDF scheduling algorithm, which has progressively replaced CFS as the mechanism for selecting eligible tasks in the fair scheduling class.</p>
<p>The important conceptual point is that Linux tries to manage CPU access fairly while considering factors such as task priority and scheduling eligibility.</p>
<p>For example, imagine three computational processes competing for CPU resources on a system.</p>
<p>Linux must decide which process should execute, how much CPU time it receives and when another process should get an opportunity.</p>
<p>This scheduling happens continuously and is largely invisible to the application.</p>
<p>In an HPC environment, however, these decisions can influence application performance, particularly when workloads involve many threads or frequent communication between processes.</p>
<h2>Understanding CPU Affinity</h2><p>CPU affinity is the ability to restrict a process or thread to a specific set of CPU cores.</p>
<p>Without an explicit affinity restriction, Linux can generally schedule a process across different eligible CPU cores.</p>
<p>For many everyday applications, this is perfectly acceptable.</p>
<p>However, HPC workloads can be more sensitive to where their processes and threads execute.</p>
<p>Consider a scientific simulation running across 16 CPU cores. If its threads frequently move between cores, this can introduce unnecessary overhead and affect cache efficiency.</p>
<p>CPU affinity helps control this behaviour by keeping processes or threads within a defined set of CPU cores.</p>
<p>This is particularly useful for parallel applications where predictable CPU placement can improve performance.</p>
<h2>Why Does CPU Placement Matter in HPC?</h2><p>To understand why affinity matters, we need to look at how modern processors work.</p>
<p>A CPU core does not operate independently of the rest of the processor. It uses several levels of cache memory, including L1, L2 and L3, to access frequently needed data more quickly than retrieving it from system memory.</p>
<p>When a thread executes on a particular core, some of its frequently accessed data may already be available in that core&#8217;s cache.</p>
<p>If the thread moves to another core, some of that cached information may no longer be available locally. The processor might need to retrieve the data again from another cache or from system memory.</p>
<p>This can introduce additional latency.</p>
<p>For a normal desktop application, the difference might not be particularly noticeable.</p>
<p>For a large scientific simulation executing millions of calculations, small performance differences can accumulate.</p>
<p>CPU affinity can help reduce unnecessary movement between cores and improve cache locality.</p>
<p>There is also an important relationship between CPU affinity and NUMA architecture.</p>
<p>In a multi socket server, each processor socket typically has its own local memory resources. Accessing local memory is generally faster than accessing memory attached to another socket.</p>
<p>If a process runs on one socket but frequently accesses memory associated with another socket, it may experience additional memory latency.</p>
<p>This is why CPU placement and memory placement should be considered together.</p>
<p>CPU affinity alone does not guarantee optimal NUMA placement, but it can be an important part of a broader resource management strategy.</p>
<h2>Exploring CPU Affinity with Linux Commands</h2><p>Linux provides several utilities for understanding and controlling CPU affinity.</p>
<p>One of the simplest is <code>taskset</code>.</p>
<p>To check the CPU affinity of a running process, use:</p>
<pre><code><code>taskset -cp 1234</code></code></pre><p>Here, <code>1234</code> represents the process ID.</p>
<p>The command displays the CPU cores on which the process is allowed to execute.</p>
<p>You can also start a process with a specific CPU affinity.</p>
<p>For example:</p>
<pre><code><code>taskset -c 0-3 ./application</code></code></pre><p>This launches the application with access restricted to CPU cores 0 through 3.</p>
<p>Another useful command is:</p>
<pre><code><code>lscpu</code></code></pre><p>It provides information about the processor architecture, including CPU counts, sockets, cores, threads and NUMA nodes.</p>
<p>To inspect the CPU topology in more detail:</p>
<pre><code><code>lscpu -e</code></code></pre><p>This helps administrators understand how logical CPUs relate to physical cores and NUMA nodes.</p>
<p>These commands are useful when investigating unexpected performance differences or checking whether an application is running on its intended CPU resources.</p>
<h2>Where Does Slurm Fit Into CPU Scheduling?</h2><p>In an HPC cluster, Linux does not manage application placement in isolation.</p>
<p>A workload manager such as Slurm also plays an important role.</p>
<p>Slurm allocates computing resources to submitted jobs according to cluster configuration, available resources and scheduling policies.</p>
<p>For example, a user might submit a job requesting 16 CPU cores:</p>
<pre><code><code>#SBATCH --job-name=simulation
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16</code></code></pre><p>This requests one task with 16 CPUs on a single compute node.</p>
<p>However, requesting 16 CPUs does not automatically explain exactly where the application&#8217;s threads will execute.</p>
<p>That is where CPU binding becomes important.</p>
<p>Slurm provides CPU binding options that help control how tasks are assigned to CPU resources.</p>
<p>For example:</p>
<pre><code><code>srun --cpu-bind=cores ./application</code></code></pre><p>This requests CPU binding at the core level when launching the application through Slurm.</p>
<p>The actual placement depends on Slurm configuration, available resources and the job&#8217;s allocation.</p>
<p>It is important to understand the distinction here.</p>
<p>Slurm decides which resources a job receives, while the Linux kernel scheduler manages the execution of processes and threads within the resources available to them.</p>
<p>These two mechanisms work together to provide controlled resource allocation in an HPC cluster.</p>
<h2>What Happens When CPU Affinity Is Poorly Configured?</h2><p>CPU affinity is useful, but incorrect configuration can create problems.</p>
<p>Imagine a parallel application requesting 32 CPU cores but being restricted to only 8 cores through an incorrectly configured affinity mask.</p>
<p>The application may still start successfully, but its threads will compete for a smaller number of CPU resources than expected.</p>
<p>This can increase execution time and reduce overall performance.</p>
<p>Another example is restricting an application to CPU cores located on one NUMA node while its memory allocation is spread across multiple nodes.</p>
<p>This can introduce unnecessary remote memory access.</p>
<p>There is also the risk of overbinding, where multiple demanding threads are unnecessarily restricted to the same CPU cores.</p>
<p>The result can be reduced parallel efficiency rather than improved performance.</p>
<p>This is why CPU affinity should be configured with an understanding of the processor topology, application behaviour and workload requirements.</p>
<h2>A Practical Way to Think About It</h2><p>Consider two HPC compute nodes with identical processors and memory capacity.</p>
<p>Both run the same scientific simulation using 32 CPU threads.</p>
<p>On the first node, threads are placed sensibly across available CPU cores, with consideration for processor topology and memory locality.</p>
<p>On the second node, threads are allowed to move unpredictably across eligible cores, and memory placement is not considered.</p>
<p>Both systems have the same hardware and are running the same application.</p>
<p>Yet their execution times may differ.</p>
<p>This illustrates an important principle in HPC: hardware specifications alone do not determine application performance. How computing resources are allocated and used also matters.</p>
<p>Of course, CPU affinity is only one part of the picture. Application design, memory bandwidth, NUMA behaviour, storage performance and interconnect communication can all influence the final result.</p>
<h2>Final Thoughts</h2><p>Linux CPU scheduling and process affinity are fundamental concepts for anyone working with HPC systems.</p>
<p>CPU scheduling determines how available processing resources are shared between runnable tasks, while CPU affinity helps control where individual processes and threads are allowed to execute.</p>
<p>In HPC environments, these concepts become particularly important because large parallel applications can be sensitive to processor topology, cache locality and memory access patterns.</p>
<p>Understanding how Linux schedules processes, how CPU affinity works and how Slurm manages CPU allocation provides a stronger foundation for investigating performance issues and operating efficient computing clusters.</p>
<p>The next time an HPC application runs slower than expected, it is worth looking beyond the number of allocated CPU cores.</p>
<p>Sometimes, the more important question is not how many cores the application received, but where its processes and threads are actually running.</p>