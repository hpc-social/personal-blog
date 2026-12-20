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
date: '2026-11-04 16:52:32'
layout: post
original_url: https://hpcpulse.substack.com/p/debugging-in-hpc-understanding-how
slug: debugging-in-hpc-understanding-how-to-find-bugs-in-parallel-and-gpu-applications
title: Debugging in HPC- Understanding How to Find Bugs in Parallel and GPU Applications
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!cdh9!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd3f2ec9b-ad9b-4135-96a0-b1e1db82965f_2785x1950.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="1019" src="https://substackcdn.com/image/fetch/$s_!cdh9!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd3f2ec9b-ad9b-4135-96a0-b1e1db82965f_2785x1950.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p></p>
<h2>Introduction</h2><p>Imagine you have written a program that performs a scientific calculation. You run it on your laptop, and everything works perfectly.</p>
<p>Now you move the same program to an HPC cluster. Instead of running on one CPU core, it runs across 32 CPU cores, multiple compute nodes and perhaps several GPUs.</p>
<p>Suddenly, the program crashes. Or worse, it completes successfully but produces an incorrect result.</p>
<p>Where would you start looking?</p>
<p>Would you check the CPU? The GPU? The memory? Or perhaps one of the MPI processes?</p>
<p>This is one of the challenges of High Performance Computing. As applications become more parallel, understanding and fixing bugs becomes more complicated.</p>
<p>In a traditional application, you might have one process executing instructions from beginning to end. In an HPC application, hundreds or thousands of processes and threads can execute different parts of the same calculation simultaneously.</p>
<p>A problem in just one process or GPU thread can affect the entire application.</p>
<p>This is where debugging tools such as <strong><a href="https://www.linaroforge.com/linaro-ddt/">Linaro DDT</a></strong> become useful. They allow developers to inspect what is happening inside an application, understand where something went wrong and investigate the reason behind the problem.</p>
<p>Let&#8217;s understand the concepts step by step.</p>
<h2>1. First, understand the different types of bugs</h2><p>Before learning about debugging tools, we need to understand what kind of problems we are trying to solve.</p>
<p>Not every application problem looks like a crash. Sometimes an application runs perfectly from a technical perspective but produces the wrong answer.</p>
<p>There are four common categories of bugs in parallel applications.</p>
<h3>Crashes</h3><p>A crash happens when one or more processes in an application terminate unexpectedly.</p>
<p>For example, imagine an MPI application running across four processes:</p>
<p>Rank 0, Rank 1, Rank 2 and Rank 3.</p>
<p>If Rank 2 encounters an invalid memory access and terminates, the application may fail even though the other three processes are still running.</p>
<p>Think of four people working together on a project. If one person suddenly leaves without completing their task, the entire project might stop.</p>
<p>Crashes are generally among the easiest bugs to identify because the application visibly terminates.</p>
<h3>Hangs</h3><p>A hang happens when an application stops making useful progress.</p>
<p>There are two important concepts here.</p>
<p><strong>Deadlock</strong></p>
<p>Imagine two people waiting for each other.</p>
<p>Person A says, &#8220;I will continue when Person B gives me something.&#8221;</p>
<p>Person B says exactly the same thing.</p>
<p>Neither person moves forward.</p>
<p>This is similar to a deadlock in an MPI application.</p>
<p>For example, two MPI processes might be waiting for messages from each other, but neither sends the message required by the other process.</p>
<p>Both remain stuck.</p>
<p><strong>Livelock</strong></p>
<p>A livelock is slightly different.</p>
<p>Imagine two people trying to pass through a narrow doorway. Both move left to avoid each other. Then both move right. They keep moving, but neither gets through.</p>
<p>They are doing something, but they are not making useful progress.</p>
<p>In an application, processes or threads may continue executing instructions but fail to make overall progress towards completing the calculation.</p>
<h3>Race conditions</h3><p>A race condition happens when multiple threads access shared data at the same time and the final result depends on the order in which their operations happen.</p>
<p>Let&#8217;s take a very simple example.</p>
<p>Imagine two threads are updating the same variable.</p>
<p>The variable initially contains:</p>
<p><code>counter = 10</code></p>
<p>Both threads want to increase it by one.</p>
<p>You might expect the final value to be 12.</p>
<p>However, consider what happens:</p>
<ol><li><p>Thread 1 reads the value 10.</p>
</li><li><p>Thread 2 also reads the value 10.</p>
</li><li><p>Thread 1 increases its copy to 11.</p>
</li><li><p>Thread 2 increases its copy to 11.</p>
</li><li><p>Both write 11 back to memory.</p>
</li></ol><p>The final value becomes 11 instead of 12.</p>
<p>Both threads executed their instructions, but the result is incorrect because their operations overlapped in an unsafe way.</p>
<p>This is a race condition.</p>
<p>Race conditions are particularly important in parallel programming because multiple threads can access shared data simultaneously.</p>
<h3>Incorrect results</h3><p>This is perhaps the most dangerous category.</p>
<p>An application starts successfully, performs its calculations and finishes without reporting an error.</p>
<p>However, the answer is wrong.</p>
<p>For example, imagine a scientific simulation calculating the temperature distribution across a material.</p>
<p>The application completes successfully, but some temperature values are incorrect because of a calculation error or incorrect memory access.</p>
<p>There might be no crash and no obvious warning.</p>
<p>This is why debugging is not just about finding out why an application stopped. It is also about understanding whether the application calculated the correct answer.</p>
<h2>2. What is <a href="https://www.linaroforge.com/linaro-ddt/">Linaro DDT</a>?</h2><p>Now that we understand the types of bugs, let&#8217;s look at a tool designed to investigate them.</p>
<p><strong>Linaro DDT is a graphical debugger designed for parallel applications and HPC environments.</strong></p>
<p>It supports debugging applications written in languages such as C, C++, Fortran and Python.</p>
<p>It is part of the Linaro Forge toolset.</p>
<p>One important thing to understand is that DDT uses GDB underneath.</p>
<p>You might already be familiar with GDB if you have worked with Linux application debugging.</p>
<p>GDB allows developers to stop a program at a particular point, inspect variables, examine the call stack and execute instructions step by step.</p>
<p>DDT builds on this debugging foundation and provides additional capabilities for parallel and GPU applications.</p>
<p>Think about the difference:</p>
<p>With traditional GDB, you might investigate what is happening inside one process.</p>
<p>With DDT, you can investigate what is happening across multiple processes and threads at the same time.</p>
<p>For example, if you have an MPI application running across 64 processes, DDT can help you compare their execution states and identify which process is behaving differently.</p>
<p>This becomes extremely useful when debugging applications at HPC scale.</p>
<h2>3. Why is debugging an MPI application different?</h2><p>Let&#8217;s understand this with a simple example.</p>
<p>Imagine you have an application that processes a large scientific dataset.</p>
<p>Instead of processing everything using one CPU core, you divide the work between four MPI processes.</p>
<p>Each process receives a portion of the dataset.</p>
<p>For example:</p>
<p>Rank 0 processes the first section.</p>
<p>Rank 1 processes the second section.</p>
<p>Rank 2 processes the third section.</p>
<p>Rank 3 processes the fourth section.</p>
<p>All four processes work together to complete the calculation.</p>
<p>Now imagine the application produces an incorrect result.</p>
<p>Which process caused the problem?</p>
<p>Perhaps Rank 0 is working correctly, Rank 1 is also correct, but Rank 2 has calculated an incorrect value.</p>
<p>Rank 3 might simply be receiving incorrect information from Rank 2.</p>
<p>If you only inspect the final result, identifying the original problem can be difficult.</p>
<p>This is where parallel debugging becomes useful.</p>
<p>DDT provides features that help developers:</p>
<p><strong>Compare process execution:</strong> Examine what different processes are doing and identify differences between them.</p>
<p><strong>Inspect parallel stacks:</strong> View the functions currently being executed by different processes and threads.</p>
<p><strong>Identify MPI ranks:</strong> Investigate which particular MPI rank is experiencing a problem.</p>
<p><strong>Compare variable values:</strong> Check whether a variable has the expected value across different processes.</p>
<p>Think of it as looking at several workers performing different tasks simultaneously rather than watching only one worker.</p>
<p>This ability to compare processes is one of the most important concepts in parallel debugging.</p>
<h2>4. Understanding the DDT interface</h2><p>The graphical interface of DDT contains several different windows and panels.</p>
<p>At first, the interface might look complicated. However, each panel has a specific purpose.</p>
<p>Here are some important areas.</p>
<p><strong>Source Code View</strong></p>
<p>This displays the actual application source code.</p>
<p>You can see the instructions being executed and identify the current execution point.</p>
<p><strong>Variables</strong></p>
<p>This panel displays the values of variables at the current execution point.</p>
<p>For example, if your application has variables called <code>temperature</code>, <code>velocity</code> and <code>pressure</code>, you can inspect their current values.</p>
<p><strong>Evaluate Window</strong></p>
<p>This allows you to evaluate expressions while debugging.</p>
<p>For example, instead of simply looking at the value of <code>x</code>, you might want to calculate <code>x + y</code> to understand what the program is producing.</p>
<p><strong>Parallel Stack</strong></p>
<p>This is particularly important in HPC.</p>
<p>It allows you to inspect the call stacks of multiple processes and threads.</p>
<p><strong>Process Controls</strong></p>
<p>These controls allow you to start, stop, pause and step through application execution.</p>
<p>Understanding these panels makes it easier to investigate problems without constantly switching between different debugging tools.</p>
<h2>5. What is a call stack and why does it matter?</h2><p>The call stack is one of the most important concepts in application debugging.</p>
<p>Let&#8217;s understand it with a simple example.</p>
<p>Imagine your program contains three functions:</p>
<p><code>main()</code></p>
<p><code>calculate()</code></p>
<p><code>update()</code></p>
<p>The program starts inside <code>main()</code>.</p>
<p>The <code>main()</code> function calls <code>calculate()</code>.</p>
<p>Then <code>calculate()</code> calls <code>update()</code>.</p>
<p>If the application encounters an error inside <code>update()</code>, the call stack helps you understand how the program reached that point.</p>
<p>It might look like this:</p>
<p><code>main() &#8594; calculate() &#8594; update()</code></p>
<p>This gives you the execution path that led to the problem.</p>
<p>Now imagine an MPI application with 64 processes.</p>
<p>Each process might be executing a different function or might be waiting at a different point.</p>
<p>Inspecting the call stack of every process individually would be time consuming.</p>
<p>DDT provides a Parallel Stack View that helps developers examine these execution states together.</p>
<p>It can also display GPU threads in the parallel stack view.</p>
<p>This is particularly useful when debugging applications that combine CPU execution with GPU computation.</p>
<h2>6. Understanding GPU debugging</h2><p>So far, we have mainly discussed CPU and MPI debugging.</p>
<p>But modern HPC applications increasingly use GPUs to accelerate scientific calculations.</p>
<p>GPU debugging introduces another level of complexity.</p>
<p>Let&#8217;s first understand how GPU execution works.</p>
<p>A GPU contains many processing units that can execute a large number of threads simultaneously.</p>
<p>For example, imagine a scientific application that needs to perform the same mathematical operation on thousands of data elements.</p>
<p>Instead of processing each element sequentially on the CPU, the application can distribute the work across GPU threads.</p>
<p>This is extremely useful for computationally intensive workloads.</p>
<p>However, what happens if one of those GPU threads accesses an invalid memory location?</p>
<p>The application might encounter an illegal memory access error.</p>
<p>Finding the exact thread responsible for the problem can be difficult.</p>
<p>This is where GPU debugging tools become important.</p>
<h3>Debugging AMD GPUs with DDT</h3><p>DDT supports GPU debugging on AMD hardware using ROCm and ROCgdb.</p>
<p>It allows developers to debug CPU and GPU execution together.</p>
<p>This is important because GPU applications do not operate independently of the CPU.</p>
<p>The CPU typically manages the application and launches GPU kernels, while the GPU performs the computational work.</p>
<p>If something goes wrong, developers may need to inspect both sides.</p>
<p>Some important GPU debugging features include:</p>
<p><strong>Kernel Progress View</strong></p>
<p>This helps you understand the progress of GPU kernels.</p>
<p>A kernel is a function that executes on the GPU.</p>
<p>For example, a matrix multiplication application might launch a GPU kernel to calculate different portions of the result matrix.</p>
<p><strong>GPU Thread Selector</strong></p>
<p>This allows developers to select particular GPU threads for inspection.</p>
<p><strong>GPU Device Pane</strong></p>
<p>This provides information about the GPU device involved in the debugging session.</p>
<p><strong>GPU Thread in Parallel Stack View</strong></p>
<p>This helps developers inspect GPU thread execution alongside other execution information.</p>
<p>There is also an important detail about AMD GPU debugging.</p>
<p>DDT can step through a complete GPU wavefront of 64 threads at a time.</p>
<p>A wavefront is a group of GPU threads that execute together on AMD GPU hardware.</p>
<p>This is different from stepping through a single CPU instruction or thread.</p>
<p>For AMD GPU debugging, the application must be compiled with debugging information using <code>-g</code>, and ROCgdb must be available in the environment.</p>
<p>For the AMD MI300A GPU architecture used in the Hunter examples, the architecture can be specified using:</p>
<p><code>--offload-arch=gfx942</code></p>
<p>The important takeaway is that debugging GPU applications requires awareness of how GPU threads execute, how kernels are launched and how memory is accessed.</p>
<h2>7. One of the most important GPU bugs: Illegal memory access</h2><p>Let&#8217;s understand a practical GPU debugging problem.</p>
<p>Imagine you have a three dimensional scientific dataset.</p>
<p>For simplicity, think about a box containing thousands of small cells.</p>
<p>Each cell has neighbouring cells around it.</p>
<p>A GPU application processes these cells and performs calculations using their neighbouring values.</p>
<p>However, the application needs to calculate the correct memory location for each neighbour.</p>
<p>What happens if it calculates the wrong memory address?</p>
<p>It might attempt to access memory outside the allocated array.</p>
<p>This is called an out of bounds memory access.</p>
<h3>A simple example</h3><p>Imagine you have an array containing ten elements.</p>
<p>The valid indexes are:</p>
<p><code>0, 1, 2, 3, 4, 5, 6, 7, 8, 9</code></p>
<p>Now imagine your program attempts to access:</p>
<p><code>array[10]</code></p>
<p>That location is outside the array.</p>
<p>The program is trying to access memory that does not belong to the allocated array.</p>
<p>This can result in an illegal memory access, a crash or incorrect behaviour.</p>
<h3>A practical example: Marching Tetrahedra</h3><p>Consider a GPU implementation of an algorithm called Marching Tetrahedra.</p>
<p>This algorithm is used to extract an approximate three dimensional surface from a scalar field.</p>
<p>A scalar field is simply a dataset in which every point has a numerical value.</p>
<p>For example, imagine a three dimensional space in which every point represents a temperature or pressure measurement.</p>
<p>To perform its calculations, the algorithm needs to access the eight neighbouring points around each position.</p>
<p>The developers converted the three dimensional dataset into a one dimensional array to make it easier to process on the GPU.</p>
<p>However, calculating the memory positions of neighbouring points became more complicated.</p>
<p>The problem appeared when GPU threads processed points close to the boundaries of the dataset.</p>
<p>For example, when a thread processed a point at the edge of the three dimensional domain, its neighbour calculations could produce an invalid memory address.</p>
<p>This resulted in illegal memory access errors.</p>
<p>The underlying issue was incorrect boundary checking.</p>
<p>Using Linaro DDT, developers could investigate the problematic GPU threads and identify the out of bounds memory accesses.</p>
<p>This is a very important lesson for anyone learning GPU programming.</p>
<p>Your application might work correctly for most data elements but fail when processing elements at the edges of an array.</p>
<p>Always think about array boundaries and whether every memory access is valid.</p>
<h2>8. Understanding the Multi Dimensional Array Viewer</h2><p>Another useful feature of DDT is the Multi Dimensional Array Viewer.</p>
<p>Let&#8217;s understand why this is useful.</p>
<p>Imagine your application contains a two dimensional array representing temperature values across a surface.</p>
<p>The array might look like this:</p>
<pre><code><code>10   12   14   16
11   13   15   17
12   14   16   18
13   15   17   19</code></code></pre><p>You can understand the data by looking at these numbers.</p>
<p>But imagine the array contains thousands or millions of elements.</p>
<p>Looking at every value individually becomes difficult.</p>
<p>The Multi Dimensional Array Viewer allows developers to inspect arrays visually.</p>
<p>It supports viewing arrays on a single process or distributed across multiple MPI ranks.</p>
<p>You can also specify which portions of an array you want to inspect.</p>
<p>For example, you might want to view only rows 0 to 10 and columns 0 to 10.</p>
<p>The viewer also supports filtering.</p>
<p>Imagine you only want to see elements with values greater than zero.</p>
<p>You can use the condition:</p>
<p><code>$value &gt; 0</code></p>
<p>The tool can also visualise array data as a three dimensional representation.</p>
<p>Why is this useful?</p>
<p>Because sometimes a numerical problem becomes much easier to understand when you can actually see the data rather than simply reading individual values.</p>
<p>For scientific applications working with matrices, grids and multidimensional datasets, this can be particularly helpful.</p>
<h2>9. What is offline debugging?</h2><p>Until now, we have discussed debugging through a graphical interface.</p>
<p>But imagine you have an application that runs for several hours on a large HPC cluster.</p>
<p>You cannot always sit in front of the debugger and watch every execution step.</p>
<p>This is where offline debugging becomes useful.</p>
<p>DDT can run in a non interactive mode.</p>
<p>Instead of manually opening the debugger and inspecting the application, you can execute the application under DDT and generate a debugging report.</p>
<p>For example:</p>
<pre><code><code>ddt --offline --output=report.html mpiexec -n 4 ./simple</code></code></pre><p>Let&#8217;s understand the command.</p>
<p><code>ddt</code> launches the DDT debugger.</p>
<p><code>--offline</code> enables non interactive debugging.</p>
<p><code>--output=report.html</code> specifies the name of the generated report.</p>
<p><code>mpiexec -n 4</code> launches the application using four MPI processes.</p>
<p><code>./simple</code> is the application being debugged.</p>
<p>You can also specify a particular source code location where you want the debugger to stop.</p>
<p>For example:</p>
<pre><code><code>ddt --offline -o offline-debugging.html \
    --break-at=simple.c:43 \
    --evaluate="recvbuf; sendbuf" \
    mpiexec -n 4 ./simple</code></code></pre><p>Here, the debugger is instructed to stop at line 43 of <code>simple.c</code> and evaluate the variables <code>recvbuf</code> and <code>sendbuf</code>.</p>
<p>The resulting report can help developers understand what happened during execution.</p>
<p>The <code>--mem-debug</code> option can also be used to enable memory debugging and memory leak detection.</p>
<p>This approach is particularly useful for long running applications, large scale debugging and automated testing or continuous integration workflows.</p>
<h2>10. How does debugging work on an actual HPC cluster?</h2><p>Debugging an HPC application is not necessarily something you do directly on your laptop.</p>
<p>The application might be running on remote compute nodes, while you use a graphical interface on your local machine.</p>
<p>Consider a remote debugging workflow using Linaro DDT.</p>
<p>First, the Linaro Forge remote client is installed on the developer&#8217;s laptop.</p>
<p>The developer configures a remote connection to the HPC system by providing the login details and the Forge installation directory on the cluster.</p>
<p>After authentication, including the required one time authentication code, the debugging job is launched on the HPC system.</p>
<p>The job starts DDT in connect mode and waits for the remote client.</p>
<p>The developer then accepts the Reverse Connect request from the local client.</p>
<p>This establishes the debugging session.</p>
<p>The important concept is that the application executes on the HPC system, while the developer interacts with it through the graphical debugging client.</p>
<p>This is particularly useful when working with large HPC systems where applications need access to specific compute nodes and GPU resources.</p>
<h3>What about Slurm?</h3><p>In an HPC environment managed by Slurm, the same general principle applies.</p>
<p>The debugging application must run within an appropriate compute allocation with the required CPU, memory and GPU resources.</p>
<p>For example, a user might request an interactive allocation or submit a batch job, depending on the cluster configuration and debugging workflow.</p>
<p>The exact commands depend on how the HPC system and debugging software are configured.</p>
<p>The important concept is that debugging jobs must run within the HPC cluster&#8217;s allocated resources and execution environment.</p>
<h2>11. What should beginners take away from all this?</h2><p>If you are new to HPC, you do not need to remember every DDT feature or command immediately.</p>
<p>Instead, focus on understanding the concepts.</p>
<p>First, debugging parallel applications is different from debugging ordinary serial applications because multiple processes and threads execute simultaneously.</p>
<p>Second, MPI debugging requires you to understand what individual ranks are doing and whether they are communicating correctly.</p>
<p>Third, GPU debugging introduces additional complexity because thousands of GPU threads may execute different parts of a calculation.</p>
<p>Fourth, memory errors are particularly important. An incorrect array index or boundary condition can cause an application to access memory outside its allocated region.</p>
<p>Finally, debugging is not just about finding where an application crashes. It is about understanding why the application behaves incorrectly.</p>
<p>Tools such as Linaro DDT make this investigation easier by providing visibility into processes, threads, variables, call stacks, arrays and GPU execution.</p>
<h2>Conclusion</h2><p>As HPC applications become more complex, debugging becomes an essential part of scientific computing.</p>
<p>An application that works correctly on a single CPU core might behave differently when distributed across multiple MPI processes or executed on GPUs.</p>
<p>Understanding how to inspect processes, investigate memory access, compare variables and analyse execution states is therefore an important skill for HPC developers and engineers.</p>
<p>The biggest lesson is simple: <strong>Do not just look at the error message. Understand what the application was doing when the error occurred.</strong></p>
<p>That is the foundation of effective debugging in HPC.</p>
<p>If you are learning parallel programming, start by understanding serial debugging with GDB, then move towards MPI debugging and finally GPU debugging.</p>
<p>Once you understand these fundamentals, tools like Linaro DDT become much easier to learn and use.</p>