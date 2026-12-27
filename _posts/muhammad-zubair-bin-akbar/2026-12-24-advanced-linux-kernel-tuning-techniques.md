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
date: '2026-12-24 13:18:16'
layout: post
original_url: https://hpcpulse.substack.com/p/advanced-linux-kernel-tuning-techniques
slug: advanced-linux-kernel-tuning-techniques-for-high-performance-computing-workloads
title: Advanced Linux Kernel Tuning Techniques for High Performance Computing Workloads
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!zL1E!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb211be2b-cc9a-4c79-aa70-ecce2824bbf4_2000x1121.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="816" src="https://substackcdn.com/image/fetch/$s_!zL1E!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb211be2b-cc9a-4c79-aa70-ecce2824bbf4_2000x1121.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>A high performance computing cluster can have powerful processors, large memory capacity and a fast InfiniBand network, yet still fail to deliver the performance expected from its hardware.</p>
<p>Sometimes the limitation is not the application, the compiler or the network. It is the way the operating system manages the underlying resources.</p>
<p>The Linux kernel sits between hardware and applications. It manages CPU time, memory, processes, storage I/O, interrupts and communication between different parts of the system. In an HPC environment, these responsibilities become particularly important because workloads often run for hours or days, consume substantial resources and operate across many compute nodes.</p>
<p>Kernel tuning is therefore an important part of HPC engineering. The objective is not simply to make Linux run faster. It is to configure the operating system so that its resource management behaviour supports the workloads running on the cluster.</p>
<h2>Why kernel tuning matters in HPC</h2><p>Consider a compute node running a large scientific simulation. The application may use hundreds of CPU cores, allocate a significant amount of memory and continuously read and write data.</p>
<p>Even when the application is well optimised, operating system behaviour can influence its performance.</p>
<p>For example, unnecessary memory reclaim activity can interrupt workloads. Poorly configured I/O behaviour can introduce delays during data intensive operations. CPU frequency management can affect computational throughput, while inappropriate kernel settings can create unexpected resource contention.</p>
<p>These effects may not be obvious on a lightly loaded server. They become more noticeable when multiple users submit demanding jobs to a shared HPC cluster.</p>
<p>Kernel tuning helps administrators understand and control some of these behaviours.</p>
<p>However, one important principle should guide every tuning decision: <strong>there is no universal kernel configuration that improves every HPC workload.</strong></p>
<p>A configuration that benefits a memory intensive application may have little impact on an MPI workload or could even reduce performance elsewhere.</p>
<h2>Understanding the kernel parameters that matter</h2><p>Linux exposes many kernel settings through the <code>/proc/sys</code> interface. Administrators can inspect and modify these settings using <code>sysctl</code>.</p>
<p>For example:</p>
<pre><code><code>sysctl -a</code></code></pre><p>To inspect an individual parameter:</p>
<pre><code><code>sysctl vm.swappiness</code></code></pre><p>To change a parameter temporarily:</p>
<pre><code><code>sudo sysctl -w vm.swappiness=10</code></code></pre><p>For persistent configuration, settings can be placed in a file under <code>/etc/sysctl.d/</code>.</p>
<p>For example:</p>
<pre><code><code>sudo vi /etc/sysctl.d/99-hpc-tuning.conf</code></code></pre><p>The important point is that changing a kernel parameter should always have a clear purpose. Administrators should understand what the parameter controls, which workload behaviour they are trying to improve and how they will measure the result.</p>
<p>Let&#8217;s look at some areas worth understanding.</p>
<h2>Memory management and reclaim behaviour</h2><p>Memory management is one of the most important areas of kernel tuning for HPC systems.</p>
<p>Scientific applications can allocate large amounts of memory and multiple jobs may compete for available memory on the same compute node.</p>
<p>When memory pressure increases, Linux may reclaim memory by freeing cached pages, writing data to swap or taking other actions to make memory available.</p>
<p>One commonly discussed parameter is <code>vm.swappiness</code>.</p>
<pre><code><code>sysctl vm.swappiness</code></code></pre><p>This controls the kernel&#8217;s tendency to swap out anonymous memory relative to reclaiming other memory. It does not directly represent a percentage of RAM that Linux will use for swap.</p>
<p>On dedicated HPC compute nodes, administrators may choose a lower value to discourage swapping under normal conditions. However, setting it too low is not automatically beneficial. It does not prevent memory exhaustion, and it does not replace proper memory capacity planning or workload limits.</p>
<p>Another parameter worth understanding is <code>vm.dirty_ratio</code>.</p>
<pre><code><code>sysctl vm.dirty_ratio</code></code></pre><p>Linux uses page cache to buffer write operations. Dirty pages contain modified data that has not yet been written to storage.</p>
<p>The dirty memory thresholds influence when processes may be required to participate in writeback activity. This can affect applications performing substantial I/O.</p>
<p>For storage intensive workloads, administrators should examine dirty page behaviour alongside storage throughput and latency before changing these values.</p>
<p>A useful starting point is to observe memory and swap activity:</p>
<pre><code><code>free -h
vmstat 1</code></code></pre><p>The objective is to identify actual memory pressure rather than changing parameters simply because a particular value is commonly recommended.</p>
<h2>CPU frequency and power management</h2><p>HPC performance is closely connected to processor frequency and power management.</p>
<p>Modern processors dynamically adjust their operating frequency depending on workload demand, temperature, power limits and platform configuration.</p>
<p>Linux CPU frequency management can influence how processors respond to computational workloads.</p>
<p>Administrators can inspect the available CPU frequency information through:</p>
<pre><code><code>cpupower frequency-info</code></code></pre><p>On supported systems, the CPU frequency governor can also be inspected and configured using <code>cpupower</code>.</p>
<p>For example:</p>
<pre><code><code>cpupower frequency-info</code></code></pre><p>Some HPC environments prioritise predictable performance and may configure processor power policies to favour performance rather than energy savings.</p>
<p>However, forcing maximum frequency is not always the best approach. It can increase power consumption and heat output, potentially triggering thermal or power limits.</p>
<p>The right configuration depends on the processor architecture, BIOS settings, cooling capability, workload characteristics and the site&#8217;s energy policy.</p>
<p>For this reason, CPU frequency behaviour should be measured using representative workloads rather than assumed from a configuration setting alone.</p>
<h2>Kernel I/O behaviour and storage performance</h2><p>Storage performance is another important consideration.</p>
<p>HPC compute nodes may access local NVMe devices, shared NFS storage or parallel filesystems such as BeeGFS and Lustre. These storage systems have different performance characteristics and workloads.</p>
<p>Linux provides several I/O schedulers, and the available options depend on the block device and kernel configuration.</p>
<p>To inspect the scheduler available for a device:</p>
<pre><code><code>cat /sys/block/nvme0n1/queue/scheduler</code></code></pre><p>The output may show options such as <code>none</code>, <code>mq-deadline</code> or <code>bfq</code>, depending on the device and kernel.</p>
<p>For example, NVMe devices commonly use the <code>none</code> scheduler, which avoids additional scheduling at the Linux block layer.</p>
<p>That does not mean <code>none</code> is always the best choice for every device or workload. The storage architecture and device behaviour matter.</p>
<p>For a parallel filesystem, changing the local block scheduler on a compute node may not address the actual bottleneck. Performance could instead be limited by metadata operations, network communication or the storage servers themselves.</p>
<p>The important lesson is to identify where I/O delays occur before changing scheduler settings.</p>
<h2>Interrupt handling and CPU availability</h2><p>Compute nodes also handle hardware interrupts generated by network adapters, storage devices and other components.</p>
<p>Interrupt handling can influence CPU availability and application performance, particularly on systems with high speed network interfaces.</p>
<p>Tools such as <code>irqbalance</code> help distribute hardware interrupts across available processors.</p>
<p>Administrators can inspect interrupt distribution using:</p>
<pre><code><code>cat /proc/interrupts</code></code></pre><p>On a system with high speed InfiniBand networking, it is worth understanding how network related interrupts are distributed and whether they compete with application processes.</p>
<p>However, interrupt affinity should not be changed blindly. Some applications and networking configurations depend on carefully coordinated CPU placement.</p>
<p>This area also connects closely with process affinity and CPU scheduling, which we will explore in the next episode.</p>
<h2>Kernel boot parameters and system configuration</h2><p>Some kernel behaviours are controlled through boot parameters rather than runtime sysctl settings.</p>
<p>These parameters are passed to the kernel during system startup and can influence areas such as memory management, processor behaviour and hardware configuration.</p>
<p>Administrators can inspect the active kernel command line using:</p>
<pre><code><code>cat /proc/cmdline</code></code></pre><p>On RHEL based systems, persistent kernel arguments can be managed using <code>grubby</code>.</p>
<p>For example, to inspect the configured kernel arguments:</p>
<pre><code><code>grubby --info=ALL</code></code></pre><p>Kernel boot parameters should be treated with particular care. An incorrect setting can affect system startup, hardware detection or resource availability.</p>
<p>Changes should be tested on a non-production compute node before being introduced across a cluster.</p>
<h2>A practical approach to HPC kernel tuning</h2><p>Kernel tuning should be treated as an engineering exercise, not a collection of recommended values copied from the internet.</p>
<p>A sensible approach begins with understanding the workload.</p>
<p>Is the application CPU intensive, memory intensive, I/O heavy or communication heavy? Does it run as a single node job or across multiple nodes? Does performance degrade only when several jobs share a compute node?</p>
<p>These questions help identify which areas of the operating system deserve investigation.</p>
<p>Next, establish a performance baseline. Record CPU utilisation, memory pressure, swap activity, I/O throughput, latency and application execution time.</p>
<p>Useful tools include:</p>
<pre><code><code>uptime
vmstat 1
iostat -xz 1
mpstat -P ALL 1</code></code></pre><p>Once a potential bottleneck has been identified, change one setting at a time.</p>
<p>Run the same workload again under comparable conditions and measure the difference. If the change does not produce a meaningful improvement, reconsider it.</p>
<p>This process is particularly important in a Slurm managed cluster. A change that improves one compute node may not produce the same result across different hardware generations or workload types.</p>
<p>Configuration consistency also matters. Administrators should document approved kernel settings and apply them through controlled configuration management rather than making undocumented changes on individual nodes.</p>
<h2>Why one-size-fits-all tuning does not work</h2><p>An HPC cluster is rarely made up of identical workloads.</p>
<p>A simulation using large memory allocations may behave differently from a tightly coupled MPI application. A GPU accelerated workload may spend much of its time moving data between CPUs, GPUs and network devices. A data intensive application may be more sensitive to storage latency than processor frequency.</p>
<p>Even two applications using the same number of CPU cores can respond differently to kernel configuration changes.</p>
<p>This is why kernel tuning should be driven by workload characteristics and measurable results.</p>
<p>The goal is not to create the most aggressively tuned Linux system. It is to create a stable and predictable environment where applications can use the available hardware efficiently.</p>
<h2>Final thoughts</h2><p>The Linux kernel plays a fundamental role in HPC performance. Its decisions about memory, CPU scheduling, I/O and hardware resource management can influence how effectively applications use compute infrastructure.</p>
<p>For HPC engineers, understanding kernel tuning is about more than knowing individual parameters. It means understanding how the operating system behaves under real workloads, recognising potential bottlenecks and making controlled changes based on evidence.</p>
<p>A well designed compute node is not simply a server with powerful hardware. It is a carefully configured system in which hardware, firmware, the Linux kernel and scientific applications work together.</p>
<p>And sometimes, improving HPC performance begins not with adding more processors or memory, but with understanding how the operating system manages the resources already available.</p>
<div><hr /></div>
<p><em>HPC Pulse | Making complex computing simple.</em></p>