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
date: '2026-11-18 16:23:00'
layout: post
original_url: https://hpcpulse.substack.com/p/slurm-cpu-and-memory-allocation-explained
slug: slurm-cpu-and-memory-allocation-explained-understanding-tasks-cores-and-nodes
title: Slurm CPU and Memory Allocation Explained- Understanding Tasks, Cores and Nodes
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!9_Zy!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F294d82d1-53e9-4c83-928a-98aa1c09ff89_8478x5652.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="971" src="https://substackcdn.com/image/fetch/$s_!9_Zy!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F294d82d1-53e9-4c83-928a-98aa1c09ff89_8478x5652.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p></p>
<p>When submitting a job to an HPC cluster using Slurm, you will often come across options such as <code>--ntasks</code>, <code>--cpus-per-task</code>, <code>--ntasks-per-node</code>, <code>--mem</code> and <code>--mem-per-cpu</code>.</p>
<p>At first glance, these options might look similar. They all describe resources required by a job, but each controls something different.</p>
<p>Understanding these options is important because requesting the wrong resources can lead to inefficient resource allocation, poor application performance or jobs waiting unnecessarily in the queue.</p>
<p>Let&#8217;s understand the concepts behind these options, starting with the basics.</p>
<h2>1. First, understand the difference between a node, CPU and task</h2><p>Before exploring the Slurm options, we need to understand three basic concepts.</p>
<p><strong>Node:</strong> A node is simply a computer within an HPC cluster. It has its own CPU cores, memory and other hardware resources.</p>
<p><strong>CPU core:</strong> Think of a CPU core as a worker that can execute instructions. If a compute node has 32 CPU cores, it has 32 physical processing cores available.</p>
<p><strong>Task:</strong> A task is an individual unit of work launched by Slurm. In MPI applications, a task commonly represents an MPI process.</p>
<p>For example, if you run an MPI application with 8 processes, you have 8 tasks. Each process works on its own portion of the calculation and communicates with other processes when necessary.</p>
<p>A task is not necessarily the same as a CPU core. One task can use one CPU core or multiple CPU cores.</p>
<p>This distinction is the foundation for understanding Slurm resource requests.</p>
<h2>2. Understanding CPU allocation options</h2><h3><code>--ntasks</code>: How many tasks do you need?</h3><p>The <code>--ntasks</code> option tells Slurm how many tasks your application needs in total.</p>
<p>For example:</p>
<pre><code><code>#SBATCH --ntasks=8</code></code></pre><p>This requests 8 tasks.</p>
<p>If you are running an MPI application, this generally means 8 MPI processes.</p>
<p>Slurm can distribute these tasks across one or multiple compute nodes, depending on the available resources and other job requirements.</p>
<p>For example:</p>
<ul><li><p>Node 1: 4 tasks</p>
</li><li><p>Node 2: 4 tasks</p>
</li></ul><p>The total is still 8 tasks.</p>
<p><strong>Remember:</strong> <code>--ntasks</code> defines the total number of tasks, not the number of CPU cores.</p>
<h3><code>--cpus-per-task</code>: How many CPU cores does each task need?</h3><p>Now imagine that one task needs more than one CPU core to perform its work.</p>
<p>This is common with applications using OpenMP or other multithreaded programming models.</p>
<p>The <code>--cpus-per-task</code> option tells Slurm how many CPUs to allocate to each task.</p>
<p>For example:</p>
<pre><code><code>#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8</code></code></pre><p>This requests:</p>
<ul><li><p>1 task</p>
</li><li><p>8 CPUs for that task</p>
</li></ul><p>In an OpenMP application, one process can create multiple threads to perform calculations in parallel.</p>
<p>You can configure the number of OpenMP threads using:</p>
<pre><code><code>export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK</code></code></pre><p><strong>Remember:</strong> <code>--cpus-per-task</code> controls the CPU allocation for each task, not the total number of tasks.</p>
<h3><code>--ntasks-per-node</code>: How should tasks be distributed?</h3><p>What if you want to control how many tasks run on each compute node?</p>
<p>This is where <code>--ntasks-per-node</code> becomes useful.</p>
<p>For example:</p>
<pre><code><code>#SBATCH --ntasks=16
#SBATCH --ntasks-per-node=8</code></code></pre><p>You are requesting:</p>
<ul><li><p>16 tasks in total</p>
</li><li><p>Maximum 8 tasks per node</p>
</li></ul><p>A possible distribution is:</p>
<ul><li><p>Node 1: 8 tasks</p>
</li><li><p>Node 2: 8 tasks</p>
</li></ul><p>Another example:</p>
<pre><code><code>#SBATCH --ntasks=12
#SBATCH --ntasks-per-node=4</code></code></pre><p>Slurm can distribute the tasks across three nodes, with 4 tasks on each.</p>
<p><strong>Remember:</strong> <code>--ntasks</code> defines the total number of tasks, while <code>--ntasks-per-node</code> controls the maximum number of tasks placed on each node.</p>
<h2>3. Understanding memory allocation options</h2><p>CPU resources are only one part of an HPC job. Applications also need memory to store data, intermediate calculations and other information while running.</p>
<p>Slurm provides two commonly used options for requesting memory.</p>
<h3><code>--mem</code>: How much memory does each node need?</h3><p>The <code>--mem</code> option specifies the amount of memory required per node.</p>
<p>For example:</p>
<pre><code><code>#SBATCH --nodes=2
#SBATCH --mem=32G</code></code></pre><p>This requests 32 GB of memory per node.</p>
<p>Since the job requests two nodes, the total requested memory across the allocation is 64 GB.</p>
<p>Why per node?</p>
<p>Because each compute node has its own physical RAM. Memory on one node is not automatically available to applications running on another node.</p>
<p><strong>Remember:</strong> <code>--mem</code> specifies memory per node, not total memory across the job.</p>
<h3><code>--mem-per-cpu</code>: How much memory does each allocated CPU need?</h3><p>Instead of requesting a fixed amount of memory per node, you can request memory based on the number of allocated CPUs.</p>
<p>This is what <code>--mem-per-cpu</code> does.</p>
<p>For example:</p>
<pre><code><code>#SBATCH --ntasks=8
#SBATCH --cpus-per-task=2
#SBATCH --mem-per-cpu=4G</code></code></pre><p>Let&#8217;s calculate the request.</p>
<p>Total allocated CPUs:</p>
<p>8 tasks &#215; 2 CPUs = 16 CPUs.</p>
<p>Memory request:</p>
<p>16 CPUs &#215; 4 GB = 64 GB.</p>
<p>If the tasks are distributed evenly across two nodes, each node receives 8 CPUs and 32 GB of requested memory.</p>
<p>This approach can be useful when memory requirements generally increase with the number of CPU resources allocated.</p>
<p><strong>Remember:</strong> <code>--mem-per-cpu</code> specifies memory per allocated CPU, whereas <code>--mem</code> specifies memory per node.</p>
<p>An important detail: <code>--mem</code>, <code>--mem-per-cpu</code> and <code>--mem-per-gpu</code> are alternative memory request methods. You should not combine them in the same job.</p>
<p>Also, Slurm has a configurable maximum memory-per-CPU value. If a request exceeds that limit, Slurm may adjust the effective memory-per-CPU and CPU allocation. Therefore, the actual request can depend on cluster configuration.</p>
<h2>4. How do these options work together?</h2><p>Let&#8217;s imagine an HPC cluster where each compute node has:</p>
<ul><li><p>32 CPU cores</p>
</li><li><p>128 GB RAM</p>
</li></ul><p>You are running an MPI application that requires 16 processes, with 2 CPU cores per process.</p>
<p>Your job script could look like this:</p>
<pre><code><code>#!/bin/bash

#SBATCH --job-name=hpc-calculation
#SBATCH --nodes=2
#SBATCH --ntasks=16
#SBATCH --ntasks-per-node=8
#SBATCH --cpus-per-task=2
#SBATCH --mem-per-cpu=4G
#SBATCH --time=02:00:00

srun ./my_mpi_application</code></code></pre><p>Let&#8217;s break down the allocation.</p>
<p><strong>Number of nodes:</strong> 2</p>
<p><strong>Total tasks:</strong> 16</p>
<p><strong>Tasks per node:</strong> 8</p>
<p><strong>CPUs per task:</strong> 2</p>
<p><strong>Total CPU allocation:</strong> 16 &#215; 2 = 32 CPUs</p>
<p><strong>Memory per CPU:</strong> 4 GB</p>
<p><strong>Total memory request:</strong> 32 &#215; 4 = 128 GB</p>
<p>Each node receives:</p>
<ul><li><p>8 tasks</p>
</li><li><p>16 CPUs</p>
</li><li><p>64 GB memory</p>
</li></ul><p>This is how different Slurm options work together to describe the resources required by an application.</p>
<h2>5. What does the Slurm administrator need to configure?</h2><p>Here is something that users often overlook.</p>
<p>Slurm resource requests do not work independently of the cluster configuration. The administrator determines how resources are tracked, scheduled and enforced.</p>
<p>Let&#8217;s look at some important configuration parameters in <code>slurm.conf</code> and <code>cgroup.conf</code>.</p>
<h3>CPU and memory scheduling</h3><p>Consider the following configuration:</p>
<pre><code><code>SelectType=select/cons_tres
SelectTypeParameters=CR_Core_Memory</code></code></pre><p><code>SelectType=select/cons_tres</code> enables consumable resource scheduling.</p>
<p><code>SelectTypeParameters=CR_Core_Memory</code> tells Slurm to track consumable CPU cores and memory.</p>
<p>Other configurations include <code>CR_Core</code>, <code>CR_CPU</code> and <code>CR_CPU_Memory</code>, depending on how the administrator wants Slurm to track resources.</p>
<p>For memory aware scheduling, a <code>*_Memory</code> configuration is particularly important.</p>
<h3>CPU and memory enforcement</h3><p>Scheduling resources and enforcing resource limits are two different things.</p>
<p>For example, Slurm might reserve memory for a job, but that does not automatically mean the application is prevented from exceeding its allocation.</p>
<p>Administrators can configure:</p>
<p>In <code>slurm.conf</code>:</p>
<pre><code><code>TaskPlugin=task/cgroup,task/affinity</code></code></pre><p>In <code>cgroup.conf</code>:</p>
<pre><code><code>ConstrainCores=yes
ConstrainRAMSpace=yes</code></code></pre><p>These settings enable cgroup based CPU and memory constraints.</p>
<p>In simple terms:</p>
<ul><li><p><code>ConstrainCores=yes</code> restricts jobs to their allocated CPU cores.</p>
</li><li><p><code>ConstrainRAMSpace=yes</code> enables memory enforcement through cgroups.</p>
</li></ul><p>This helps prevent jobs from interfering with other workloads running on the same compute node.</p>
<h3>Default memory allocation</h3><p>Does a user always need to specify <code>--mem</code> or <code>--mem-per-cpu</code>?</p>
<p>No. Administrators can define default memory allocations.</p>
<p>For example:</p>
<pre><code><code>DefMemPerCPU=4000</code></code></pre><p>This defines a default memory allocation of 4000 MiB per usable allocated CPU.</p>
<p>Alternatively:</p>
<pre><code><code>DefMemPerNode=64000</code></code></pre><p>This defines a default memory allocation of 64000 MiB per node.</p>
<p>These are alternative configuration settings.</p>
<p>Administrators can also define maximum memory limits using <code>MaxMemPerCPU</code> or <code>MaxMemPerNode</code>.</p>
<p>The important point is that the availability and behaviour of memory requests depend partly on how the administrator has configured Slurm.</p>
<h2>6. How can you check the configuration?</h2><p>If you are an HPC administrator or simply want to understand how your cluster is configured, you can inspect some of these settings.</p>
<p>To check the main Slurm configuration:</p>
<pre><code><code>scontrol show config</code></code></pre><p>To check the resources available on a compute node:</p>
<pre><code><code>scontrol show node compute01</code></code></pre><p>To inspect cgroup configuration:</p>
<pre><code><code>cat /etc/slurm/cgroup.conf</code></code></pre><p>The configuration file location may differ depending on the installation.</p>
<h2>7. Final thoughts</h2><p>Understanding Slurm resource options is not just about memorising command line parameters. It is about understanding how your application uses the underlying HPC infrastructure.</p>
<p>An MPI application might need multiple tasks distributed across several nodes. An OpenMP application might need one task with multiple CPU cores. Some applications need a fixed amount of memory per node, while others have memory requirements that scale with CPU allocation.</p>
<p>There are also two sides to resource management: what the user requests and what the cluster administrator configures to schedule and enforce those requests.</p>
<p>Before submitting your next HPC job, think about three questions:</p>
<ol><li><p>How many tasks or processes does my application need?</p>
</li><li><p>How many CPU cores does each task require?</p>
</li><li><p>How much memory does the application need per node or per allocated CPU?</p>
</li></ol><p>Once you understand these concepts, Slurm resource requests become much easier to understand and use effectively.</p>