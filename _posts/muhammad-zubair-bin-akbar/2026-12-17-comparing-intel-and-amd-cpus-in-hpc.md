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
date: '2026-12-17 16:42:52'
layout: post
original_url: https://hpcpulse.substack.com/p/comparing-intel-and-amd-cpus-in-hpc
slug: comparing-intel-and-amd-cpus-in-hpc-how-to-benchmark-analyse-and-understand-performance
title: Comparing Intel and AMD CPUs in HPC- How to Benchmark, Analyse and Understand
  Performance
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!p_mo!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc3076446-054d-4cea-abde-a2f43aafd5dc_1920x1282.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="972" src="https://substackcdn.com/image/fetch/$s_!p_mo!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc3076446-054d-4cea-abde-a2f43aafd5dc_1920x1282.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<h2>Introduction</h2><p><a href="https://hpcpulse.substack.com/p/intel-vs-amd-in-hpc-how-cpu-architecture?r=917arj">In my previous article, </a><em><a href="https://hpcpulse.substack.com/p/intel-vs-amd-in-hpc-how-cpu-architecture?r=917arj">Intel vs AMD in HPC: How CPU Architecture Influences Performance</a></em>, we explored the architectural differences between Intel Xeon and AMD EPYC processors and discussed why they matter in High Performance Computing.</p>
<p>But understanding CPU architecture is only part of the picture. What happens when we run the same application on both processors?</p>
<p>Imagine an HPC compute node running Intel Xeon completes a scientific application in 55 minutes, while an AMD EPYC node finishes it in 40 minutes.</p>
<p>Does this mean AMD is faster?</p>
<p>Not necessarily.</p>
<p>The difference could be related to CPU utilisation, memory bandwidth, NUMA placement, processor frequency or how efficiently the application uses available resources.</p>
<p>Simply comparing execution times tells us which system finished first. It does not explain why.</p>
<p>In this article, we will explore how to benchmark the same workload on different CPU architectures, what to measure and how to interpret the results.</p>
<p><strong>A quick note about the tools:</strong> The commands and utilities mentioned here are practical starting points, not an exhaustive list. Many other profiling and benchmarking tools are available, and some may be more suitable depending on the processor, application and use case. The important thing is understanding what we are measuring and how to interpret it.</p>
<h2>1. Start with a fair comparison</h2><p>Before collecting performance measurements, we need a controlled environment.</p>
<p>Imagine two compute nodes:</p>
<div class="datawrapper-wrap outer" id="datawrapper-iframe"></div>
<p>These specifications are illustrative.</p>
<p>We want to run the same application on both systems, but there is an important consideration.</p>
<p>If we allocate 96 cores on AMD and only 64 on Intel, we are not making an equal comparison.</p>
<p>I would approach this in two stages:</p>
<ul><li><p><strong>Equal core comparison:</strong> Allocate 32 physical cores on each system to investigate architectural performance with equivalent CPU resources.</p>
</li><li><p><strong>Full node comparison:</strong> Use all available physical cores to understand the overall performance delivered by each server.</p>
</li></ul><p>Both comparisons are useful, but they answer different questions.</p>
<p>We should also keep the application version, input data, compiler settings, MPI configuration and software environment consistent wherever possible.</p>
<p>Finally, repeat each benchmark several times and compare median execution times to reduce the influence of temporary system variations.</p>
<h2>2. Check CPU utilisation</h2><p>The first question is straightforward:</p>
<p><strong>Is the application actually using all the CPU resources allocated to it?</strong></p>
<p>Suppose we allocate 32 CPU cores, but the application effectively uses only eight.</p>
<p>The additional cores available on the AMD node might provide little benefit if the application cannot use them.</p>
<h3>How do we investigate?</h3><p>For a running application, use:</p>
<pre><code><code>top -H -p &lt;PID&gt;</code></code></pre><p>This displays individual threads and their CPU utilisation.</p>
<p>Another useful command is:</p>
<pre><code><code>pidstat -t -u -p &lt;PID&gt; 1</code></code></pre><p>For Slurm jobs, we can examine resource usage:</p>
<pre><code><code>sstat -j &lt;JOB_ID&gt; --format=JobID,AveCPU,MaxRSS</code></code></pre><p>After completion:</p>
<pre><code><code>sacct -j &lt;JOB_ID&gt; \
  --format=JobID,Elapsed,TotalCPU,AllocCPUS,State</code></code></pre><p>We can also calculate approximate CPU efficiency:</p>
<p><strong>CPU Efficiency = (Total CPU Time / (Elapsed Time &#215; Allocated CPUs)) &#215; 100</strong></p>
<p>For example, if a job uses 14,400 CPU seconds, runs for 600 seconds and has 32 allocated CPUs:</p>
<p>14,400 / (600 &#215; 32) &#215; 100 = 75%.</p>
<p>This gives us an approximate average CPU utilisation across the allocation.</p>
<h3>What should we look for?</h3><p>Are all allocated cores being used? Are some threads doing significantly more work than others? Does performance improve when additional cores are allocated?</p>
<p>If both systems show similar CPU utilisation but different execution times, we need to investigate other factors.</p>
<h2>3. Check memory bandwidth</h2><p>A CPU does not spend all its time performing calculations. Sometimes it is waiting for data from system memory.</p>
<p>This is particularly important for memory intensive HPC applications.</p>
<p>Consider an application repeatedly processing large arrays. Even if the processor has plenty of computational capacity, insufficient memory bandwidth can limit how quickly it receives data.</p>
<p>This is known as a memory bound workload.</p>
<h3>How do we measure it?</h3><p>One popular tool is the <strong>STREAM benchmark</strong>, which measures sustainable memory bandwidth through four operations: Copy, Scale, Add and Triad.</p>
<p>However, STREAM measures the memory subsystem under its own benchmark conditions. It does not automatically tell us the actual bandwidth consumed by our application.</p>
<p>For application level investigation, tools such as <code>perf</code>, Intel PCM, AMD uProf and LIKWID can help, depending on hardware support.</p>
<p>For example:</p>
<pre><code><code>perf stat -d -p &lt;PID&gt;</code></code></pre><p>This provides hardware performance statistics, including cache related information. Detailed DRAM bandwidth measurements require appropriate memory controller performance counters.</p>
<h3>What should we look for?</h3><ul><li><p>What memory bandwidth does each system achieve?</p>
</li><li><p>Is the application memory bound or compute bound?</p>
</li><li><p>Does bandwidth increase as more cores are used?</p>
</li><li><p>Does performance stop improving when memory bandwidth becomes saturated?</p>
</li></ul><p>If AMD delivers higher memory bandwidth and the application is memory bound, this could help explain its better performance.</p>
<p>However, higher theoretical bandwidth does not automatically mean better application performance.</p>
<h2>4. Investigate NUMA placement</h2><p>NUMA stands for Non Uniform Memory Access.</p>
<p>In a typical multi socket server, each processor has its own directly attached memory. Accessing local memory is generally faster than accessing memory attached to another processor.</p>
<p>This means CPU placement and memory placement can influence application performance.</p>
<p>For example, a process running on CPU cores associated with NUMA node 0 might access a significant amount of memory attached to NUMA node 1. This can introduce additional memory access latency.</p>
<h3>How do we investigate?</h3><p>Start with:</p>
<pre><code><code>lscpu
numactl --hardware</code></code></pre><p>These commands show CPU topology, NUMA nodes, available memory and NUMA distances.</p>
<p>To examine memory allocation for a running process:</p>
<pre><code><code>numastat -p &lt;PID&gt;</code></code></pre><p>We can also investigate CPU binding through Slurm:</p>
<pre><code><code>srun --cpu-bind=verbose ./application</code></code></pre><h3>What should we look for?</h3><p>Are CPU threads and memory allocations placed efficiently? Are there excessive remote memory accesses? Does changing CPU and memory binding improve performance?</p>
<p>Sometimes the performance problem is not the processor itself, but how the application uses the hardware.</p>
<h2>5. Check CPU frequency and instruction support</h2><p>Two processors might have similar core counts but different operating frequencies, cache configurations and instruction capabilities.</p>
<p>A processor&#8217;s advertised maximum frequency does not necessarily represent the frequency it maintains during a real HPC workload.</p>
<p>Actual frequency depends on active cores, power limits, thermal conditions and BIOS configuration.</p>
<p>On supported systems, <code>turbostat</code> can help monitor CPU frequency:</p>
<pre><code><code>sudo turbostat</code></code></pre><p>We should observe frequency under the actual workload rather than relying only on advertised specifications.</p>
<p>Another important consideration is instruction support.</p>
<p>Modern processors support instruction extensions such as AVX2, AVX-512 and FMA, which can accelerate certain numerical and scientific workloads.</p>
<p>However, the application or its libraries must actually use these instructions.</p>
<h3>What should we look for?</h3><ul><li><p>What frequency does each processor maintain under load?</p>
</li><li><p>Does the application use vector instructions?</p>
</li><li><p>Are compiler optimisations appropriate?</p>
</li><li><p>Are mathematical libraries optimised for the processor?</p>
</li><li><p>Are both systems using comparable software configurations?</p>
</li></ul><p>A higher advertised clock speed or additional instruction support does not automatically guarantee better performance.</p>
<h2>6. Understand the application and its scalability</h2><p>This is arguably the most important investigation.</p>
<p>Not every HPC application uses CPU resources in the same way.</p>
<p><strong>Single threaded applications</strong> primarily use one CPU thread. Giving them 32 or 64 cores might make very little difference. Single core performance and frequency can be particularly important.</p>
<p><strong>Multi threaded applications</strong> use multiple CPU threads, often through OpenMP.</p>
<p>For example:</p>
<pre><code><code>export OMP_NUM_THREADS=32
./application</code></code></pre><p>We should investigate whether increasing the number of threads from 8 to 16 or 32 actually reduces execution time.</p>
<p><strong>MPI based applications</strong> distribute work across multiple processes, potentially across multiple nodes.</p>
<p>Their performance depends on CPU performance, memory access, MPI communication and network infrastructure.</p>
<p>An application might scale well from one to four nodes but show very little improvement when moving from four to eight.</p>
<p>This indicates that additional resources are not necessarily translating into better performance.</p>
<p>The important questions are:</p>
<ul><li><p>Is the application single threaded, OpenMP or MPI based?</p>
</li><li><p>Does it scale efficiently as more cores become available?</p>
</li><li><p>Does communication become a bottleneck?</p>
</li><li><p>Does it benefit from additional CPU resources?</p>
</li></ul><p>Understanding application behaviour is essential before deciding which processor is better suited to the workload.</p>
<h2>7. Bring the results together</h2><p>Imagine we run the same application using 32 physical cores on both systems.</p>
<p>The following numbers are hypothetical:</p>
<div class="datawrapper-wrap outer" id="datawrapper-iframe"></div>
<p>AMD completes the workload 15 minutes faster, approximately 27% less execution time.</p>
<p>Both processors show similar CPU utilisation, suggesting that they are using their allocated resources effectively.</p>
<p>AMD also demonstrates higher memory bandwidth and operating frequency.</p>
<p>These differences could help explain the performance gap, but we should not immediately conclude that memory bandwidth is responsible.</p>
<p>We need to establish whether the application is memory bound, benefits from higher frequency or takes advantage of different instruction capabilities.</p>
<p>A good benchmark should help us explain the result, not simply report it.</p>
<h2>Final thoughts</h2><p>Comparing Intel and AMD processors in HPC is about much more than looking at core counts, clock speeds or theoretical memory bandwidth.</p>
<p>An application might not use all available cores. A system might offer higher memory bandwidth that a particular workload cannot benefit from. Even powerful processors can deliver disappointing results because of inefficient NUMA placement or poor application scalability.</p>
<p>There is no universally faster processor for every HPC workload.</p>
<p>A compute intensive application might benefit from stronger per core performance. A memory intensive application might benefit from higher sustainable memory bandwidth. A highly parallel application might benefit from additional physical cores, while an MPI heavy application might be more sensitive to communication performance and network topology.</p>
<p>The objective is not to prove that Intel is better than AMD, or vice versa.</p>
<p>It is to understand which architecture performs better for a particular workload and, more importantly, why.</p>
<p><strong>In HPC, good performance engineering starts with asking the right questions, collecting the right measurements and understanding what the results actually tell us.</strong></p>