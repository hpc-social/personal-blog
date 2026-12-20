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
date: '2026-10-04 15:30:38'
layout: post
original_url: https://hpcpulse.substack.com/p/why-more-cpu-cores-dont-always-make
slug: why-more-cpu-cores-don-t-always-make-an-hpc-application-faster
title: Why More CPU Cores Don’t Always Make an HPC Application Faster
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!eiwx!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9727bf4f-bbe0-46d9-960e-00e75682dd75_5184x3456.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="971" src="https://substackcdn.com/image/fetch/$s_!eiwx!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9727bf4f-bbe0-46d9-960e-00e75682dd75_5184x3456.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>If 1 CPU can run a program, then 8 CPUs should make it much faster.</p>
<p>Right?</p>
<p>Not necessarily.</p>
<p>This is one of the first things that can be surprising when learning HPC.</p>
<p>We can keep adding CPU cores to a system, but that does not mean an application will keep getting proportionally faster.</p>
<p>The reason comes down to <strong>parallelism</strong>.</p>
<h2>Not every part of a program can run in parallel</h2><p>Imagine an application that takes 100 seconds to run on one CPU.</p>
<p>Suppose:</p>
<ul><li><p>80 seconds can be parallelised</p>
</li><li><p>20 seconds must run sequentially</p>
</li></ul><p>The 80 second part can use multiple CPU cores.</p>
<p>But the 20 second part still has to run one step after another.</p>
<p>So even if we give the application 100 CPU cores, that sequential portion doesn&#8217;t magically disappear.</p>
<p>This is the basic idea behind <strong>Amdahl&#8217;s Law</strong>.</p>
<h2>What happens as we add more cores?</h2><p>Imagine the application running on:</p>
<pre><code><code>1 core   &#8594; 100 seconds
2 cores  &#8594; 60 seconds
4 cores  &#8594; 40 seconds
8 cores  &#8594; 30 seconds
16 cores &#8594; 25 seconds
32 cores &#8594; 23 seconds</code></code></pre><p>We&#8217;re adding more and more CPU cores.</p>
<p>But the improvement gets smaller.</p>
<p>Why?</p>
<p>Because eventually the parts of the application that cannot be parallelised become the limiting factor.</p>
<p>The application has reached a point where adding more CPUs provides very little benefit.</p>
<h2>The problem isn&#8217;t always the CPU</h2><p>This is an important idea in HPC.</p>
<p>When an application doesn&#8217;t scale well, the CPU may not be the problem.</p>
<p>The application might be waiting for:</p>
<ul><li><p>Memory</p>
</li><li><p>Network communication</p>
</li><li><p>Storage I/O</p>
</li><li><p>Synchronisation between processes</p>
</li><li><p>Locks</p>
</li><li><p>Other processes</p>
</li></ul><p>For example, imagine an MPI application running across many compute nodes.</p>
<p>Each process may need to exchange data with other processes.</p>
<p>Adding more nodes gives you more CPUs, but it also means more communication between them.</p>
<p>At some point, the communication overhead can start becoming significant.</p>
<p>You have more computing resources, but you are spending more time coordinating them.</p>
<h2>Strong scaling vs weak scaling</h2><p>This leads to two important HPC concepts.</p>
<p><strong>Strong scaling</strong> asks:</p>
<blockquote><p>How much faster can I solve the same problem by adding more resources?</p>
</blockquote><p>For example:</p>
<pre><code><code>Same problem
     &#8595;
8 cores &#8594; 16 cores &#8594; 32 cores &#8594; 64 cores</code></code></pre><p>Ideally, the runtime keeps decreasing.</p>
<p>But eventually the speedup usually becomes smaller.</p>
<p><strong>Weak scaling</strong> asks something different:</p>
<blockquote><p>Can I solve a larger problem by adding more resources while keeping the workload per resource roughly the same?</p>
</blockquote><p>For example:</p>
<pre><code><code>8 cores   &#8594; small problem
16 cores  &#8594; larger problem
32 cores  &#8594; even larger problem</code></code></pre><p>Both are important ways of understanding HPC application performance.</p>
<h2>More cores can even make things worse</h2><p>This can sound strange, but adding resources can sometimes reduce efficiency.</p>
<p>Imagine 16 processes constantly exchanging data.</p>
<p>Now increase that to 128 processes.</p>
<p>There are many more processes that may need to communicate and synchronise.</p>
<p>If the application&#8217;s communication pattern doesn&#8217;t scale well, the additional resources can create more overhead than useful computation.</p>
<p>The CPUs aren&#8217;t necessarily doing more useful work.</p>
<p>They may be spending more time waiting.</p>
<h2>This is why benchmarking matters</h2><p>You cannot determine how well an HPC application will scale simply by looking at the number of CPU cores in a server.</p>
<p>You need to test it.</p>
<p>For example:</p>
<pre><code><code>1 node   &#8594; 100 seconds
2 nodes  &#8594; 55 seconds
4 nodes  &#8594; 32 seconds
8 nodes  &#8594; 25 seconds
16 nodes &#8594; 23 seconds</code></code></pre><p>The application is scaling.</p>
<p>But not linearly.</p>
<p>Doubling the resources does not always halve the runtime.</p>
<p>That is normal for many real world HPC applications.</p>
<h2>The goal isn&#8217;t always maximum CPU usage</h2><p>Another important lesson is that <strong>100% CPU utilisation doesn&#8217;t automatically mean an application is scaling well</strong>.</p>
<p>An application could be using every CPU core while spending significant time waiting for memory, communicating with other processes or performing synchronisation.</p>
<p>This is why HPC performance analysis looks at much more than CPU utilisation.</p>
<p>You may need to investigate:</p>
<ul><li><p>CPU utilisation</p>
</li><li><p>Memory bandwidth</p>
</li><li><p>NUMA behaviour</p>
</li><li><p>Network traffic</p>
</li><li><p>MPI communication</p>
</li><li><p>Storage I/O</p>
</li><li><p>Process placement</p>
</li><li><p>CPU affinity</p>
</li></ul><p>The bottleneck can move as you add resources.</p>
<h2>So how many CPU cores should you use?</h2><p>There isn&#8217;t one answer.</p>
<p>The right number depends on the application.</p>
<p>For some workloads:</p>
<pre><code><code>8 cores &#8594; good scaling
16 cores &#8594; better
32 cores &#8594; better
64 cores &#8594; little additional benefit</code></code></pre><p>For another application, 64 or 128 cores might still provide excellent scaling.</p>
<p>This is why HPC systems don&#8217;t simply try to give every application as many CPUs as possible.</p>
<p>The goal is to use the resources <strong>efficiently</strong>.</p>
<h2>The bigger HPC lesson</h2><p>HPC isn&#8217;t simply about having more CPUs.</p>
<p>It&#8217;s about using parallel resources effectively.</p>
<p>A well designed application can divide a large problem across many CPU cores or nodes and achieve significant speedup.</p>
<p>But parallelism has limits.</p>
<p>Sequential work, communication, synchronisation, memory bandwidth and I/O can all become bottlenecks.</p>
<p>So the next time someone says:</p>
<blockquote><p>&#8220;This server has twice as many CPU cores, so the application should be twice as fast.&#8221;</p>
</blockquote><p>The better question is:</p>
<p><strong>&#8220;Does the application scale?&#8221;</strong></p>
<p>That&#8217;s one of the fundamental questions in HPC performance.</p>
<p>And sometimes, the answer is:</p>
<p><strong>not as much as you might expect.</strong></p>