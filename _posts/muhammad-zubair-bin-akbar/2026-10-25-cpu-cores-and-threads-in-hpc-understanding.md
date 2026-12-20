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
date: '2026-10-25 16:12:14'
layout: post
original_url: https://hpcpulse.substack.com/p/cpu-cores-and-threads-in-hpc-understanding
slug: cpu-cores-and-threads-in-hpc-understanding-what-your-job-actually-uses
title: CPU, Cores and Threads in HPC- Understanding What Your Job Actually Uses
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!JIGQ!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F213c7c5b-a696-4760-a27a-07a0221335ff_5824x3264.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="816" src="https://substackcdn.com/image/fetch/$s_!JIGQ!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F213c7c5b-a696-4760-a27a-07a0221335ff_5824x3264.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>When you submit a job to an HPC cluster, you might request 4 CPUs, 8 CPUs, or perhaps an entire compute node.</p>
<p>But what does that actually mean?</p>
<p>Does one CPU mean one physical processor? Does one core mean one CPU? And where do threads fit into the picture?</p>
<p>Understanding these terms makes it much easier to understand how Slurm allocates resources and how your application uses them.</p>
<h2>1. What is a CPU?</h2><p>A CPU is the processor that executes instructions. In an HPC compute node, you might find one or two physical processor packages installed in the server.</p>
<p>For example, a server could have two Intel Xeon processors or two AMD EPYC processors.</p>
<p>Each physical processor contains multiple cores. These cores allow the processor to execute several tasks in parallel.</p>
<p>Think of the physical processor as a building and the cores as individual workers inside it.</p>
<h2>2. What is a core?</h2><p>A core is an independent processing unit within a physical processor.</p>
<p>Imagine a compute node with two processors, each containing 32 physical cores.</p>
<p>The total number of physical cores is:</p>
<p>2 processors &#215; 32 cores = 64 physical cores.</p>
<p>This gives the node 64 physical cores available to execute workloads.</p>
<p>More cores can help applications run faster when they can divide their work into parallel tasks. However, adding cores does not automatically make every application faster.</p>
<p>Some applications are limited by memory bandwidth, storage performance, communication overhead, or work that cannot be parallelised.</p>
<h2>3. What is a thread?</h2><p>The word thread can mean two different things in HPC.</p>
<p>The first is a hardware thread. Modern Intel and AMD processors can support simultaneous multithreading, allowing one physical core to expose multiple logical CPUs to the operating system.</p>
<p>Intel calls its implementation Hyper Threading. AMD commonly refers to its implementation as SMT.</p>
<p>For example, if a server has 64 physical cores and each core supports two hardware threads, Linux may report 128 logical CPUs.</p>
<p>These are not 128 physical cores. They are 128 hardware execution contexts sharing 64 physical cores.</p>
<p>The second meaning is a software thread. An application can create multiple software threads to divide its work. These threads are scheduled onto the available hardware threads by the operating system.</p>
<p>The distinction matters because requesting more CPUs does not necessarily mean your application will create more software threads. Your application must be designed or configured to use them.</p>
<h2>4. How does this work on Intel and AMD systems?</h2><p>Both Intel Xeon and AMD EPYC processors follow the same basic concepts, although their architectures and features vary by processor generation and model.</p>
<p>Imagine an Intel based server with two Xeon processors. Each processor has 32 physical cores, giving the server 64 physical cores in total.</p>
<p>Now imagine an AMD based server with two EPYC processors. Each processor has 48 physical cores, giving the server 96 physical cores in total.</p>
<p>If both systems support two hardware threads per core, Linux could report 128 logical CPUs on the Intel server and 192 on the AMD server.</p>
<p>These are illustrative examples, not specifications for particular processor models.</p>
<p>Notice that the number of logical CPUs is higher than the number of physical cores. This is because Intel Hyper Threading and AMD SMT allow each physical core to expose two hardware threads to the operating system.</p>
<p>However, more logical CPUs do not automatically mean better HPC performance. The actual results depend on the application, memory bandwidth, processor architecture, and how efficiently the workload uses available resources.</p>
<p>That is why HPC administrators need to understand both the hardware and the workload before deciding how resources should be allocated.</p>
<h2>5. What does this mean for an HPC job?</h2><p>Suppose you submit a simple Slurm job requesting four CPUs.</p>
<p>Your job script might look like this:</p>
<pre><code><code>#!/bin/bash
#SBATCH --job-name=cpu-test
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --time=00:05:00

echo "Running on $(hostname)"
echo "Allocated CPUs: $SLURM_CPUS_PER_TASK"

sleep 60</code></code></pre><p>Submit it using:</p>
<pre><code><code>sbatch cpu-test.sh</code></code></pre><p>Here is what the important settings mean.</p>
<p><code>--ntasks=1</code> requests one task, which is commonly one process.</p>
<p><code>--cpus-per-task=4</code> requests four CPUs for that task.</p>
<p>This is useful for an application that uses one process with multiple software threads, such as an appropriately configured OpenMP application.</p>
<p>However, the script above only runs <code>sleep</code>. It does not create four computational threads or perform parallel calculations. It simply demonstrates the resource request.</p>
<p>Slurm allocates resources according to the cluster configuration and scheduling policy. Whether those CPUs correspond to distinct physical cores or hardware threads depends on the node configuration, Slurm settings, and allocation policy.</p>
<h2>6. How can you check the actual hardware?</h2><p>On a Linux compute node, run:</p>
<pre><code><code>lscpu</code></code></pre><p>Look for these fields:</p>
<pre><code><code>CPU(s):
Thread(s) per core:
Core(s) per socket:
Socket(s):</code></code></pre><p>For example:</p>
<pre><code><code>CPU(s):                 128
Thread(s) per core:       2
Core(s) per socket:      32
Socket(s):                2</code></code></pre><p>This indicates 128 logical CPUs, two hardware threads per core, 32 cores per processor package, and two processor packages.</p>
<p>To see how Linux maps logical CPUs to physical cores, use:</p>
<pre><code><code>lscpu -e</code></code></pre><p>You can also inspect the resources Slurm recognises with:</p>
<pre><code><code>scontrol show node compute01</code></code></pre><p>Compare the operating system view with Slurm&#8217;s view. They should make sense together, although Slurm may intentionally allocate only part of the available hardware.</p>
<h2>The key takeaway</h2><p>A physical processor contains cores. A core can expose one or more hardware threads. Applications can create software threads that execute on those hardware resources.</p>
<p>When working with HPC, remember that the number of logical CPUs is not necessarily the number of physical cores, and the number of CPUs requested from Slurm is not necessarily the number of software threads your application will use.</p>
<p>Understanding that difference is one of the first steps towards understanding how HPC jobs actually run.</p>