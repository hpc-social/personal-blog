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
date: '2026-10-16 16:10:08'
layout: post
original_url: https://hpcpulse.substack.com/p/5-slurm-configuration-parameters
slug: 5-slurm-configuration-parameters-that-shape-your-hpc-cluster
title: 5 Slurm Configuration Parameters That Shape Your HPC Cluster
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!NZus!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4c98b563-3530-428a-b4d6-2525e9decca4_1536x672.png" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="637" src="https://substackcdn.com/image/fetch/$s_!NZus!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4c98b563-3530-428a-b4d6-2525e9decca4_1536x672.png" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>When building an HPC cluster, we often focus on compute nodes, CPUs, RAM, GPUs, networking and storage.</p>
<p>But there is another important part of the design: <strong>how Slurm manages those resources.</strong></p>
<p>A cluster might have hundreds of CPU cores and several GPUs, but how effectively users access those resources depends partly on how Slurm is configured.</p>
<p>Let&#8217;s explore five important configuration areas in <code>slurm.conf</code> and understand their impact on an HPC environment.</p>
<h2>1. <code>SelectType</code> and <code>SelectTypeParameters</code></h2><p>These parameters control how Slurm selects resources and allocates them to jobs.</p>
<p>For example:</p>
<pre><code><code>SelectType=select/cons_tres
SelectTypeParameters=CR_Core</code></code></pre><p><code>select/cons_tres</code> allows Slurm to track and allocate consumable resources, such as CPUs, memory and GPUs when configured appropriately.</p>
<p><code>SelectTypeParameters</code> determines the granularity at which resources are allocated. For example, <code>CR_Core</code> allocates resources at the CPU core level, while <code>CR_CPU</code> allocates at the CPU level as Slurm defines it. <code>CR_Socket</code> allocates at socket granularity, and <code>CR_Memory</code> focuses on memory as a consumable resource. The choice affects how precisely resources can be allocated and shared, potentially influencing resource utilisation and job placement.</p>
<p><strong>Infrastructure impact:</strong> This setting affects how compute node resources are shared between jobs. The best option depends on the CPU topology, workload requirements and intended allocation policy.</p>
<p><strong>Technical note:</strong> <code>CR_CPU</code>, <code>CR_Core</code> and <code>CR_Socket</code> are not interchangeable on every system. Their effects depend on the CPU topology and Slurm configuration. <code>CR_Memory</code> is a memory focused allocation option, not simply another CPU allocation granularity. Supported combinations also depend on the selected resource plugin and Slurm version, so check the documentation for your installed version before changing production settings.</p>
<h2>2. <code>PriorityWeight</code> and Job Scheduling Priority</h2><p>When multiple jobs are waiting in the queue, Slurm needs to determine their scheduling priorities.</p>
<p>With multifactor priority scheduling, administrators can assign weights to different factors that influence job priority.</p>
<p>For example:</p>
<pre><code><code>PriorityType=priority/multifactor
PriorityWeightAge=1000
PriorityWeightFairshare=10000
PriorityWeightJobSize=100</code></code></pre><p>Here, the weights determine how much the corresponding factors contribute to a job&#8217;s priority.</p>
<ul><li><p><code>PriorityWeightAge</code> gives weight to how long a job has been waiting.</p>
</li><li><p><code>PriorityWeightFairshare</code> gives weight to fairshare usage, helping account for how much cluster resources users or projects have consumed.</p>
</li><li><p><code>PriorityWeightJobSize</code> gives weight to job size.</p>
</li></ul><p>Why does this matter?</p>
<p>Imagine a research cluster shared by several teams. One team regularly submits large simulations, while another runs many smaller jobs.</p>
<p>Priority weights help administrators influence how waiting time, resource usage and job size affect scheduling decisions.</p>
<p><strong>Infrastructure impact:</strong> Priority policies influence how users access shared compute capacity and can help balance competing workloads. They do not create additional resources or guarantee that a particular job runs first. Actual scheduling also depends on available resources, job constraints, reservations, QoS and other policies.</p>
<p>The weights should reflect the cluster&#8217;s operational goals rather than being chosen arbitrarily.</p>
<h2>3. <code>PartitionName</code></h2><p>A partition is a group of compute nodes that Slurm makes available under a particular set of scheduling policies.</p>
<p>For example:</p>
<pre><code><code>PartitionName=cpu Nodes=cpu[01-08] \
    Default=YES MaxTime=24:00:00 State=UP

PartitionName=gpu Nodes=gpu[01-04] \
    Default=NO MaxTime=48:00:00 State=UP</code></code></pre><p>In this example, the cluster has two partitions:</p>
<ul><li><p><code>cpu</code>: eight CPU compute nodes.</p>
</li><li><p><code>gpu</code>: four GPU compute nodes.</p>
</li></ul><p>A user can submit a job to the GPU partition with:</p>
<pre><code><code>sbatch --partition=gpu job.sh</code></code></pre><p>Why not put every node into one partition?</p>
<p>Different workloads have different requirements. A simulation might need many CPU cores, while an AI workload might require GPUs. Some applications need large amounts of RAM, and others have shorter execution times.</p>
<p>Partitions allow administrators to organise resources and apply different scheduling limits to different groups of nodes.</p>
<p><strong>Infrastructure impact:</strong> Partition design influences which types of compute nodes are needed, how workloads are separated and how resources are made available to users.</p>
<p>A partition does not automatically guarantee a particular performance level or priority. Those behaviours depend on the wider scheduling configuration and policies.</p>
<h2>4. <code>MaxTime</code></h2><p>Jobs can run for seconds, hours or several days. Slurm needs a way to limit how long a job is allowed to run.</p>
<p>For example:</p>
<pre><code><code>PartitionName=cpu Nodes=cpu[01-08] \
    Default=YES MaxTime=24:00:00 State=UP</code></code></pre><p><code>MaxTime=24:00:00</code> sets the maximum permitted job duration for this partition to 24 hours.</p>
<p>A job requesting a longer duration than the partition allows will not be accepted with that request.</p>
<p>Why does this matter?</p>
<p>Imagine a cluster used by two groups:</p>
<ul><li><p>Interactive users running short tests.</p>
</li><li><p>Researchers running simulations that take several days.</p>
</li></ul><p>Administrators could create separate partitions with different maximum durations, allowing short jobs to use one pool and longer jobs to use another.</p>
<p><strong>Infrastructure impact:</strong> Runtime limits influence how administrators organise compute resources and balance job throughput against long running workloads.</p>
<p>However, a shorter <code>MaxTime</code> does not automatically make jobs finish faster or guarantee shorter queue times. Actual scheduling behaviour depends on resource availability, priority, backfill and other policies.</p>
<h2>5. Accounting and Quality of Service (QoS)</h2><p>An HPC cluster often serves multiple research teams, departments or projects. Administrators need to understand resource usage and control how resources are shared.</p>
<p>Two important concepts are <strong>accounting</strong> and <strong>Quality of Service</strong>.</p>
<p>An accounting configuration might include:</p>
<pre><code><code>AccountingStorageType=accounting_storage/slurmdbd
AccountingStorageHost=headnode</code></code></pre><p>These settings tell Slurm to use SlurmDBD for accounting data, with the accounting service hosted at <code>headnode</code> in this example. SlurmDBD must be installed and configured separately.</p>
<p>Accounting records help administrators answer questions such as:</p>
<ul><li><p>Which users and projects consume the most compute time?</p>
</li><li><p>How much CPU or GPU time has a research team used?</p>
</li><li><p>Which jobs failed, and how long did they run?</p>
</li></ul><p>QoS policies can apply limits to jobs and allocations or influence their scheduling priority. For example, a research cluster might define a QoS that limits the number of running jobs or the resources a user can consume.</p>
<p>These policies are configured separately using Slurm&#8217;s accounting tools, such as <code>sacctmgr</code>, along with the relevant associations and QoS settings.</p>
<p><strong>Infrastructure impact:</strong> Accounting and QoS help administrators govern shared capacity, monitor demand and identify whether additional CPU nodes, GPU nodes or high memory nodes may be needed.</p>
<p>Accounting alone does not automatically enforce every usage limit. The relevant limits and policies must be configured explicitly.</p>
<h2>Bringing it all together</h2><p>These configuration areas address different parts of cluster management:</p>
<ul><li><p><code>SelectType</code> and <code>SelectTypeParameters</code> determine how resources are selected and allocated.</p>
</li><li><p><code>PriorityWeight</code> settings influence how pending jobs are ranked.</p>
</li><li><p><code>PartitionName</code> organises compute resources into scheduling pools.</p>
</li><li><p><code>MaxTime</code> controls permitted job duration.</p>
</li><li><p>Accounting and QoS support usage visibility and resource governance.</p>
</li></ul><p>Consider an HPC cluster serving both AI researchers and traditional simulation users. The administrator may need GPU nodes, high memory nodes, separate partitions, suitable allocation policies and accounting controls.</p>
<p>Slurm cannot replace good infrastructure design. However, its configuration helps ensure that available resources are allocated according to the cluster&#8217;s requirements and policies.</p>
<p><strong>The key takeaway:</strong> Understanding Slurm configuration is not just about making jobs run. It is about designing an HPC environment that allocates resources effectively, supports different workloads and can grow as demand changes.</p>