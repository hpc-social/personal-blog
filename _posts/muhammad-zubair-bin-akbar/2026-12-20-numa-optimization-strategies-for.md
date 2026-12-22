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
date: '2026-12-20 15:32:55'
layout: post
original_url: https://hpcpulse.substack.com/p/numa-optimization-strategies-for
slug: numa-optimization-strategies-for-memory-intensive-hpc-workloads
title: NUMA Optimization Strategies for Memory Intensive HPC Workloads
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!Ku19!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbb0dc761-bc4c-43d7-aa13-7220c39440bb_2000x1324.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="964" src="https://substackcdn.com/image/fetch/$s_!Ku19!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbb0dc761-bc4c-43d7-aa13-7220c39440bb_2000x1324.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>Modern HPC servers are designed to deliver enormous computational performance. They contain multiple CPU sockets, hundreds of processing cores, large memory capacities and increasingly sophisticated memory architectures.</p>
<p>But having more CPU cores and more memory does not automatically mean an application will use those resources efficiently.</p>
<p>One of the factors that can significantly influence performance in multi socket systems is something that is often overlooked: <strong>memory locality</strong>.</p>
<p>An application might have access to hundreds of CPU cores and several terabytes of RAM, yet still experience performance degradation because its processes are accessing memory located far from the CPUs executing them.</p>
<p>This is where Non Uniform Memory Access, commonly known as NUMA, becomes important.</p>
<p>Understanding NUMA is not just useful for Linux system administrators. It is an essential part of HPC infrastructure engineering, particularly when managing memory intensive applications, MPI workloads and large scale scientific computing environments.</p>
<p>Let&#8217;s explore how NUMA works, why it matters and how HPC engineers can investigate and optimise memory placement on Linux systems.</p>
<h2>1. Understanding NUMA Architecture</h2><p>To understand NUMA, it helps to look at how modern multi socket servers are designed.</p>
<p>Older computer architectures generally presented processors with a relatively uniform view of system memory. As server processors evolved, manufacturers introduced systems containing multiple CPU sockets, each with its own integrated memory controllers and locally attached memory.</p>
<p>In a NUMA architecture, memory access time depends partly on where the memory is physically located relative to the CPU requesting it.</p>
<p>Each CPU socket typically has access to its own local memory. It can also access memory connected to another CPU socket through the processor interconnect.</p>
<p>This creates two important concepts:</p>
<p><strong>Local memory access:</strong> A CPU accesses memory attached to its own NUMA node.</p>
<p><strong>Remote memory access:</strong> A CPU accesses memory attached to another NUMA node.</p>
<p>Local memory access generally offers lower latency and avoids some of the additional inter socket communication involved in remote access.</p>
<p>Remote memory is not necessarily slow or unusable. Modern processors are designed to support it efficiently. However, excessive remote memory access can introduce additional latency and interconnect traffic, potentially affecting application performance.</p>
<p>Think of a server with two CPU sockets.</p>
<p>Each processor has its own nearby memory. When a process running on CPU socket 0 accesses memory attached to socket 0, the request can be handled locally.</p>
<p>When that same process accesses memory attached to socket 1, the request must travel across the processor interconnect.</p>
<p>The application still receives its data, but the access path is different.</p>
<p>This is the fundamental idea behind NUMA.</p>
<h2>2. What Is a NUMA Node?</h2><p>A NUMA node represents a group of processors and memory resources that have relatively similar memory access characteristics.</p>
<p>In a typical two socket server, the operating system may expose two NUMA nodes, although the actual topology depends on the processor architecture and BIOS configuration.</p>
<p>Larger systems can expose multiple NUMA nodes per socket.</p>
<p>For example, consider a hypothetical HPC server with two CPU sockets. Each socket provides 32 physical CPU cores and has 256 GB of locally attached RAM.</p>
<p>The operating system might expose the following topology:</p>
<ul><li><p>NUMA Node 0: CPU cores 0&#8211;31 and 256 GB memory.</p>
</li><li><p>NUMA Node 1: CPU cores 32&#8211;63 and 256 GB memory.</p>
</li></ul><p>The total system resources are 64 CPU cores and 512 GB of RAM.</p>
<p>However, these resources are not all equally close to every CPU.</p>
<p>This distinction becomes important when applications are launched across multiple CPU sockets.</p>
<p>A process executing on NUMA Node 0 might allocate memory on Node 1, depending on memory policies, available resources and application behaviour.</p>
<p>If this happens frequently, the application may generate substantial remote memory traffic.</p>
<p>It is important to remember that this is a simplified example. Real server topologies can contain multiple NUMA domains per socket, shared caches and different interconnect arrangements.</p>
<h2>3. Why NUMA Matters in HPC Workloads</h2><p>NUMA becomes particularly important in HPC because many scientific applications are sensitive to memory bandwidth, latency and data movement.</p>
<p>Consider applications involving computational fluid dynamics, weather modelling, molecular dynamics or large scale numerical simulations.</p>
<p>These applications frequently process large datasets and perform repeated memory operations.</p>
<p>Even when CPU utilisation appears healthy, an application may not be achieving the expected performance.</p>
<p>One possible reason is inefficient memory placement.</p>
<p>There are several ways this can happen.</p>
<p><strong>Remote memory access</strong></p>
<p>A process running on one NUMA node accesses memory allocated on another node. Repeated remote accesses can increase memory latency and consume interconnect bandwidth.</p>
<p><strong>Poor CPU placement</strong></p>
<p>An application launches multiple threads or processes without appropriate CPU affinity. Threads may move between CPU cores, potentially disrupting cache locality and memory locality.</p>
<p><strong>Unbalanced memory allocation</strong></p>
<p>One NUMA node may experience substantial memory pressure while another still has available memory. This can lead to less efficient placement and resource utilisation.</p>
<p><strong>Inefficient MPI process placement</strong></p>
<p>Distributed applications often use multiple MPI ranks across CPU sockets. If process placement and memory allocation are not aligned, ranks may access remote memory more frequently than necessary.</p>
<p>These problems do not always indicate a hardware fault or a misconfigured server. Sometimes the underlying issue is simply how the application is placed on the available hardware.</p>
<h2>4. Understanding CPU Affinity and Memory Binding</h2><p>Two important concepts in NUMA optimisation are CPU affinity and memory binding.</p>
<p>They are related, but they solve different problems.</p>
<p>CPU affinity controls where a process or thread is allowed to execute.</p>
<p>Memory binding controls which NUMA nodes are allowed to supply memory for a process.</p>
<p>For example, imagine an application running on CPU cores belonging to NUMA Node 0.</p>
<p>If its memory is allocated primarily on Node 1, the application may generate unnecessary remote memory traffic.</p>
<p>A better placement strategy is to align CPU execution and memory allocation where the workload benefits from it.</p>
<p>This is particularly relevant when running multi threaded scientific applications or MPI workloads across multiple sockets.</p>
<p>However, restricting a process to one NUMA node is not automatically the best solution. Large applications may benefit from distributing both CPU execution and memory allocation across several nodes.</p>
<p>The objective is to make placement consistent with the application&#8217;s memory access patterns and resource requirements.</p>
<h2>5. Investigating NUMA Topology on Linux</h2><p>Before making any optimisation changes, an HPC administrator should understand the actual NUMA topology of the server.</p>
<p>Linux provides several useful tools for this.</p>
<p><strong>First, inspect the CPU topology:</strong></p>
<pre><code><code>lscpu</code></code></pre><p>Look for information such as:</p>
<ul><li><p>CPU(s)</p>
</li><li><p>Socket(s)</p>
</li><li><p>Core(s) per socket</p>
</li><li><p>Thread(s) per core</p>
</li><li><p>NUMA node(s)</p>
</li><li><p>NUMA node CPU assignments</p>
</li></ul><p>For more detailed information:</p>
<pre><code><code>lscpu -e</code></code></pre><p>This displays CPU topology in a more granular format, helping administrators understand which logical CPUs belong to each socket and NUMA node.</p>
<p><strong>Next, inspect the NUMA memory layout:</strong></p>
<pre><code><code>numactl --hardware</code></code></pre><p>This command displays the available NUMA nodes, their CPU assignments, memory capacity and distance information.</p>
<p>An illustrative output might look like this:</p>
<pre><code><code>available: 2 nodes (0-1)

node 0 cpus: 0-31
node 0 size: 262144 MB
node 0 free: 180000 MB

node 1 cpus: 32-63
node 1 size: 262144 MB
node 1 free: 175000 MB

node distances:
node   0   1
  0:  10  20
  1:  20  10</code></code></pre><p>These are illustrative values rather than measurements from a particular server.</p>
<p>The distance matrix represents relative memory access costs. It is not a direct measurement of latency in nanoseconds.</p>
<p>The important observation is that each node has a lower distance to its own local memory than to the other node.</p>
<p>This provides a useful starting point for understanding the hardware topology.</p>
<h2>6. Monitoring NUMA Memory Distribution</h2><p>Understanding the topology is only the first step.</p>
<p>An administrator also needs to investigate how applications are actually using memory across the NUMA nodes.</p>
<p>One particularly useful command is:</p>
<pre><code><code>numastat</code></code></pre><p>It provides information about memory allocation and distribution across NUMA nodes.</p>
<p>For example:</p>
<pre><code><code>numastat</code></code></pre><p>You can also inspect NUMA statistics for a specific process:</p>
<pre><code><code>numastat -p PID</code></code></pre><p>Replace <code>PID</code> with the process ID you want to investigate.</p>
<p>This can help identify whether memory allocation is concentrated on particular NUMA nodes.</p>
<p>Another useful source of information is:</p>
<pre><code><code>cat /proc/PID/numa_maps</code></code></pre><p>This provides detailed information about the memory mappings of a process and their distribution across NUMA nodes.</p>
<p>For ongoing investigation, administrators can compare these outputs before and during workload execution.</p>
<p>The aim is not simply to achieve equal memory usage across every node. The aim is to understand whether the memory distribution makes sense for the application&#8217;s CPU placement and access patterns.</p>
<h2>7. Practical NUMA Optimisation Using numactl</h2><p>Linux provides the <code>numactl</code> utility for controlling NUMA related process placement and memory policies.</p>
<p>Let&#8217;s look at a few practical examples.</p>
<p><strong>Example 1: Run a process on a specific NUMA node</strong></p>
<pre><code><code>numactl --cpunodebind=0 --membind=0 ./application</code></code></pre><p>This instructs the process to:</p>
<ul><li><p>Use CPUs associated with NUMA Node 0.</p>
</li><li><p>Allocate memory from NUMA Node 0.</p>
</li></ul><p>This is useful when testing workloads that are expected to operate primarily within one NUMA domain.</p>
<p><strong>Example 2: Bind execution to a particular NUMA node while allowing memory allocation across nodes</strong></p>
<pre><code><code>numactl --cpunodebind=0 --interleave=all ./application</code></code></pre><p>This binds CPU execution to Node 0 while distributing memory allocation across the available NUMA nodes.</p>
<p>This can be useful for specific memory intensive workloads, but it does not automatically improve performance. Interleaving can increase remote memory access for applications that would otherwise benefit from local allocation.</p>
<p><strong>Example 3: Allow memory allocation across selected nodes</strong></p>
<pre><code><code>numactl --membind=0,1 ./application</code></code></pre><p>This permits memory allocation from the selected NUMA nodes, subject to the specified memory policy and available resources.</p>
<p>These examples demonstrate how administrators can influence placement without modifying the application itself.</p>
<p>However, NUMA policies should always be tested against the actual workload. A policy that benefits one application may reduce performance for another.</p>
<h2>8. NUMA Optimisation in Slurm Clusters</h2><p>NUMA optimisation becomes even more interesting in a production HPC environment managed by Slurm.</p>
<p>In a cluster, applications are not usually launched manually on compute nodes. Slurm allocates resources and starts workloads according to configured scheduling policies.</p>
<p>This means NUMA aware placement needs to be considered alongside Slurm&#8217;s CPU allocation and task affinity mechanisms.</p>
<p>Slurm provides several configuration options for CPU binding and resource management.</p>
<p>For example, an administrator might investigate:</p>
<pre><code><code>SelectType=select/cons_tres
SelectTypeParameters=CR_Core
TaskPlugin=task/cgroup,task/affinity</code></code></pre><p>These are example configuration settings, not a complete recommended configuration for every cluster.</p>
<p>The relevant behaviour depends on the Slurm version, node topology, consumable resource configuration and site policies.</p>
<p>A job submission can also request CPU binding:</p>
<pre><code><code>srun --cpu-bind=cores ./application</code></code></pre><p>For a more explicit NUMA aware experiment, an administrator can use:</p>
<pre><code><code>srun --cpu-bind=verbose,numa ./application</code></code></pre><p>The exact supported binding options should be checked against the installed Slurm version.</p>
<p>For MPI applications, process distribution, CPU binding and memory placement should be considered together.</p>
<p>A well designed Slurm configuration helps ensure that applications receive the resources requested by users while maintaining sensible placement across the compute node.</p>
<p>One important point: Slurm CPU binding does not, by itself, guarantee that every memory allocation is local. Memory policy and application behaviour still matter.</p>
<h2>9. Common NUMA Optimisation Mistakes</h2><p>NUMA tuning is not simply about forcing every application to use local memory.</p>
<p>There are several mistakes worth avoiding.</p>
<p><strong>Assuming local memory is always the only solution</strong></p>
<p>Some applications benefit from spreading memory allocations across multiple NUMA nodes, particularly when their memory bandwidth requirements exceed the capacity of one node.</p>
<p><strong>Ignoring application behaviour</strong></p>
<p>A workload with many independent MPI ranks may require a different placement strategy from a single multi threaded application.</p>
<p><strong>Over restricting CPU resources</strong></p>
<p>Binding a workload to too few CPU cores or one NUMA node can create CPU and memory bandwidth bottlenecks.</p>
<p><strong>Changing BIOS settings without measurements</strong></p>
<p>Modern server platforms expose several memory and NUMA related configuration options. Changing these without understanding the workload can introduce unexpected behaviour.</p>
<p><strong>Optimising based only on CPU utilisation</strong></p>
<p>A server can show high CPU utilisation while an application still suffers from poor memory locality, bandwidth limitations or remote memory access.</p>
<p>Good NUMA optimisation requires measurement, controlled testing and comparison.</p>
<h2>10. A Practical NUMA Performance Investigation</h2><p>Imagine a scientific application running on a dual socket HPC compute node.</p>
<p>The application uses multiple CPU cores, but its execution time is higher than expected.</p>
<p>CPU utilisation looks reasonable, and there are no obvious hardware errors.</p>
<p>Rather than immediately increasing the number of allocated CPU cores, an administrator could investigate the following:</p>
<p>First, inspect the system topology using <code>lscpu</code> and <code>numactl --hardware</code>.</p>
<p>Next, examine the application&#8217;s memory distribution using <code>numastat -p PID</code> and <code>/proc/PID/numa_maps</code>.</p>
<p>Then investigate CPU placement and process affinity.</p>
<p>If the application is running across multiple NUMA nodes, determine whether memory placement is consistent with the execution pattern.</p>
<p>Finally, run controlled benchmarks using different CPU and memory binding policies.</p>
<p>Compare:</p>
<ul><li><p>Total application execution time.</p>
</li><li><p>Memory bandwidth.</p>
</li><li><p>CPU utilisation.</p>
</li><li><p>NUMA memory distribution.</p>
</li><li><p>Remote memory access behaviour, where suitable hardware counters are available.</p>
</li></ul><p>For a more complete investigation, tools such as <code>perf</code> and processor specific performance monitoring utilities can provide additional insight into memory access behaviour.</p>
<p>The key is to change one variable at a time and compare the results under consistent conditions.</p>
<p>This turns NUMA optimisation from guesswork into a measurable engineering process.</p>
<h2>11. What HPC Administrators Should Remember</h2><p>NUMA is an important part of modern server architecture, particularly in multi socket systems where applications compete for CPU, memory and interconnect resources.</p>
<p>For HPC engineers, understanding NUMA means looking beyond the number of available CPU cores and the total amount of installed RAM.</p>
<p>It means understanding where memory resides, how processes are placed and how applications interact with the underlying hardware.</p>
<p>Tools such as <code>lscpu</code>, <code>numactl</code> and <code>numastat</code> provide a practical starting point for investigating these behaviours.</p>
<p>In production clusters, NUMA optimisation should be approached carefully. Hardware topology, application characteristics, MPI placement and workload scheduling all influence the final result.</p>
<p>The objective is not to apply the same binding policy everywhere. It is to understand the workload and choose a placement strategy that makes efficient use of the hardware.</p>
<p>Ultimately, a high performance computing system is not just about having powerful processors. It is about ensuring that processors, memory and communication resources work together efficiently.</p>
<p><strong>Final thoughts</strong></p>
<p>A server can have hundreds of CPU cores and terabytes of memory, but if an application cannot access those resources efficiently, its theoretical hardware capabilities may never translate into real application performance.</p>
<p>That is why NUMA awareness is an important skill for anyone working with modern HPC infrastructure.</p>
<p>Understanding memory locality is one more step towards becoming a better HPC engineer.</p>
<div><hr /></div>
<p><strong>Part of the Linux Internals for HPC Engineers series</strong></p>
<p>This article is Episode 01 of a practical engineering series by HPC Pulse, exploring the Linux internals and system level technologies that influence performance, scalability and reliability in high performance computing environments.</p>
<p><strong>Coming next:</strong></p>
<p><em>Understanding Linux CPU Scheduling and Process Affinity in HPC Environments.</em></p>
<p>We will explore how Linux schedules processes across CPU cores, how affinity influences execution and why correct process placement matters for scientific workloads.</p>
<p>Follow <strong>HPC Pulse</strong> for more practical insights into Linux engineering, HPC architecture, performance optimisation and modern AI infrastructure.</p>