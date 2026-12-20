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
date: '2026-09-30 18:38:18'
layout: post
original_url: https://hpcpulse.substack.com/p/why-does-hpc-need-infiniband
slug: why-does-hpc-need-infiniband-
title: Why Does HPC Need InfiniBand?
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!u82B!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2fdca0d6-887c-4c7a-9cad-fdaf577218e2_1200x1600.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="1600" src="https://substackcdn.com/image/fetch/$s_!u82B!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2fdca0d6-887c-4c7a-9cad-fdaf577218e2_1200x1600.jpeg" width="1200" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>When people first learn about HPC clusters, they often notice something unusual.</p>
<p>The compute nodes don&#8217;t just have Ethernet.</p>
<p>Many HPC clusters also have <strong>InfiniBand</strong>.</p>
<p>So a natural question is:</p>
<p><strong>Why?</strong></p>
<p>If Ethernet already connects computers together, why do HPC clusters need another network?</p>
<p>The answer becomes clearer when you look at what HPC applications actually do.</p>
<h2>HPC applications communicate a lot</h2><p>Consider an MPI application running across 32 compute nodes.</p>
<p>The application may constantly exchange data between those nodes.</p>
<p>For example:</p>
<pre><code><code>Node 1  &lt;----&gt;  Node 2
  &#8597;              &#8597;
Node 3  &lt;----&gt;  Node 4</code></code></pre><p>The application isn&#8217;t just sending an occasional file or SSH connection.</p>
<p>The compute nodes can be communicating continuously while the application is running.</p>
<p>That makes network performance extremely important.</p>
<h2>It&#8217;s not just about bandwidth</h2><p>A common first thought is:</p>
<blockquote><p>&#8220;Just give the cluster a faster network.&#8221;</p>
</blockquote><p>But HPC networking is about more than bandwidth.</p>
<p>Two important factors are:</p>
<p><strong>Bandwidth</strong></p>
<p>How much data can be transferred per second.</p>
<p><strong>Latency</strong></p>
<p>How long it takes for a message to travel between nodes.</p>
<p>For many HPC workloads, both matter.</p>
<p>A network can have high bandwidth but still have latency that isn&#8217;t ideal for tightly coupled workloads.</p>
<h2>Where InfiniBand comes in</h2><p>InfiniBand was designed for high performance communication.</p>
<p>It provides:</p>
<ul><li><p>High bandwidth</p>
</li><li><p>Low latency</p>
</li><li><p>RDMA</p>
</li><li><p>Efficient communication between nodes</p>
</li></ul><p>One particularly important feature is <strong>RDMA</strong>.</p>
<p>RDMA allows data to be transferred directly between the memory of different systems with minimal involvement from the CPU and operating system.</p>
<p>That can reduce overhead during communication.</p>
<h2>Why does that matter?</h2><p>Imagine an MPI application running across hundreds of nodes.</p>
<p>The application might repeatedly exchange relatively small messages between processes.</p>
<p>If every communication requires significant CPU and operating-system involvement, that overhead can become important.</p>
<p>With technologies such as RDMA, the network can handle communication more efficiently.</p>
<p>This is one reason high performance networks are so important in HPC.</p>
<h2>InfiniBand isn&#8217;t the only option</h2><p>InfiniBand isn&#8217;t the only technology used for HPC networking.</p>
<p>You can also find:</p>
<ul><li><p>High speed Ethernet</p>
</li><li><p>RoCE</p>
</li><li><p>Other specialised interconnects</p>
</li></ul><p>Modern Ethernet can provide very high performance, and technologies such as <strong>RoCE</strong> can provide RDMA capabilities over Ethernet.</p>
<p>So the question isn&#8217;t simply:</p>
<blockquote><p>&#8220;InfiniBand or Ethernet?&#8221;</p>
</blockquote><p>It&#8217;s really about what the workload and cluster architecture require.</p>
<h2>The bigger picture</h2><p>An HPC cluster is a collection of computers working together.</p>
<p>The CPUs do the computation.</p>
<p>The memory holds the data being processed.</p>
<p>The storage provides the data.</p>
<p>And the network allows the nodes to communicate.</p>
<p>If the application spends a lot of time waiting for data from another node, having powerful CPUs won&#8217;t solve the problem.</p>
<p>The network becomes part of the application&#8217;s performance.</p>
<p>That&#8217;s why HPC networking is such an important part of cluster design.</p>
<p>And that&#8217;s also why you&#8217;ll often hear technologies such as:</p>
<p><strong>InfiniBand &#8594; RDMA &#8594; MPI &#8594; UCX</strong></p>
<p>when talking about HPC communication.</p>
<p>Understanding how these pieces fit together is much more useful than simply knowing that &#8220;HPC uses InfiniBand.&#8221;</p>