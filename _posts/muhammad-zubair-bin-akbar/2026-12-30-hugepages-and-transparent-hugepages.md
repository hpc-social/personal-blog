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
date: '2026-12-30 21:32:20'
layout: post
original_url: https://hpcpulse.substack.com/p/hugepages-and-transparent-hugepages
slug: hugepages-and-transparent-hugepages-optimizing-memory-management-for-hpc-workloads
title: HugePages and Transparent HugePages- Optimizing Memory Management for HPC Workloads
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!YIRj!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5e584c6f-4da0-4cde-a97f-bfedc3d04d36_4096x3072.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="1092" src="https://substackcdn.com/image/fetch/$s_!YIRj!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5e584c6f-4da0-4cde-a97f-bfedc3d04d36_4096x3072.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>A compute node can have hundreds of CPU cores and several terabytes of RAM, yet applications may still spend a surprising amount of time waiting for memory operations.</p>
<p>Sometimes, the problem is not the amount of available memory. It is how efficiently the processor can translate virtual memory addresses into physical memory addresses.</p>
<p>Every time an application accesses memory, the CPU needs to translate its virtual address into a physical address. This process relies on page tables and a hardware component called the Translation Lookaside Buffer (TLB).</p>
<p>When applications work with large datasets, scientific simulations and memory intensive workloads, these translations can become an important performance consideration.</p>
<p>This is where Linux HugePages come into the picture.</p>
<h2>Understanding How Linux Manages Memory Pages</h2><p>Linux divides physical memory into smaller units called pages. These pages are the basic building blocks used by the operating system to manage memory.</p>
<p>On most x86_64 Linux systems, the standard memory page size is 4 KB.</p>
<p>For example, consider an application using 1 GB of memory. With 4 KB pages, Linux needs approximately 262,144 individual pages to represent that memory.</p>
<p>Managing large numbers of pages introduces additional overhead. The CPU needs to maintain and access page table entries, while the TLB has a limited capacity for storing recently used address translations.</p>
<p>When an application frequently accesses a large memory region, TLB misses can increase. A TLB miss requires the processor to perform additional address translation work.</p>
<p>This does not automatically mean an application will become slow, but for certain memory intensive workloads, translation overhead can affect performance.</p>
<p>HugePages address this by allowing Linux to manage memory using larger page sizes.</p>
<h2>What Are HugePages?</h2><p>HugePages allow Linux to use memory pages that are significantly larger than the standard 4 KB pages.</p>
<p>On x86_64 systems, commonly supported sizes include:</p>
<p>&#8226; 4 KB: Standard memory pages.</p>
<p>&#8226; 2 MB: Large memory pages.</p>
<p>&#8226; 1 GB: Gigantic pages, where supported by the processor and kernel configuration.</p>
<p>Consider the earlier example of an application using 1 GB of memory.</p>
<p>With standard 4 KB pages, approximately 262,144 pages are required.</p>
<p>With 2 MB HugePages, only 512 pages are required.</p>
<p>With 1 GB HugePages, a single page can represent the entire memory region.</p>
<p>Reducing the number of pages can reduce page table overhead and improve TLB coverage. This can be particularly useful when applications repeatedly access large memory regions.</p>
<p>However, HugePages are not a universal performance solution. Their benefits depend on application memory access patterns, hardware architecture and workload behaviour.</p>
<h2>Understanding the Difference Between HugePages and Transparent HugePages</h2><p>Linux provides two main approaches to working with large memory pages.</p>
<p><strong>1. Static HugePages</strong></p>
<p>Static HugePages are explicitly reserved by the administrator or allocated by an application through supported memory interfaces.</p>
<p>The administrator can configure the number of pages available to applications.</p>
<p>For example, a system can reserve 2 MB HugePages for applications that require predictable large page allocations.</p>
<p>One important consideration is that reserved HugePages are taken from the system&#8217;s normal memory pool. If applications do not use them, that memory may remain unavailable for ordinary memory allocations.</p>
<p>Static HugePages are useful when workloads have known memory requirements and predictable allocation patterns.</p>
<p><strong>2. Transparent HugePages (THP)</strong></p>
<p>Transparent HugePages take a more automatic approach.</p>
<p>Instead of requiring administrators to reserve a fixed number of large pages, the Linux kernel attempts to use larger pages for suitable memory regions.</p>
<p>The kernel can promote suitable memory regions into larger pages and, where necessary, split them back into smaller pages.</p>
<p>This makes THP easier to introduce because applications generally do not need to be modified to benefit from it.</p>
<p>However, automatic allocation and memory compaction can introduce additional latency.</p>
<p>For latency sensitive HPC applications, these behaviours need to be evaluated carefully.</p>
<p>The important distinction is that static HugePages provide explicit reservations, whereas THP allows the kernel to manage large page usage dynamically.</p>
<h2>Why HugePages Matter in HPC Environments</h2><p>HPC applications frequently work with large memory allocations.</p>
<p>Scientific simulations, computational fluid dynamics, molecular dynamics, numerical modelling and large scale data processing can involve substantial memory footprints.</p>
<p>In these environments, memory access efficiency can influence overall application performance.</p>
<p>There are several reasons why HugePages can be beneficial.</p>
<p><strong>Reduced TLB pressure</strong></p>
<p>Larger pages allow the CPU to cover more memory with fewer TLB entries. This can reduce address translation overhead for workloads with suitable memory access patterns.</p>
<p><strong>Reduced page table overhead</strong></p>
<p>Managing fewer pages can reduce the amount of memory required for page tables.</p>
<p><strong>Improved performance consistency</strong></p>
<p>For applications using preallocated HugePages, memory allocation can become more predictable because the required pages are reserved in advance.</p>
<p><strong>Better suitability for large memory workloads</strong></p>
<p>Applications that repeatedly access large contiguous memory regions may benefit from the increased TLB coverage provided by larger pages.</p>
<p>However, HugePages do not directly increase memory bandwidth or eliminate NUMA related performance problems. CPU placement, memory locality and application behaviour remain important.</p>
<h2>Configuring Static HugePages on RHEL</h2><p>Let&#8217;s look at a practical example using Red Hat Enterprise Linux.</p>
<p>Before making any changes, check the existing memory configuration.</p>
<pre><code><code>grep -i huge /proc/meminfo</code></code></pre><p>This provides information about the system&#8217;s HugePages configuration, including:</p>
<ul><li><p>HugePages_Total</p>
</li><li><p>HugePages_Free</p>
</li><li><p>HugePages_Rsvd</p>
</li><li><p>HugePages_Surp</p>
</li><li><p>Hugepagesize</p>
</li><li><p>AnonHugePages</p>
</li></ul><p>The following example reserves 512 HugePages of 2 MB each.</p>
<pre><code><code>sysctl -w vm.nr_hugepages=512</code></code></pre><p>The total reserved memory will be:</p>
<p>512 &#215; 2 MB = 1024 MB</p>
<p>To make the configuration persistent across reboots, create a configuration file:</p>
<pre><code><code>vi /etc/sysctl.d/90-hugepages.conf</code></code></pre><p>Add:</p>
<pre><code><code>vm.nr_hugepages = 512</code></code></pre><p>Apply the configuration:</p>
<pre><code><code>sysctl --system</code></code></pre><p>Verify the result:</p>
<pre><code><code>grep -i huge /proc/meminfo</code></code></pre><p>Keep in mind that allocating HugePages requires suitable physical memory availability. Reservation can fail or result in fewer pages being allocated, particularly when memory is fragmented.</p>
<p>For this reason, administrators should verify the actual allocation rather than assuming the requested number was reserved successfully.</p>
<p>For workloads requiring 1 GB pages, additional kernel boot configuration may be necessary and hardware support must be verified first.</p>
<h2>Understanding NUMA and HugePages</h2><p>HugePages should not be considered independently of NUMA architecture.</p>
<p>In multi socket HPC systems, each CPU socket generally has access to its own local memory, while accessing memory attached to another socket introduces additional latency.</p>
<p>HugePages can be reserved across NUMA nodes, but their placement matters.</p>
<p>For example, a system may have two NUMA nodes, each with its own local memory.</p>
<p>If an application runs primarily on the first NUMA node but its HugePages are allocated on the second node, the application may experience remote memory access.</p>
<p>This can reduce the expected performance benefits.</p>
<p>Administrators can inspect HugePages allocation per NUMA node using:</p>
<pre><code><code>for node in /sys/devices/system/node/node*; do
    echo "$node"
    cat "$node"/hugepages/hugepages-2048kB/nr_hugepages
    cat "$node"/hugepages/hugepages-2048kB/free_hugepages
done</code></code></pre><p>This provides visibility into how 2 MB HugePages are distributed across the NUMA nodes.</p>
<p>The goal is to align CPU placement, memory allocation and application execution wherever possible.</p>
<p>This is particularly important for multi socket HPC systems running memory intensive workloads.</p>
<h2>Monitoring and Troubleshooting HugePages</h2><p>Configuring HugePages is only one part of the process. Administrators also need to understand whether applications are actually using them.</p>
<p>Start by checking the system memory information:</p>
<pre><code><code>grep -i huge /proc/meminfo</code></code></pre><p>Check the HugePages configuration:</p>
<pre><code><code>sysctl vm.nr_hugepages</code></code></pre><p>Check the available page sizes:</p>
<pre><code><code>grep -i huge /proc/meminfo</code></code></pre><p>Some useful indicators include:</p>
<p><strong>HugePages_Total:</strong> The total number of reserved HugePages.</p>
<p><strong>HugePages_Free:</strong> The number of currently unused HugePages.</p>
<p><strong>HugePages_Rsvd:</strong> Pages committed to applications but not yet faulted into use.</p>
<p><strong>HugePages_Surp:</strong> Pages allocated beyond the configured persistent reservation.</p>
<p><strong>AnonHugePages:</strong> Memory currently backed by anonymous transparent huge pages.</p>
<p>If HugePages are reserved but applications cannot allocate them, investigate whether the requested page size is correct, whether sufficient pages are available and whether the application has the necessary memory configuration.</p>
<p>For THP, inspect the current settings:</p>
<pre><code><code>cat /sys/kernel/mm/transparent_hugepage/enabled</code></code></pre><p>Possible modes include:</p>
<ul><li><p>always</p>
</li><li><p>madvise</p>
</li><li><p>never</p>
</li></ul><p>The available modes and defaults can vary by kernel version and distribution.</p>
<p>The <code>madvise</code> mode allows applications to request THP behaviour through supported memory interfaces, rather than having the kernel attempt to use THP for all suitable regions.</p>
<h2>HugePages and Slurm Managed HPC Clusters</h2><p>In a shared HPC environment, HugePages introduce another resource management consideration.</p>
<p>Slurm controls CPU, memory and other resources allocated to jobs. However, reserving HugePages at the operating system level does not automatically mean Slurm understands or manages those reservations as a separate consumable resource.</p>
<p>Cluster administrators should therefore consider how HugePages are allocated between jobs.</p>
<p>For example, if several users submit memory intensive workloads to the same compute node, applications may compete for the available HugePages.</p>
<p>A production environment should establish clear allocation policies, including whether HugePages are reserved for particular workloads, dedicated nodes or specific application requirements.</p>
<p>Where necessary, administrators can integrate HugePages requirements into job submission policies and application launch procedures.</p>
<p>The objective is to avoid situations where an application requests large pages but the required resources are unavailable when the job starts.</p>
<h2>When Should HPC Administrators Use HugePages?</h2><p>HugePages should be introduced based on workload characteristics rather than enabled simply because a server has substantial RAM.</p>
<p>They are worth evaluating when:</p>
<ul><li><p>Applications repeatedly access large memory regions.</p>
</li><li><p>TLB misses contribute to measurable performance overhead.</p>
</li><li><p>Workloads benefit from predictable memory allocation.</p>
</li><li><p>Applications explicitly support HugePages.</p>
</li><li><p>Performance testing demonstrates improvements with larger pages.</p>
</li></ul><p>On the other hand, applications with small or irregular memory allocations may see little benefit.</p>
<p>THP can also introduce memory compaction activity and latency variation, which may be undesirable for certain HPC workloads.</p>
<p>The best approach is to benchmark the application under controlled conditions, compare standard pages with HugePages, and evaluate both performance and memory utilisation.</p>
<h2>Final Thoughts</h2><p>Memory performance is not determined by capacity alone. How Linux manages memory pages, how the CPU translates addresses and where memory is physically located can all influence application performance.</p>
<p>HugePages provide an important mechanism for reducing memory translation overhead and supporting large memory workloads.</p>
<p>For HPC engineers, understanding the difference between static HugePages and Transparent HugePages is essential when designing, configuring and troubleshooting compute nodes.</p>
<p>More importantly, HugePages should be considered alongside NUMA placement, CPU affinity, application memory behaviour and scheduler resource management.</p>
<p>A well configured HPC system is not simply one with more memory. It is one where memory is managed efficiently and applications can access the resources they need with minimal unnecessary overhead.</p>
<div><hr /></div>
<p><strong>HPC Pulse | Linux Internals for HPC Engineers</strong></p>
<p><em>Making complex computing simple.</em></p>
<p><strong>Next in the series:</strong> Understanding Linux Memory Management and Resource Allocation in High Performance Computing Environments.</p>