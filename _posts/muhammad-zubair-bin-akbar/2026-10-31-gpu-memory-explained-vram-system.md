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
date: '2026-10-31 17:34:15'
layout: post
original_url: https://hpcpulse.substack.com/p/gpu-memory-explained-vram-system
slug: gpu-memory-explained-vram-system-ram-and-gpu-utilisation
title: GPU Memory Explained- VRAM, System RAM and GPU Utilisation
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!BBfl!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb7defcaa-f0cc-4225-877f-d24b402b810e_4096x3072.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="1092" src="https://substackcdn.com/image/fetch/$s_!BBfl!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fb7defcaa-f0cc-4225-877f-d24b402b810e_4096x3072.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>GPUs have become an important part of modern computing. They are used in Artificial Intelligence, Machine Learning, scientific simulations and High Performance Computing (HPC).</p>
<p>When people discuss GPU performance, they often focus on the number of GPU cores, processing power or memory capacity. However, there is another important part that can significantly affect performance: <strong>GPU memory</strong>.</p>
<p>You might have come across terms such as VRAM, System RAM, GPU Memory Usage and GPU Utilisation when monitoring a server or running an AI workload.</p>
<p>Although these terms are related, they do not mean the same thing.</p>
<p>Let&#8217;s understand what each one means and how they work together.</p>
<h2>1. What is GPU Memory?</h2><p>Just like a CPU needs memory to work with data, a GPU also needs memory to perform its calculations.</p>
<p>When a GPU processes an application, it needs to access data such as model parameters, images, datasets and intermediate calculation results.</p>
<p>This information is stored in GPU memory so that the GPU can access it while performing computations.</p>
<p>For example, imagine running an AI model on a server. Before the GPU can process the model, its parameters and other required data need to be made available in GPU memory.</p>
<p>The amount of available memory can determine which models you can run, how large your datasets can be and how much data the GPU can process at once.</p>
<h2>2. What is VRAM?</h2><p>VRAM stands for Video Random Access Memory. It is the dedicated memory available on a graphics card or GPU.</p>
<p>Unlike normal system memory, VRAM is designed to work closely with the GPU and provide fast access to the data it needs.</p>
<p>Modern GPUs use high bandwidth memory technologies such as GDDR6, GDDR6X and HBM.</p>
<p>You will commonly find GDDR memory in graphics cards, while many high performance data centre GPUs use HBM.</p>
<p>For example, an NVIDIA data centre GPU might have 80 GB of HBM memory.</p>
<p>This means the GPU has 80 GB of dedicated memory available for storing data required by its workloads.</p>
<p><strong>Why does VRAM matter for AI?</strong></p>
<p>Consider running a Large Language Model (LLM).</p>
<p>The GPU needs memory to store:</p>
<ul><li><p>Model weights and parameters.</p>
</li><li><p>Input and output data.</p>
</li><li><p>Intermediate calculations.</p>
</li><li><p>Activations and other working data.</p>
</li></ul><p>If the model requires more memory than the GPU has available, it may fail to load or require techniques such as model quantisation, offloading or splitting the model across multiple GPUs.</p>
<p>This is why VRAM capacity is an important consideration when selecting GPUs for AI infrastructure.</p>
<h2>3. What is System RAM?</h2><p>System RAM is the main memory available to the CPU.</p>
<p>It stores the data and instructions that applications and the operating system need while running.</p>
<p>For example, when you start an AI application, its processes run on the CPU and use system RAM. When the application needs GPU processing, the required data is transferred to the GPU.</p>
<p>Think of a server with:</p>
<ul><li><p>256 GB System RAM.</p>
</li><li><p>One GPU with 80 GB VRAM.</p>
</li></ul><p>These are two separate memory resources.</p>
<p>Having 256 GB of system RAM does not mean that the GPU has 256 GB available. The GPU still has its own 80 GB of dedicated memory.</p>
<p>The CPU and GPU can exchange data through interfaces such as PCIe. In some systems, technologies such as NVIDIA NVLink provide additional high speed communication between GPUs or supported processors.</p>
<p>System RAM and VRAM work together, but they serve different purposes.</p>
<h2>4. How Do System RAM and VRAM Work Together?</h2><p>Let&#8217;s use a simple example.</p>
<p>Imagine you are running an AI image recognition application.</p>
<p>First, the application starts on the server and uses system RAM to load its files and prepare the data.</p>
<p>Next, the required model and input data are transferred to GPU memory.</p>
<p>The GPU processes the data and performs the calculations.</p>
<p>The resulting information can then be transferred back to system RAM for the CPU and application to use.</p>
<p>This is a simplified explanation, as real applications can move data between CPU and GPU memory multiple times.</p>
<p>The important point is that both memory resources are involved in the workload.</p>
<p>If system RAM is insufficient, the application may struggle before the GPU even starts processing.</p>
<p>If VRAM is insufficient, the GPU may not be able to load the model or process the required data efficiently.</p>
<h2>5. What is GPU Utilisation?</h2><p>GPU utilisation is a measurement of how busy the GPU is performing its processing work.</p>
<p>It is usually displayed as a percentage.</p>
<p>For example:</p>
<ul><li><p>0% means the GPU is doing little or no processing work at that moment.</p>
</li><li><p>50% means the GPU is moderately busy.</p>
</li><li><p>100% means the GPU is fully busy according to the utilisation metric being reported.</p>
</li></ul><p>However, GPU utilisation should not be confused with GPU memory usage.</p>
<p>These are two different measurements.</p>
<p>Imagine a GPU with 80 GB of VRAM.</p>
<p>An AI workload might use 70 GB of VRAM but show only 20% GPU utilisation.</p>
<p>This means a large amount of GPU memory is occupied, but the GPU is not necessarily performing calculations continuously.</p>
<p>Similarly, another workload might show 95% GPU utilisation while using only 15 GB of VRAM.</p>
<p>The GPU is working hard, but it does not need to occupy all its available memory.</p>
<p><strong>High memory usage does not always mean high GPU utilisation, and high GPU utilisation does not mean all GPU memory is occupied.</strong></p>
<h2>6. How to Monitor GPU Memory and Utilisation</h2><p>If you work with NVIDIA GPUs, one of the easiest ways to monitor GPU activity is through the <code>nvidia-smi</code> command.</p>
<p>Run:</p>
<p><code>nvidia-smi</code></p>
<p>This displays useful information, including:</p>
<ul><li><p>GPU model.</p>
</li><li><p>Total GPU memory.</p>
</li><li><p>Used GPU memory.</p>
</li><li><p>Free GPU memory.</p>
</li><li><p>GPU utilisation.</p>
</li><li><p>Temperature and power consumption.</p>
</li><li><p>Running GPU processes, where supported.</p>
</li></ul><p>For example, you might see:</p>
<p><code>GPU Utilisation: 85%</code></p>
<p><code>Memory Usage: 65 GB / 80 GB</code></p>
<p>This tells you that the GPU is heavily utilised and that 65 GB of its 80 GB memory is occupied.</p>
<p>For continuous monitoring, you can use:</p>
<p><code>nvidia-smi -l 1</code></p>
<p>This refreshes the output every second.</p>
<p>These commands are particularly useful when troubleshooting AI and HPC workloads.</p>
<h2>7. Why Does This Matter in HPC and AI Infrastructure?</h2><p>Understanding GPU memory becomes especially important when designing and managing HPC and AI environments.</p>
<p>Consider a server containing four GPUs, each with 80 GB of VRAM.</p>
<p>Although the server has 320 GB of total GPU memory across all four devices, this does not automatically mean that a single application can use all 320 GB as one shared memory space.</p>
<p>The application needs to support multi GPU execution and distribute its workload across the GPUs.</p>
<p>This is particularly important when running large AI models that cannot fit into the memory of a single GPU.</p>
<p>Another important consideration is GPU memory bandwidth.</p>
<p>Memory capacity tells us how much data can be stored, while memory bandwidth tells us how quickly data can be transferred between GPU memory and the GPU processing units.</p>
<p>Both are important for performance.</p>
<p>A GPU might have plenty of memory capacity, but if its memory bandwidth is insufficient for a particular workload, performance can still be affected.</p>
<p>This is why GPU selection for HPC and AI infrastructure should consider memory capacity, bandwidth, processing power and the requirements of the applications being deployed.</p>
<h2>Final Thoughts</h2><p>GPU performance is not just about processing power. Memory plays an equally important role in determining what workloads a GPU can handle and how efficiently it can process them.</p>
<p>The key points to remember are:</p>
<ul><li><p>VRAM is the dedicated memory used by the GPU.</p>
</li><li><p>System RAM is the main memory used by the CPU and applications.</p>
</li><li><p>GPU utilisation indicates how busy the GPU is processing work.</p>
</li><li><p>GPU memory usage and GPU utilisation measure different things.</p>
</li><li><p>Memory capacity and memory bandwidth both matter for AI and HPC workloads.</p>
</li></ul><p>Understanding these basics gives you a better foundation for working with GPUs, troubleshooting performance issues and designing infrastructure for modern AI and HPC environments.</p>