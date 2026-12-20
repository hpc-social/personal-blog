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
date: '2026-10-12 17:40:38'
layout: post
original_url: https://hpcpulse.substack.com/p/why-memory-bandwidth-matters-in-hpc
slug: why-memory-bandwidth-matters-in-hpc
title: Why Memory Bandwidth Matters in HPC
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!7GSJ!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F69a85299-073e-4151-97a5-04cb3ecbe8b7_5873x3915.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="971" src="https://substackcdn.com/image/fetch/$s_!7GSJ!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F69a85299-073e-4151-97a5-04cb3ecbe8b7_5873x3915.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>Imagine having a powerful CPU with dozens of cores, but those cores spend time waiting for data from memory.</p>
<p>The processor is ready to work, but the data isn&#8217;t arriving quickly enough.</p>
<p>This is one reason why adding more CPU cores doesn&#8217;t always make an HPC application faster.</p>
<h2>Memory capacity vs. memory bandwidth</h2><p>These two terms sound similar, but they describe different things.</p>
<p><strong>Memory capacity</strong> is how much data can fit in memory. For example, a node might have 256 GB of RAM.</p>
<p><strong>Memory bandwidth</strong> is how quickly data can move between memory and the processor. It is commonly measured in GB/s.</p>
<p>Think of memory as a warehouse.</p>
<p>Capacity tells you how much stock the warehouse can hold. Bandwidth tells you how quickly goods can be delivered to the workers.</p>
<p>A large warehouse doesn&#8217;t automatically mean goods can be delivered quickly.</p>
<p>The same applies to HPC systems.</p>
<h2>Why does this matter in HPC?</h2><p>HPC applications process large amounts of data, often across many CPU cores.</p>
<p>Consider an application that repeatedly reads arrays from memory, performs calculations, and writes the results back.</p>
<p>If the CPU can process data faster than memory can supply it, the processor may spend time waiting rather than performing useful calculations.</p>
<p>This is called a <strong>memory bandwidth bottleneck</strong>.</p>
<p>Adding more CPU cores might not help much because those cores must share the available memory bandwidth.</p>
<h2>A simple example</h2><p>Imagine a compute node with 32 CPU cores.</p>
<p>Initially, only 8 cores are running an application, and performance is good.</p>
<p>You increase the workload to 16 cores, then 32 cores.</p>
<p>However, the application becomes only slightly faster.</p>
<p>Why?</p>
<p>The additional cores increase demand for data, but the memory subsystem cannot deliver that data proportionally faster.</p>
<p>The CPUs are not necessarily too slow. The application may be limited by how quickly data reaches them.</p>
<p>This is one reason HPC performance doesn&#8217;t always scale linearly with the number of CPU cores.</p>
<h2>How can HPC engineers investigate it?</h2><p>When an application stops scaling as expected, CPU utilization alone doesn&#8217;t tell the whole story.</p>
<p>Engineers may investigate:</p>
<ul><li><p><strong>Memory bandwidth:</strong> Is the application reaching the memory subsystem&#8217;s throughput limits?</p>
</li><li><p><strong>NUMA placement:</strong> Are processes accessing memory attached to another CPU socket?</p>
</li><li><p><strong>Memory access patterns:</strong> Is the application accessing data efficiently?</p>
</li><li><p><strong>CPU affinity:</strong> Are processes and threads placed appropriately on the available cores?</p>
</li></ul><p>Tools such as <code>numastat</code>, <code>perf</code>, and hardware performance counters can help investigate these issues, depending on the system and available permissions.</p>
<h2>The bigger picture</h2><p>HPC performance depends on more than processor speed.</p>
<p>CPU cores need data from memory. Applications may also depend on storage, network communication, and synchronization between processes.</p>
<p>When one part cannot keep up with the others, it can limit the performance of the entire application.</p>
<p><strong>The key takeaway:</strong> More CPU cores are useful only when the application and the rest of the system can keep them productive.</p>
<p>In HPC, understanding how quickly data moves can be just as important as understanding how quickly a processor calculates.</p>