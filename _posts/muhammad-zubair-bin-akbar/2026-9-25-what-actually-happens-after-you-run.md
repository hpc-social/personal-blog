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
date: '2026-09-25 19:47:47'
layout: post
original_url: https://hpcpulse.substack.com/p/what-actually-happens-after-you-run
slug: what-actually-happens-after-you-run-sbatch-
title: What Actually Happens After You Run sbatch?
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!EM44!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F39a3aebe-25a1-4c01-aecb-feeae2e1fec6_1536x672.png" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="637" src="https://substackcdn.com/image/fetch/$s_!EM44!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F39a3aebe-25a1-4c01-aecb-feeae2e1fec6_1536x672.png" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>If you are learning Slurm, you probably start with a few commands:</p>
<pre><code><code>sbatch job.sh
squeue
scancel &lt;jobid&gt;</code></code></pre><p>It is easy to think of <code>sbatch</code> as simply &#8220;running a job.&#8221;</p>
<p>But that is not really what happens.</p>
<p>When you run:</p>
<pre><code><code>sbatch job.sh</code></code></pre><p>you are submitting a <strong>request</strong> to Slurm.</p>
<p>What happens after that is where things get interesting.</p>
<h2><code>sbatch</code> submits the job</h2><p>Suppose we have a simple script:</p>
<pre><code><code>#!/bin/bash

#SBATCH --job-name=zubair-test
#SBATCH --cpus-per-task=4
#SBATCH --mem=8G
#SBATCH --time=01:00:00

./zubair_application</code></code></pre><p>When we run:</p>
<pre><code><code>sbatch job.sh</code></code></pre><p>Slurm accepts the job request and gives it a job ID.</p>
<p>For example:</p>
<pre><code><code>Submitted batch job 12345</code></code></pre><p>At this point, your application has <strong>not necessarily started</strong>.</p>
<p>The job has simply entered Slurm.</p>
<p>This is one of the most important concepts to understand:</p>
<blockquote><p><strong>Submitting a job is not the same as running a job.</strong></p>
</blockquote><h2>The job enters the scheduling system</h2><p>The Slurm controller now knows about your job.</p>
<p>You can see it with:</p>
<pre><code><code>squeue</code></code></pre><p>You might see:</p>
<pre><code><code>JOBID    PARTITION    NAME    USER    ST   TIME
12345   compute   zubair-test   zubair PD   0:00</code></code></pre><p>The <code>PD</code> state means <strong>pending</strong>.</p>
<p>The job is waiting for an opportunity to run.</p>
<p>But why does it have to wait?</p>
<p>Because Slurm has to make a scheduling decision.</p>
<h2>Slurm looks at the job&#8217;s request</h2><p>The scheduler needs to understand what the job is asking for.</p>
<p>In our example, the job requested:</p>
<ul><li><p>4 CPUs</p>
</li><li><p>8 GB memory</p>
</li><li><p>1 hour of runtime</p>
</li></ul><p>But a real HPC job could request much more:</p>
<pre><code><code>16 CPUs
128 GB memory
2 GPUs
4 hours
specific partition
specific features</code></code></pre><p>Slurm has to determine whether those requirements can be satisfied.</p>
<p>And this is where simply looking at &#8220;free CPUs&#8221; can become misleading.</p>
<p>A cluster might have idle CPUs but still not be able to run your job because of memory, GPU availability, partition limits, reservations, priorities, dependencies or other scheduling rules.</p>
<h2>The scheduler decides when the job can run</h2><p>Slurm&#8217;s scheduler considers the jobs waiting in the system and the resources available on the cluster.</p>
<p>It is not simply doing this:</p>
<blockquote><p>&#8220;There are 4 free CPUs, so run the job.&#8221;</p>
</blockquote><p>Instead, it has to consider the overall scheduling configuration and policies.</p>
<p>For example:</p>
<ul><li><p>Which partition can run the job?</p>
</li><li><p>Does the job have enough priority?</p>
</li><li><p>Are the requested CPUs available?</p>
</li><li><p>Is enough memory available?</p>
</li><li><p>Does the job require GPUs?</p>
</li><li><p>Are there reservations?</p>
</li><li><p>Are there account or QoS restrictions?</p>
</li><li><p>Are other jobs already using the required resources?</p>
</li></ul><p>This is why understanding Slurm requires more than memorising commands.</p>
<p>The commands are the interface.</p>
<p>The scheduler is the system underneath.</p>
<h2>An allocation is created</h2><p>Eventually, Slurm determines that the job can run.</p>
<p>It allocates the requested resources.</p>
<p>For example:</p>
<pre><code><code>Node: compute-05
CPUs: 4
Memory: 8 GB
Time limit: 1 hour</code></code></pre><p>The job changes from:</p>
<pre><code><code>PD</code></code></pre><p>to:</p>
<pre><code><code>R</code></code></pre><p>where <code>R</code> means <strong>running</strong>.</p>
<p>Now the job has an allocation.</p>
<p>This is an important distinction:</p>
<p><strong>The scheduler decides what resources the job gets.</strong></p>
<p>The application then runs inside that allocation.</p>
<h2>The job reaches a compute node</h2><p>The actual application does not normally run on the Slurm controller.</p>
<p>The controller manages the cluster and scheduling decisions.</p>
<p>The job is launched on one or more <strong>compute nodes</strong>.</p>
<p>For example:</p>
<pre><code><code>Slurm Controller
       |
       |
   Scheduler
       |
       |
   Allocation
       |
       |
   compute-05
       |
       |
   Your application</code></code></pre><p>Once the job starts on the compute node, a lot more of the HPC stack becomes involved.</p>
<p>Linux manages the processes.</p>
<p>The CPU and memory topology affects performance.</p>
<p><a href="https://slurm.schedmd.com/cgroups.html">cgroups</a> can control resource usage.</p>
<p>If GPUs are requested, <a href="https://slurm.schedmd.com/gres.html">Slurm&#8217;s GRES configuration</a> and GPU management become relevant.</p>
<p>If the application communicates across nodes, the network becomes part of the picture.</p>
<p>And if it reads or writes large amounts of data, the storage system becomes important.</p>
<h2>This is where HPC gets interesting</h2><p>Consider an MPI application running across 32 nodes.</p>
<p>Slurm has already done its job of allocating resources.</p>
<p>But now the application depends on many other parts of the system working together.</p>
<p>You might have:</p>
<ul><li><p>CPUs and NUMA topology</p>
</li><li><p>memory</p>
</li><li><p>GPUs</p>
</li><li><p>InfiniBand or Ethernet</p>
</li><li><p>RDMA</p>
</li><li><p>MPI</p>
</li><li><p>UCX</p>
</li><li><p>parallel storage</p>
</li><li><p>Linux processes and cgroups</p>
</li></ul><p>So when an HPC application is slow, the problem is not necessarily Slurm.</p>
<p>Slurm may have allocated the resources correctly.</p>
<p>The bottleneck could instead be CPU placement, memory access, network communication, storage IO, GPU utilisation or the application itself.</p>
<p>That is why HPC administration involves understanding how these layers interact.</p>
<h2>From one command to an entire system</h2><p>This is what makes a simple command like:</p>
<pre><code><code>sbatch job.sh</code></code></pre><p>much more interesting than it first appears.</p>
<p>You submit a job.</p>
<p>Slurm records the request.</p>
<p>The scheduler evaluates it.</p>
<p>Resources are allocated.</p>
<p>The job is launched on compute nodes.</p>
<p>Then Linux, CPUs, memory, GPUs, networking, storage and the application all become part of the execution.</p>
<p>So the next time you run:</p>
<pre><code><code>sbatch job.sh</code></code></pre><p>remember that you are not simply &#8220;starting a program.&#8221;</p>
<p>You are asking an entire resource management system to find a place for that program to run.</p>
<p>And understanding that process is one of the foundations of understanding HPC.</p>