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
date: '2026-11-22 16:01:44'
layout: post
original_url: https://hpcpulse.substack.com/p/infiniband-troubleshooting-explained
slug: infiniband-troubleshooting-explained-using-ibqueryerrors-to-identify-network-problems
title: InfiniBand Troubleshooting Explained- Using ibqueryerrors to Identify Network
  Problems
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!yk6K!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F29f8ddca-556d-4324-b360-fb5091f3d10a_5105x2666.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="760" src="https://substackcdn.com/image/fetch/$s_!yk6K!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F29f8ddca-556d-4324-b360-fb5091f3d10a_5105x2666.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<h2>Introduction</h2><p>Imagine submitting an MPI job to an HPC cluster. It starts normally, but something does not feel right.</p>
<p>A job that usually finishes in 20 minutes is now taking 45 minutes. Some MPI ranks appear to be waiting for others. Another job occasionally fails with communication errors. You check CPU and memory utilisation, but nothing looks unusual.</p>
<p>Could the problem be the InfiniBand network?</p>
<p>InfiniBand is designed to provide high bandwidth and low latency communication between compute nodes. It is widely used in HPC environments because applications such as MPI depend on fast communication between nodes.</p>
<p>However, even a high performance network can experience problems. A damaged cable, a faulty transceiver, a problematic switch port or other physical and network issues can affect communication.</p>
<p>The difficult part is that these problems are not always obvious. A node might remain online, network interfaces might show an active link, and jobs might still run. Yet performance can be significantly affected.</p>
<p>This is where InfiniBand diagnostic tools become useful.</p>
<p>In this article, we will look at one particularly useful tool called <code>ibqueryerrors</code>. We will understand what it does, what different errors mean, what symptoms users might experience and how an HPC administrator can investigate potential network problems.</p>
<h2>First, what is InfiniBand?</h2><p>Before looking at the troubleshooting commands, let&#8217;s understand what we are troubleshooting.</p>
<p>In a typical HPC cluster, multiple compute nodes work together to complete a computational task.</p>
<p>For example, imagine an application running across four compute nodes:</p>
<p>Node 1<br />Node 2<br />Node 3<br />Node 4</p>
<p>Each node performs part of the calculation. However, they also need to exchange information with one another.</p>
<p>An MPI application might frequently send and receive data between nodes. If communication becomes slow, the entire application can become slower, even when the processors have plenty of available resources.</p>
<p>InfiniBand provides a high speed network for this communication.</p>
<p>A simplified InfiniBand setup includes:</p>
<p><strong>Host Channel Adapter (HCA):</strong> The network adapter installed in a compute server. It connects the server to the InfiniBand fabric.</p>
<p><strong>InfiniBand cable or transceiver:</strong> The physical connection between the server and the switch.</p>
<p><strong>InfiniBand switch:</strong> Connects multiple compute nodes and forwards network traffic between them.</p>
<p><strong>Subnet Manager:</strong> Manages the InfiniBand fabric, including discovering devices and configuring routes.</p>
<p>Think of an InfiniBand fabric as a road network connecting different buildings. The compute nodes are the buildings, the cables are the roads, and the switches are the junctions.</p>
<p>If a road develops a problem, traffic might slow down or become disrupted. Similarly, a problem with an InfiniBand link can affect communication between compute nodes.</p>
<h2>What happens when an InfiniBand link develops errors?</h2><p>InfiniBand links continuously exchange data. During transmission, the hardware monitors the integrity of the communication.</p>
<p>If something goes wrong, the hardware can detect errors and update its counters.</p>
<p>These counters help administrators understand what is happening on the network.</p>
<p>For example, a cable or transceiver problem might cause physical transmission errors. The link may attempt to recover automatically. If recovery fails, the link could go down.</p>
<p>The important point is that not every error immediately causes a network outage.</p>
<p>Some errors can occur while the link remains operational. This is why an administrator might see a node online even though its network connection is experiencing problems.</p>
<h2>What would an HPC user actually experience?</h2><p>This is one of the most important parts of troubleshooting.</p>
<p>Users do not normally see InfiniBand counters. They experience the impact on their applications.</p>
<p>Here are some possible symptoms.</p>
<h3>1. MPI jobs taking longer than usual</h3><p>Imagine running an MPI application across eight compute nodes.</p>
<p>Previously, the application completed in 30 minutes. Now it takes 50 minutes, even though the CPU utilisation and memory consumption appear similar.</p>
<p>One possible explanation is that communication between nodes has become slower.</p>
<p>MPI applications frequently exchange data between ranks. If communication is delayed, some ranks may spend more time waiting for messages instead of performing calculations.</p>
<p>This can reduce overall application performance.</p>
<p>However, slow MPI jobs can also result from application behaviour, CPU imbalance, storage delays or other network issues. InfiniBand errors are one possibility to investigate, not an automatic explanation.</p>
<h3>2. MPI jobs hanging or waiting for communication</h3><p>Another possible symptom is an MPI job that appears to stop making progress.</p>
<p>For example, several MPI ranks might be waiting for data from another rank.</p>
<p>If communication between two nodes is disrupted, the application might experience delays or fail to complete a communication operation.</p>
<p>From the user&#8217;s perspective, the job may appear stuck.</p>
<p>The actual cause could be an application deadlock, an MPI problem or a network issue. Network counters and application logs help narrow down the possibilities.</p>
<h3>3. Inconsistent application performance</h3><p>Sometimes the problem is not permanent.</p>
<p>A job might run normally today but become significantly slower tomorrow. Another job using the same compute nodes might perform differently.</p>
<p>This can happen when a network link experiences intermittent errors or recovery events.</p>
<p>For example, a physical connection might work most of the time but occasionally experience errors that require the link to recover.</p>
<p>The network remains available, but communication performance becomes inconsistent.</p>
<h3>4. MPI communication errors or job failures</h3><p>In more serious situations, network problems can cause communication failures.</p>
<p>Users might see MPI errors, connection failures, communication timeouts or jobs terminating unexpectedly.</p>
<p>The exact error message depends on the MPI implementation, communication library and nature of the failure.</p>
<p>For example, an application using Open MPI and UCX may report communication or transport errors if the underlying connection becomes unavailable.</p>
<p>It is important not to assume that every UCX error is caused by InfiniBand. Configuration mismatches, software problems and other issues can produce similar symptoms.</p>
<h3>5. A compute node becoming unavailable</h3><p>If an InfiniBand link goes down completely, communication through that connection may no longer be possible.</p>
<p>Depending on the cluster configuration and application, this can result in failed jobs, unreachable nodes or communication failures.</p>
<p>The compute node itself might still be accessible through its Ethernet management network. This is another reason why an administrator should not assume that an accessible server has a healthy InfiniBand connection.</p>
<h2>Introducing ibqueryerrors</h2><p>Now that we understand the symptoms, let&#8217;s look at the tool.</p>
<p><code>ibqueryerrors</code> is an InfiniBand diagnostic utility that queries and reports port error counters across an InfiniBand fabric.</p>
<p>It is part of the <code>infiniband-diags</code> utilities.</p>
<p>Rather than checking only one network interface, it can examine ports across the fabric and report counters that exceed their configured thresholds.</p>
<p>By default, the threshold is zero. This means counters with nonzero values can appear in the output.</p>
<p>This makes it useful when investigating a suspected network problem because it can help identify which ports are reporting errors.</p>
<p>It can also report additional port and link information, helping an administrator identify the devices involved.</p>
<p>One important thing to understand:</p>
<p><strong>ibqueryerrors identifies counters that deserve investigation. It does not automatically tell you the root cause.</strong></p>
<p>A reported error might be related to a physical connection, a switch port, a network adapter or another condition. Further investigation is needed.</p>
<h2>Installing and checking ibqueryerrors</h2><p>On a RHEL based system, the utility is generally provided by the <code>infiniband-diags</code> package.</p>
<p>You can check whether it is installed:</p>
<pre><code><code>rpm -q infiniband-diags</code></code></pre><p>If it is not installed, install it using your configured package repositories:</p>
<pre><code><code>sudo dnf install infiniband-diags</code></code></pre><p>Then check whether the command is available:</p>
<pre><code><code>which ibqueryerrors</code></code></pre><p>You should also confirm that the InfiniBand devices are visible:</p>
<pre><code><code>ibstat</code></code></pre><p>The output provides basic information about the local InfiniBand adapter, including its port state and physical link state.</p>
<p>For example, you might see:</p>
<pre><code><code>CA 'mlx5_0'
    CA type: MT4123
    Number of ports: 1
    Port 1:
        State: Active
        Physical state: LinkUp
        Rate: 200</code></code></pre><p>This is an illustrative example. Actual output depends on the hardware and software version.</p>
<p>An active link is a good starting point, but it does not guarantee that the connection is completely free of errors.</p>
<h2>Running ibqueryerrors</h2><p>The basic command is straightforward:</p>
<pre><code><code>ibqueryerrors</code></code></pre><p>The tool queries the fabric and reports port error counters that exceed their thresholds.</p>
<p>You might see output similar to the following:</p>
<pre><code><code># Port info: Lid 12 port 1
SymbolErrorCounter: 15
LinkErrorRecoveryCounter: 3
LinkDownedCounter: 1

# Port info: Lid 18 port 1
PortRcvErrors: 7</code></code></pre><p>The values above are fictional examples to help explain the output. Counter names and formatting can differ between versions.</p>
<p>What does this information tell us?</p>
<p>It tells us that certain ports have recorded errors or recovery events.</p>
<p>For example, the first port has recorded symbol errors, link recovery events and a link down event.</p>
<p>This gives us a starting point for investigating the affected connection.</p>
<p>To include additional information about the ports and their remote connections, you can use:</p>
<pre><code><code>ibqueryerrors -r</code></code></pre><p>The <code>-r</code> option reports port information, including details such as the local port, remote port and link information where available.</p>
<p>This can be particularly useful when trying to understand which devices are connected to a problematic port.</p>
<h2>Understanding the important InfiniBand error counters</h2><p>You do not need to memorise every available counter. However, understanding some of the common ones makes troubleshooting much easier.</p>
<p>Let&#8217;s look at the counters you are most likely to encounter.</p>
<h3>1. SymbolErrorCounter</h3><p>Symbol errors are physical link errors detected during communication.</p>
<p>Think of a cable carrying information between two devices. If the signal is not received correctly, the receiving hardware may detect an error.</p>
<p>Possible causes include:</p>
<p>Poor cable quality, damaged connectors, faulty transceivers or signal integrity problems.</p>
<p>If this counter continues increasing, it deserves investigation.</p>
<p>For example, if a compute node is experiencing slow MPI communication and its connected switch port is also reporting increasing symbol errors, the physical connection becomes a reasonable area to investigate.</p>
<h3>2. LinkErrorRecoveryCounter</h3><p>This counter records how many times the port successfully completed a link error recovery process.</p>
<p>In simple terms, the link experienced a problem and the hardware successfully recovered.</p>
<p>A small historical value does not necessarily indicate a current problem.</p>
<p>However, if the counter continues increasing, it might indicate repeated link instability.</p>
<p>Imagine a network connection that repeatedly loses signal quality and has to recover. Communication may continue, but repeated recovery events can indicate that something is wrong.</p>
<h3>3. LinkDownedCounter</h3><p>This counter records how many times the port failed to recover the link and the link was brought down.</p>
<p>This is more concerning than a simple recovery event.</p>
<p>If the link repeatedly goes down, the connected device might lose InfiniBand connectivity.</p>
<p>Possible causes include physical connection problems, faulty transceivers, switch port issues or hardware problems.</p>
<p>A rising link down counter should be investigated alongside the current port state and switch logs.</p>
<h3>4. PortRcvErrors</h3><p>This counter records packets received with errors.</p>
<p>These can include physical errors, malformed packets and packets discarded because of receive buffer problems.</p>
<p>It is a broader counter, so it does not identify one specific root cause.</p>
<p>If it increases rapidly, investigate the more detailed counters and the affected port.</p>
<h3>5. LocalIntegrityErrors</h3><p>This counter tracks situations where local physical errors exceed a configured threshold.</p>
<p>It can indicate problems with the physical integrity of the link.</p>
<p>If it increases, investigate the connected cable, transceiver, HCA port and switch port.</p>
<h3>6. ExcessiveBufferOverrunErrors</h3><p>This counter is related to receive buffer overruns.</p>
<p>In simple terms, the receiving side cannot handle incoming data within the required flow control conditions.</p>
<p>This can indicate a problem with the link&#8217;s flow control behaviour or buffer handling.</p>
<p>It should not automatically be interpreted as a faulty cable. The surrounding counters and fabric conditions need to be examined.</p>
<h3>7. VL15Dropped</h3><p>VL15 is a special virtual lane used for InfiniBand subnet management traffic.</p>
<p>The VL15 dropped counter records management packets dropped because of resource limitations.</p>
<p>It is not a direct measure of ordinary MPI application traffic.</p>
<p>If this counter increases, it may indicate a management traffic or resource issue that needs separate investigation.</p>
<p>The meaning and significance of counters can vary with hardware and implementation. Always compare the output with the documentation for the installed adapter and switch.</p>
<h2>A practical troubleshooting example</h2><p>Let&#8217;s put everything together.</p>
<p>Imagine users report that MPI jobs running between two compute nodes are taking longer than usual.</p>
<p>The cluster administrator checks CPU utilisation, memory utilisation and storage performance. Nothing obvious appears to explain the slowdown.</p>
<p>The administrator suspects a possible InfiniBand issue.</p>
<p><strong>Step 1: Check the local InfiniBand link</strong></p>
<p>On the affected compute node:</p>
<pre><code><code>ibstat</code></code></pre><p>Confirm that the expected port is active and the physical link is up.</p>
<p>If the port is down, the investigation should start with the link state, physical connection and switch port.</p>
<p><strong>Step 2: Check fabric error counters</strong></p>
<p>Run:</p>
<pre><code><code>ibqueryerrors</code></code></pre><p>Suppose the output shows increasing symbol errors and link recovery events on a port connected to one of the affected nodes.</p>
<p>This gives the administrator a useful lead.</p>
<p><strong>Step 3: Identify the affected port</strong></p>
<p>Run:</p>
<pre><code><code>ibqueryerrors -r</code></code></pre><p>Use the reported LID, port and remote port information to identify the connection.</p>
<p>Remember that the LID is a fabric address, not necessarily the Linux device name or server hostname. You may need the fabric&#8217;s node name mapping or switch management tools to identify the physical device.</p>
<p><strong>Step 4: Check the local hardware counters</strong></p>
<p>On the affected compute node, inspect the available counters:</p>
<pre><code><code>ls /sys/class/infiniband/mlx5_0/ports/1/counters/</code></code></pre><p>You can then check individual values:</p>
<pre><code><code>cat /sys/class/infiniband/mlx5_0/ports/1/counters/symbol_error

cat /sys/class/infiniband/mlx5_0/ports/1/counters/link_error_recovery

cat /sys/class/infiniband/mlx5_0/ports/1/counters/link_downed</code></code></pre><p>The device name and port number will depend on the server hardware.</p>
<p>These counters provide another view of the local adapter&#8217;s port statistics.</p>
<p><strong>Step 5: Compare counter values over time</strong></p>
<p>This is particularly important.</p>
<p>A counter showing 100 errors does not necessarily mean that 100 errors occurred recently.</p>
<p>It might have accumulated over several months.</p>
<p>Record the current values, wait for a suitable interval while the system is experiencing the problem, and check them again.</p>
<p>For example:</p>
<pre><code><code>Initial symbol errors: 100

After 10 minutes: 100</code></code></pre><p>There has been no increase during that interval.</p>
<p>Now consider:</p>
<pre><code><code>Initial symbol errors: 100

After 10 minutes: 450</code></code></pre><p>The counter has increased by 350.</p>
<p>That is much more interesting and deserves further investigation.</p>
<p>You should also compare the timing with the affected jobs and application performance.</p>
<p><strong>Step 6: Investigate the physical connection</strong></p>
<p>Once a problematic port has been identified, the administrator can investigate:</p>
<ul><li><p>The InfiniBand cable and its connectors.</p>
</li><li><p>The transceiver on both ends of the connection.</p>
</li><li><p>The compute node&#8217;s HCA port.</p>
</li><li><p>The connected switch port.</p>
</li><li><p>Switch logs and port counters.</p>
</li><li><p>Firmware and hardware health.</p>
</li></ul><p>If a physical component is suspected, follow the hardware vendor&#8217;s troubleshooting procedure and maintenance process.</p>
<p>Do not replace hardware simply because a historical counter is nonzero.</p>
<h2>Other useful InfiniBand troubleshooting commands</h2><p><code>ibqueryerrors</code> is not the only tool available. A few other utilities can help build a clearer picture.</p>
<p><strong>ibstat</strong></p>
<pre><code><code>ibstat</code></code></pre><p>Displays basic information about the local InfiniBand adapter, including port state, physical state and link rate.</p>
<p><strong>iblinkinfo</strong></p>
<pre><code><code>iblinkinfo</code></code></pre><p>Displays link information across the InfiniBand fabric. It is useful when investigating connectivity and identifying links between devices.</p>
<p><strong>ibnetdiscover</strong></p>
<pre><code><code>ibnetdiscover</code></code></pre><p>Discovers devices and connections in the fabric, helping administrators understand the physical and logical topology.</p>
<p><strong>perfquery</strong></p>
<pre><code><code>perfquery</code></code></pre><p>Queries performance counters for an InfiniBand port. It is useful when investigating individual port statistics.</p>
<p>These tools complement one another. For example, <code>ibqueryerrors</code> can highlight a port with errors, while <code>iblinkinfo</code>and <code>ibnetdiscover</code> can help identify its location within the fabric.</p>
<h2>Important: Not every error counter indicates a fault</h2><p>This is worth emphasising.</p>
<p>A common mistake during InfiniBand troubleshooting is seeing a nonzero counter and immediately assuming that the hardware is faulty.</p>
<p>Many counters are cumulative. They record events over time and may remain nonzero even when the connection is currently healthy.</p>
<p>For example, a link might have experienced a recovery event several weeks ago. The counter will still show that event today.</p>
<p>What matters is understanding the context:</p>
<ul><li><p>Is the counter increasing?</p>
</li><li><p>How quickly is it increasing?</p>
</li><li><p>Is the link currently active?</p>
</li><li><p>Are users reporting performance problems?</p>
</li><li><p>Are multiple related counters increasing?</p>
</li><li><p>Does the connected switch port report similar issues?</p>
</li><li><p>Did the problem begin after a hardware or configuration change?</p>
</li></ul><p>Looking at the overall picture is much more useful than focusing on a single number.</p>
<h2>Final thoughts</h2><p>InfiniBand is a critical part of many HPC environments. When communication between compute nodes becomes unreliable, the impact can extend beyond the network itself.</p>
<p>Users might experience slow MPI jobs, inconsistent application performance, communication delays, hanging jobs or unexpected failures.</p>
<p>For administrators, <code>ibqueryerrors</code> provides a useful starting point for investigating these situations. It helps identify ports reporting errors and gives you a direction for further troubleshooting.</p>
<p>The key is to understand what the counters mean, identify the affected connection and compare counter values over time.</p>
<p>A healthy looking compute node does not always mean a healthy network connection. Sometimes the problem is hidden in the fabric, and knowing how to investigate its counters can save considerable troubleshooting time.</p>
<p>For anyone working with HPC clusters, understanding tools such as <code>ibqueryerrors</code>, <code>ibstat</code>, <code>iblinkinfo</code> and <code>perfquery</code>is a valuable step towards becoming more confident with InfiniBand troubleshooting.</p>
<p><strong>Useful references</strong></p>
<ul><li><p><a href="https://man7.org/linux/man-pages/man8/IBQUERYERRORS.8.html">ibqueryerrors manual</a></p>
</li><li><p><a href="https://networking-docs.nvidia.com/winofdocumentation/55054000/infiniband-fabric-diagnostic-utilities">NVIDIA InfiniBand Fabric Diagnostic Utilities</a></p>
</li><li><p><a href="https://docs.kernel.org/admin-guide/abi-stable.html">Linux InfiniBand counter definitions</a></p>
</li><li><p><a href="https://networking-docs.nvidia.com/ufmsdnappswum/4146/appendix-supported-port-counters-and-events">NVIDIA InfiniBand Port Counters</a></p>
</li></ul>