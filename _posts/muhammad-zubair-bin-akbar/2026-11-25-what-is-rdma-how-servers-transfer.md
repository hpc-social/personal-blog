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
date: '2026-11-25 17:10:08'
layout: post
original_url: https://hpcpulse.substack.com/p/what-is-rdma-how-servers-transfer
slug: what-is-rdma-how-servers-transfer-data-without-involving-the-cpu
title: What Is RDMA? How Servers Transfer Data Without Involving the CPU
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!w6zK!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6e5e73ba-7686-4a9c-ae08-8cd86844c478_6000x4000.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="971" src="https://substackcdn.com/image/fetch/$s_!w6zK!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6e5e73ba-7686-4a9c-ae08-8cd86844c478_6000x4000.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>Imagine you have two servers working together on a large scientific simulation.</p>
<p>Server A is calculating part of the problem and needs to send a large amount of data to Server B. Server B will use that data to continue the calculation.</p>
<p>This sounds simple. Server A sends the data, the network carries it, and Server B receives it.</p>
<p>But there is something interesting happening behind the scenes.</p>
<p>In traditional networking, the CPU is heavily involved in moving data. It helps process network packets, handles memory operations and manages the communication between applications and the network.</p>
<p>Now imagine doing this millions of times every second across hundreds or thousands of servers.</p>
<p>The CPU starts spending a considerable amount of time managing communication instead of performing the actual computation.</p>
<p>This is where something called <strong>RDMA</strong> comes into the picture.</p>
<h2>First, How Does Traditional Networking Work?</h2><p>Let&#8217;s go back to our two servers.</p>
<p>Server A wants to send some data to Server B using a traditional TCP/IP network.</p>
<p>Here is what happens conceptually.</p>
<ol><li><p>An application on Server A generates some data.</p>
</li><li><p>The CPU prepares the data for transmission.</p>
</li><li><p>The operating system processes the networking operations.</p>
</li><li><p>The network stack prepares packets and sends them through the network interface card.</p>
</li><li><p>Server B receives the packets through its network interface card.</p>
</li><li><p>Its operating system processes the incoming packets.</p>
</li><li><p>The CPU helps move the received data into the application&#8217;s memory.</p>
</li></ol><p>Eventually, the application on Server B can access the data.</p>
<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!z_6d!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd73e6c6c-8aaf-4d5a-a367-f6b9bd0cc2a8_1672x941.png" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="819" src="https://substackcdn.com/image/fetch/$s_!z_6d!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd73e6c6c-8aaf-4d5a-a367-f6b9bd0cc2a8_1672x941.png" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>Notice how many steps involve the CPU and operating system.</p>
<p>The CPU is not necessarily copying every byte itself in every networking implementation, because techniques such as DMA, checksum offloading and kernel bypass can reduce that work.</p>
<p>However, traditional networking generally involves more software processing and CPU overhead than RDMA.</p>
<p>For ordinary applications, this is usually fine.</p>
<p>But HPC environments are different.</p>
<p>Imagine 500 compute nodes running a simulation where every node constantly exchanges data with other nodes. Network communication becomes a major part of the workload.</p>
<p>The more time CPUs spend managing communication, the less time they have available for actual calculations.</p>
<p>Wouldn&#8217;t it be better if the network hardware could handle much of this work directly?</p>
<p>That is exactly the idea behind RDMA.</p>
<h2>So, What Exactly Is RDMA?</h2><p>RDMA stands for <strong>Remote Direct Memory Access</strong>.</p>
<p>The name itself explains quite a lot.</p>
<p>Remote means another server.</p>
<p>Direct means accessing memory without following the traditional operating system networking path for every data transfer.</p>
<p>Memory means the RAM installed in a server.</p>
<p>Access means reading or writing data.</p>
<p>In simple terms, RDMA allows one server to transfer data directly to or from the memory of another server, with minimal CPU involvement on the receiving side.</p>
<p>Instead of asking the receiving CPU to process every incoming packet and move the data into application memory, the network hardware can place the data directly into a registered memory region.</p>
<p>This significantly reduces CPU overhead, memory copies and communication latency.</p>
<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!0RBF!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff2dcc069-95c7-4a55-91a3-b83ea5b7e84b_1672x484.png" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="421" src="https://substackcdn.com/image/fetch/$s_!0RBF!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff2dcc069-95c7-4a55-91a3-b83ea5b7e84b_1672x484.png" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>Think about it this way.</p>
<p>With traditional networking, imagine someone delivering a package to your office reception. The receptionist checks it, processes it and then sends it to your desk.</p>
<p>With RDMA, you have an authorised delivery system that can place the package directly on your desk.</p>
<p>The receptionist does not need to handle every individual delivery.</p>
<p>That is the basic concept.</p>
<h2>How Does RDMA Actually Work?</h2><p>Let&#8217;s return to our two servers.</p>
<p>This time, both servers have RDMA capable network adapters, also known as RNICs.</p>
<p>An RNIC is a Remote Direct Memory Access capable Network Interface Card.</p>
<p>Unlike a standard network interface card, an RNIC has hardware capabilities designed to handle RDMA operations.</p>
<p>Here is how the process works.</p>
<p><strong>Step 1: The application prepares memory</strong></p>
<p>Before transferring data, the application allocates a memory region that will be used for communication.</p>
<p>However, RDMA hardware needs permission to access that memory safely.</p>
<p>This is where memory registration comes in.</p>
<p>The application registers the memory region with the RDMA subsystem. The operating system and RDMA driver arrange the necessary permissions and memory mappings.</p>
<p>You can think of memory registration as giving the network adapter an authorised access pass to a particular area of RAM.</p>
<p><strong>Step 2: The servers establish communication</strong></p>
<p>The two servers need to establish an RDMA communication connection.</p>
<p>They create something called a Queue Pair, commonly known as a QP.</p>
<p>A Queue Pair consists of two queues:</p>
<p>A Send Queue, where outgoing operations are submitted.</p>
<p>A Receive Queue, where incoming receive operations are posted for certain types of RDMA communication.</p>
<p>Think of it as establishing a communication channel between two servers before exchanging data.</p>
<p><strong>Step 3: The sender initiates the transfer</strong></p>
<p>Now Server A wants to send data to Server B.</p>
<p>Its application submits a request to the RDMA interface.</p>
<p>The CPU is still involved in initiating the operation and preparing the necessary information.</p>
<p>But here is the important difference.</p>
<p>Once the operation is submitted, the RDMA network adapter can handle the actual data transfer using its hardware capabilities.</p>
<p><strong>Step 4: The network adapter transfers the data</strong></p>
<p>The RNIC on Server A reads the data from its registered memory and transfers it across the network.</p>
<p>The RNIC on Server B receives the data and can place it directly into the appropriate registered memory region.</p>
<p>The receiving CPU does not need to process every packet or perform the traditional networking work for that transfer.</p>
<p><strong>Step 5: The application is notified</strong></p>
<p>Once the operation completes, the RDMA system can generate a completion notification.</p>
<p>The application can then check the completion queue and continue working with the transferred data.</p>
<p>This is the important part to remember.</p>
<p>RDMA does not mean the CPU disappears completely from networking.</p>
<p>The CPU still manages applications, prepares memory, establishes communication and submits operations.</p>
<p>The difference is that the network hardware handles much of the actual data movement without requiring continuous CPU involvement.</p>
<h2>What Makes RDMA So Fast?</h2><p>You might now be wondering why RDMA is considered such an important technology in HPC.</p>
<p>There are three major reasons.</p>
<p><strong>1. Lower CPU overhead</strong></p>
<p>In traditional networking, the CPU and operating system handle significant networking work.</p>
<p>RDMA moves much of that responsibility to the network hardware.</p>
<p>This allows CPUs to spend more time running scientific applications, simulations and calculations.</p>
<p><strong>2. Lower latency</strong></p>
<p>Latency is the time it takes for data to travel from one point to another.</p>
<p>In HPC, even small communication delays can become important when thousands of processes are constantly exchanging information.</p>
<p>RDMA reduces software processing overhead, helping applications communicate with much lower latency.</p>
<p><strong>3. Fewer memory copies</strong></p>
<p>Traditional networking can involve multiple data movement operations between application memory, operating system buffers and network buffers.</p>
<p>RDMA can avoid many of these extra copies by allowing the network adapter to access registered memory directly.</p>
<p>Less unnecessary data movement means less overhead.</p>
<p>Together, these advantages make RDMA particularly useful for workloads that require frequent and fast communication between servers.</p>
<h2>Where Does InfiniBand Fit Into All This?</h2><p>If you work with HPC infrastructure, you have probably heard about InfiniBand.</p>
<p>You might also have come across terms such as RoCE and iWARP.</p>
<p>These are technologies associated with RDMA communication.</p>
<p>Let&#8217;s understand the relationship.</p>
<p><strong>InfiniBand</strong></p>
<p>InfiniBand is a high performance networking technology widely used in HPC clusters and AI infrastructure.</p>
<p>It supports RDMA natively and is designed for high bandwidth, low latency communication.</p>
<p>You will commonly find InfiniBand in environments where compute nodes need to exchange large amounts of data efficiently.</p>
<p><strong>RoCE</strong></p>
<p>RoCE stands for RDMA over Converged Ethernet.</p>
<p>It allows RDMA operations to run over Ethernet networks instead of requiring a native InfiniBand fabric.</p>
<p>This makes it possible to use RDMA capabilities within Ethernet based infrastructure.</p>
<p><strong>iWARP</strong></p>
<p>iWARP is another technology that enables RDMA over TCP/IP networks.</p>
<p>Unlike RoCE, which commonly uses UDP and requires suitable network configuration, iWARP uses TCP for transport.</p>
<p>All three provide ways to use RDMA, but they differ in their underlying network technologies and deployment requirements.</p>
<h2>Why Is RDMA Important in HPC?</h2><p>Let&#8217;s imagine a cluster containing 100 compute nodes.</p>
<p>Each node is running part of a large scientific simulation.</p>
<p>The application is divided across multiple nodes, and each node needs to exchange information with the others to complete the calculation.</p>
<p>For example, one node might calculate a particular section of a simulation while another node calculates a neighbouring section.</p>
<p>They constantly exchange information to keep the overall simulation moving forward.</p>
<p>This communication is essential.</p>
<p>If the network becomes a bottleneck, the compute nodes might spend more time waiting for data instead of performing calculations.</p>
<p>This is where RDMA makes a difference.</p>
<p>It reduces communication overhead and allows compute nodes to exchange information more efficiently.</p>
<p>RDMA is particularly useful with MPI, or Message Passing Interface, which is widely used in distributed HPC applications.</p>
<p>For example, OpenMPI can use RDMA capable network transports through components such as UCX.</p>
<p>This allows MPI applications to take advantage of high performance networking technologies such as InfiniBand.</p>
<p>RDMA is also important in modern AI infrastructure.</p>
<p>Training large AI models often involves multiple GPUs distributed across several servers.</p>
<p>These GPUs need to exchange large amounts of data during training.</p>
<p>Technologies such as NVIDIA GPUDirect RDMA can allow supported network adapters to transfer data directly between network hardware and GPU memory, reducing unnecessary CPU and system memory involvement.</p>
<p>This is one of the reasons high performance networking is so important in modern AI clusters.</p>
<h2>What Happens When RDMA Has a Problem?</h2><p>Now let&#8217;s look at this from a practical infrastructure support perspective.</p>
<p>Imagine you have an HPC cluster using InfiniBand and RDMA.</p>
<p>Everything is working perfectly, and users are running MPI jobs across multiple compute nodes.</p>
<p>Suddenly, users start reporting that their applications are running slower than usual.</p>
<p>Some jobs take longer to complete, while others fail during communication between nodes.</p>
<p>What could be happening?</p>
<p>There are several possibilities.</p>
<p><strong>Network interface problems</strong></p>
<p>An RDMA capable network adapter might have errors, link issues or configuration problems.</p>
<p><strong>InfiniBand fabric issues</strong></p>
<p>Problems with switches, links or fabric connectivity can affect communication between compute nodes.</p>
<p><strong>RDMA configuration problems</strong></p>
<p>Incorrect RDMA configuration, driver issues or incompatible software components can prevent applications from using the expected communication path.</p>
<p><strong>UCX or MPI issues</strong></p>
<p>If applications use UCX or OpenMPI, configuration problems or incompatible versions can affect RDMA communication.</p>
<p><strong>Memory registration problems</strong></p>
<p>RDMA depends on registered memory regions. If an application encounters problems registering or accessing memory, communication operations may fail.</p>
<p>From an administrator&#8217;s perspective, this is why understanding the relationship between RDMA, InfiniBand, UCX and MPI is important.</p>
<p>A problem that appears to be an application performance issue might actually be related to the underlying network communication.</p>
<h2>A Few Commands Worth Knowing</h2><p>If you are working with an InfiniBand based HPC environment, these commands can help you understand the network and RDMA setup.</p>
<p><strong>Check InfiniBand devices:</strong></p>
<pre><code><code>ibstat</code></code></pre><p>Displays information about InfiniBand devices, ports and their states.</p>
<p><strong>Check available RDMA devices:</strong></p>
<pre><code><code>rdma dev show</code></code></pre><p>Displays RDMA devices available on the server.</p>
<p><strong>Check RDMA link information:</strong></p>
<pre><code><code>rdma link show</code></code></pre><p>Displays RDMA link information and associated states.</p>
<p><strong>Check InfiniBand port counters:</strong></p>
<pre><code><code>perfquery</code></code></pre><p>Displays performance and error counters for an InfiniBand port.</p>
<p><strong>Check UCX configuration:</strong></p>
<pre><code><code>ucx_info -d</code></code></pre><p>Displays available UCX transport devices and capabilities.</p>
<p>These commands are useful starting points when investigating RDMA and InfiniBand connectivity.</p>
<h2>Final Thoughts</h2><p>RDMA is one of those technologies that becomes much easier to understand when you look at the problem it was designed to solve.</p>
<p>Traditional networking requires considerable software involvement when servers exchange data. This works well for many applications but in HPC environments, where thousands of processes communicate continuously, that overhead can become significant.</p>
<p>RDMA changes the approach.</p>
<p>It allows network adapters to move data directly between registered memory regions, reducing CPU involvement, avoiding unnecessary memory copies and lowering communication latency.</p>
<p>The CPU still has an important role but it no longer needs to manage every part of the data transfer.</p>
<p>And that is what makes RDMA so valuable in modern HPC and AI infrastructure.</p>
<p><strong>The next time you hear someone talking about InfiniBand, UCX or RDMA in an HPC environment, remember one simple idea: the goal is not just to transfer data faster, but to make the entire process more efficient by reducing the work required from the CPU.</strong></p>