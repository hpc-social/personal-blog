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
date: '2026-11-08 18:31:11'
layout: post
original_url: https://hpcpulse.substack.com/p/gdb-explained-understanding-how-to
slug: gdb-explained-understanding-how-to-debug-applications-in-hpc
title: GDB Explained- Understanding How to Debug Applications in HPC
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!KHPS!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbce118df-9925-4843-afd4-5ebc6272d051_6000x4000.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="971" src="https://substackcdn.com/image/fetch/$s_!KHPS!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbce118df-9925-4843-afd4-5ebc6272d051_6000x4000.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p></p>
<p>When you write or run an application, things do not always go as expected.</p>
<p>Sometimes the program crashes. Sometimes it produces incorrect results. Sometimes it runs for hours without finishing, even though there appears to be no obvious error.</p>
<p>In these situations, how do you find out what actually went wrong?</p>
<p>One common approach is to add <code>printf()</code> statements throughout the code to display variable values and follow the execution. This can help, but it has limitations. You need to decide in advance what information to print, modify the source code and recompile the application every time you want to investigate something new.</p>
<p>There is a more powerful approach: <strong>using a debugger</strong>.</p>
<p>One of the most widely used debugging tools in Linux and software development is GDB, the GNU Debugger. In HPC environments, you may also encounter ROCgdb, AMD&#8217;s version of GDB with additional capabilities for debugging GPU applications.</p>
<p>Let&#8217;s understand how these tools work and why they are useful.</p>
<h2>1. What exactly is GDB?</h2><p>GDB stands for GNU Debugger.</p>
<p>Think of GDB as a tool that allows you to pause a running application, look inside it and understand what it is doing.</p>
<p>Normally, when you execute a program, it runs from beginning to end without waiting for you.</p>
<p>With GDB, you can take control of that execution.</p>
<p>You can:</p>
<ol><li><p>Pause the application at a particular line of code.</p>
</li><li><p>Check the values stored in variables.</p>
</li><li><p>Execute the program one line at a time.</p>
</li><li><p>Follow which functions called other functions.</p>
</li><li><p>Investigate exactly where an application crashed.</p>
</li><li><p>Change certain values or execution behaviour during debugging.</p>
</li></ol><p>Imagine watching a recorded football match. Normally, you watch the entire match from beginning to end. But with a debugger, you can pause at any moment, go back to a particular point and examine what happened.</p>
<p>That is essentially what GDB allows you to do with a running program.</p>
<h2>2. Why is debugging important in HPC?</h2><p>In HPC, applications are often much more complicated than a simple standalone program.</p>
<p>An application might use multiple MPI processes, CPU threads and GPUs. It might run across several compute nodes and execute for hours or even days.</p>
<p>Consider a scientific simulation that runs across 32 compute nodes.</p>
<p>After several hours, the application crashes.</p>
<p>Without a debugger, you might only see an error message in the job output. You know something went wrong, but you may not know:</p>
<ul><li><p>Which function caused the problem?</p>
</li><li><p>Which variable contained an unexpected value?</p>
</li><li><p>Where exactly did the application fail?</p>
</li><li><p>Was the problem caused by an invalid memory access?</p>
</li><li><p>Did the application receive a signal such as SIGSEGV?</p>
</li></ul><p>A debugger helps investigate these questions by showing what was happening inside the application when the problem occurred.</p>
<p>This is particularly useful when working with C, C++ and Fortran applications commonly found in scientific computing.</p>
<h2>3. Before using GDB, prepare your application</h2><p>There is an important concept to understand before starting a debugger.</p>
<p>When you compile a program, the compiler normally converts your source code into machine instructions that the processor can execute.</p>
<p>However, the compiled application does not automatically retain all the information needed to make debugging easy.</p>
<p>For example, when you look at a running program, you want to understand that the application is currently executing line 25 of <code>simulation.c</code>, and that the variable <code>temperature</code> contains the value 45.</p>
<p>To make this possible, you need to compile the application with debugging information.</p>
<p>Consider a simple C program.</p>
<pre><code><code>#include &lt;stdio.h&gt;

int main()
{
    int a = 10;
    int b = 20;

    int result = a + b;

    printf("Result = %d\n", result);

    return 0;
}</code></code></pre><p>You can compile it with:</p>
<pre><code><code>gcc -ggdb -O0 program.c -o program</code></code></pre><p>Two important compiler options are being used here.</p>
<p><code>-ggdb</code></p>
<p>This tells the compiler to generate debugging information in a format suitable for GDB.</p>
<p>It helps the debugger understand source code, variable names, functions and line numbers.</p>
<p><code>-O0</code></p>
<p>This disables compiler optimisation.</p>
<p>Normally, compilers optimise applications to make them run faster. During optimisation, the compiler might rearrange instructions, remove unnecessary variables or combine calculations.</p>
<p>This can make debugging confusing because the actual machine instructions may no longer correspond directly to the source code.</p>
<p>For beginners, <code>-O0</code> makes it easier to follow the program line by line.</p>
<p>You might also encounter <code>-g</code>, which generates debugging information in the platform&#8217;s default format. Particularly for ROCgdb, <code>-ggdb</code> is usually the recommendation, if available.</p>
<p>One important point: optimisation can sometimes expose bugs that do not appear in an unoptimised build. If a problem only happens with <code>-O2</code> or <code>-O3</code>, you may need to reproduce it using those optimisation settings.</p>
<h2>4. Starting GDB and running your application</h2><p>Once your application has been compiled with debugging information, you can start GDB.</p>
<pre><code><code>gdb ./program</code></code></pre><p>You will see a debugger prompt similar to:</p>
<pre><code><code>(gdb)</code></code></pre><p>This is where you enter debugging commands.</p>
<p>Let&#8217;s look at three useful commands.</p>
<p><strong>run</strong></p>
<pre><code><code>(gdb) run</code></code></pre><p>This starts your application and allows it to execute normally.</p>
<p>It continues until the application finishes, crashes or reaches a breakpoint.</p>
<p><strong>start</strong></p>
<pre><code><code>(gdb) start</code></code></pre><p>This starts the application but pauses at the beginning of the <code>main()</code> function.</p>
<p>This is particularly useful for beginners because you can start investigating from the first line of your own application.</p>
<p><strong>continue</strong></p>
<pre><code><code>(gdb) continue</code></code></pre><p>This tells the debugger to resume execution from wherever the program is currently paused.</p>
<p>Remember the difference:</p>
<p><code>run</code> starts the application again from the beginning.</p>
<p><code>continue</code> allows the current execution to carry on.</p>
<h2>5. What is a breakpoint?</h2><p>A breakpoint is one of the most important concepts in debugging.</p>
<p>Imagine your application contains 500 lines of code. You suspect that something goes wrong around line 150.</p>
<p>Instead of watching all 500 lines execute, you can tell GDB to stop when it reaches line 150.</p>
<p>That stopping point is called a breakpoint.</p>
<p>For example:</p>
<pre><code><code>(gdb) break program.c:15</code></code></pre><p>This tells GDB to stop when execution reaches line 15 of <code>program.c</code>.</p>
<p>You can also set a breakpoint at the beginning of a function:</p>
<pre><code><code>(gdb) break main</code></code></pre><p>Or:</p>
<pre><code><code>(gdb) break calculate</code></code></pre><p>The second command tells GDB to stop when the <code>calculate()</code> function is reached.</p>
<p>You can then start the application:</p>
<pre><code><code>(gdb) run</code></code></pre><p>When the program reaches your breakpoint, execution pauses and GDB gives you control.</p>
<p>Why is this useful?</p>
<p>Imagine a simulation has a function that calculates pressure. You suspect the function receives an incorrect value.</p>
<p>You can set a breakpoint at that function and inspect its input values before it starts calculating.</p>
<p>You do not need to watch the entire application. You can focus on the part you are interested in.</p>
<p>You can also use temporary breakpoints, which are automatically removed after they are reached once.</p>
<pre><code><code>(gdb) tbreak calculate</code></code></pre><p>This is useful when you only want to stop at a particular location once.</p>
<h2>6. Stepping through your code</h2><p>Now that you understand breakpoints, let&#8217;s look at another important concept: stepping.</p>
<p>Stepping means executing your application one source line at a time.</p>
<p>Imagine the following program:</p>
<pre><code><code>#include &lt;stdio.h&gt;

int add(int a, int b)
{
    return a + b;
}

int main()
{
    int x = 10;
    int y = 20;

    int result = add(x, y);

    printf("Result = %d\n", result);

    return 0;
}</code></code></pre><p>Suppose you start GDB and execute:</p>
<pre><code><code>(gdb) start</code></code></pre><p>The application stops at the beginning of <code>main()</code>.</p>
<p>You can now move through the code using different commands.</p>
<p><strong>next</strong></p>
<pre><code><code>(gdb) next</code></code></pre><p>This executes the current line and moves to the next line.</p>
<p>If the current line calls another function, GDB executes that function completely and stops at the next line in the current function.</p>
<p>Think of it as saying: execute this line, but do not take me inside another function.</p>
<p><strong>step</strong></p>
<pre><code><code>(gdb) step</code></code></pre><p>This also executes the current line, but if that line calls another function, GDB enters that function.</p>
<p>For example, when execution reaches:</p>
<pre><code><code>int result = add(x, y);</code></code></pre><p>Using <code>next</code> executes <code>add()</code> and moves to the following line in <code>main()</code>.</p>
<p>Using <code>step</code> takes you inside <code>add()</code>, allowing you to inspect how the addition is performed.</p>
<p>This distinction is extremely important when debugging applications containing many functions.</p>
<p><strong>finish</strong></p>
<pre><code><code>(gdb) finish</code></code></pre><p>Suppose you have entered the <code>add()</code> function and want to return to <code>main()</code>.</p>
<p>Instead of stepping through every remaining line, you can use <code>finish</code>.</p>
<p>GDB executes the rest of the current function and stops when it returns to the calling function. It also displays the returned value.</p>
<p><strong>until</strong></p>
<pre><code><code>(gdb) until</code></code></pre><p>This is useful when debugging loops.</p>
<p>Imagine a loop runs 1,000 times. Stepping through every iteration would be tedious.</p>
<p>The <code>until</code> command can run the loop out to the line after it, rather than making you manually step through every iteration.</p>
<p>Together, <code>next</code>, <code>step</code>, <code>finish</code> and <code>until</code> give you control over how you explore your application&#8217;s execution.</p>
<h2>7. Inspecting variables: What is happening inside the application?</h2><p>One of the most useful things about GDB is that it allows you to inspect variables while the application is paused.</p>
<p>Consider this example:</p>
<pre><code><code>int a = 10;
int b = 20;

int result = a + b;</code></code></pre><p>Suppose you stop at the line where <code>result</code> is calculated.</p>
<p>You can ask GDB to display the value of a variable:</p>
<pre><code><code>(gdb) print a
$1 = 10</code></code></pre><p>Similarly:</p>
<pre><code><code>(gdb) print b
$2 = 20</code></code></pre><p>You can also inspect the result:</p>
<pre><code><code>(gdb) print result</code></code></pre><p>The <code>print</code> command allows you to examine variables and expressions without adding extra <code>printf()</code> statements to your source code.</p>
<p>This becomes particularly useful when debugging scientific applications.</p>
<p>Imagine a simulation calculates the temperature of thousands of points. You suspect one of the values is incorrect.</p>
<p>You can pause execution and inspect the relevant variables to understand what values the application is actually using.</p>
<p>Other useful commands include:</p>
<pre><code><code>(gdb) info locals</code></code></pre><p>Displays local variables in the current function.</p>
<pre><code><code>(gdb) info args</code></code></pre><p>Displays the arguments passed to the current function.</p>
<p>You can also use:</p>
<pre><code><code>(gdb) display a</code></code></pre><p>This tells GDB to automatically display the value of <code>a</code> whenever execution stops.</p>
<p>For example, when stepping through a loop, this helps you see how a variable changes without repeatedly typing <code>print a</code>.</p>
<h2>8. Understanding the call stack</h2><p>This is another important concept, especially when investigating application crashes.</p>
<p>A call stack shows the sequence of functions that brought the application to its current execution point.</p>
<p>Imagine your application has three functions:</p>
<pre><code><code>main()
   |
   v
calculate()
   |
   v
divide()</code></code></pre><p>The <code>main()</code> function calls <code>calculate()</code>, and <code>calculate()</code> calls <code>divide()</code>.</p>
<p>Now imagine the application crashes inside <code>divide()</code>.</p>
<p>How do you know how it reached that function?</p>
<p>This is where the call stack becomes useful.</p>
<p>You can use:</p>
<pre><code><code>(gdb) backtrace</code></code></pre><p>Or its shorter form:</p>
<pre><code><code>(gdb) bt</code></code></pre><p>GDB displays the chain of function calls.</p>
<p>Think of it as a record of the application&#8217;s journey.</p>
<p>The function at the top of the backtrace is where execution currently stopped. The functions below it show how the application reached that point.</p>
<p>You can also select a particular frame:</p>
<pre><code><code>(gdb) frame 1</code></code></pre><p>And inspect its variables:</p>
<pre><code><code>(gdb) info locals</code></code></pre><p>This is particularly useful when a crash occurs deep inside a function and you want to understand which function called it and what values were passed.</p>
<h2>9. What happens when an application crashes?</h2><p>One common problem in C and C++ applications is a segmentation fault.</p>
<p>A segmentation fault, commonly shown as <code>SIGSEGV</code>, occurs when an application attempts an invalid memory access.</p>
<p>For example, consider this code:</p>
<pre><code><code>#include &lt;stdio.h&gt;

int main()
{
    int *p = NULL;

    printf("%d\n", *p);

    return 0;
}</code></code></pre><p>Here, <code>p</code> is a pointer that contains a NULL value.</p>
<p>The application attempts to access the memory location pointed to by <code>p</code>, but it does not point to a valid object.</p>
<p>As a result, the program may crash with a segmentation fault.</p>
<p>If you run this application through GDB, the debugger can stop at the point where the error occurs.</p>
<p>You might see:</p>
<pre><code><code>Program received signal SIGSEGV,
Segmentation fault.</code></code></pre><p>You can then run:</p>
<pre><code><code>(gdb) bt</code></code></pre><p>To understand the function call sequence, and:</p>
<pre><code><code>(gdb) print p</code></code></pre><p>To inspect the pointer.</p>
<p>In this example, GDB can show that <code>p</code> is NULL.</p>
<p>This is much more useful than simply seeing that the application terminated with a segmentation fault.</p>
<p>You can also tell GDB to stop when a particular signal occurs:</p>
<pre><code><code>(gdb) catch signal SIGSEGV</code></code></pre><p>This is called a catchpoint. Unlike a normal breakpoint, which stops at a particular source code location, a catchpoint stops when a particular event occurs.</p>
<h2>10. Watchpoints: Finding who changed a variable</h2><p>Sometimes the problem is not that a program crashes. Instead, a variable unexpectedly changes its value.</p>
<p>Imagine a simulation contains a variable called <code>temperature</code>.</p>
<p>You expect it to remain at 100, but somewhere in a large application, another part of the code changes it to 500.</p>
<p>The challenge is finding exactly where that change happens.</p>
<p>You could search through hundreds or thousands of lines of code.</p>
<p>Or you could use a watchpoint.</p>
<pre><code><code>(gdb) watch temperature</code></code></pre><p>A watchpoint tells GDB to stop when the value of <code>temperature</code> changes.</p>
<p>This is extremely useful when you know which variable is incorrect but do not know which part of the application is modifying it.</p>
<p>There are also other forms:</p>
<p><code>rwatch</code> stops when an expression is read.</p>
<p><code>awatch</code> stops when an expression is read or written.</p>
<p>For example:</p>
<pre><code><code>(gdb) awatch array[2]</code></code></pre><p>This can help investigate unexpected access to a particular array element.</p>
<p>One practical limitation is that hardware watchpoints are limited in number and size. Software watchpoints may be much slower because the debugger has to monitor execution more frequently.</p>
<h2>11. GDB versus ROCgdb: What is the difference?</h2><p>Now let&#8217;s connect these concepts to GPU computing.</p>
<p>Traditional GDB is designed primarily for debugging CPU applications.</p>
<p>But modern HPC applications increasingly use GPUs for computational workloads.</p>
<p>For example, an application might use the CPU to prepare data and then offload large calculations to an AMD GPU.</p>
<p>This creates a challenge: how do you debug both the CPU and GPU portions of the same application?</p>
<p>This is where ROCgdb comes in.</p>
<p>ROCgdb is AMD&#8217;s fork of the GNU Debugger. It builds on GDB and adds GPU specific debugging capabilities.</p>
<p>The important point is that many familiar GDB commands remain available.</p>
<p>You can use the same general debugging approach to inspect the CPU side of an application, while ROCgdb adds facilities for investigating the GPU side.</p>
<p>For example, a GPU application might encounter an illegal memory access inside a GPU kernel.</p>
<p>With GPU debugging support, you can investigate the kernel execution and inspect GPU threads rather than looking only at the CPU process.</p>
<p>This is especially relevant when working with AMD GPUs and the ROCm software stack.</p>
<h2>12. Why is debugging in HPC different?</h2><p>There is one final concept worth understanding.</p>
<p>In a normal application, you might run the program directly from a terminal and interact with GDB whenever you want.</p>
<p>HPC applications are often submitted through a scheduler such as Slurm.</p>
<p>For example:</p>
<pre><code><code>sbatch simulation.sh</code></code></pre><p>Once submitted, the application runs inside a batch job on a compute node. You might not have an interactive terminal attached to it.</p>
<p>This makes debugging more challenging.</p>
<p>Instead of manually entering commands at the GDB prompt, you can prepare a script containing the debugging commands and let the debugger execute them automatically.</p>
<p>For example:</p>
<pre><code><code>rocgdb -batch \
  -ex "set pagination off" \
  -ex "break main" \
  -ex "run" \
  -ex "bt" \
  ./program</code></code></pre><p>Here is what happens:</p>
<ul><li><p><code>-batch</code> tells ROCgdb to execute the supplied commands and exit.</p>
</li><li><p><code>-ex</code> supplies a debugger command.</p>
</li><li><p><code>set pagination off</code> prevents output from stopping at screenfuls.</p>
</li><li><p><code>break main</code> sets a breakpoint.</p>
</li><li><p><code>run</code> starts the application.</p>
</li><li><p><code>bt</code> displays the call stack.</p>
</li></ul><p>This is useful for automated debugging, testing and HPC environments where interactive sessions are not always practical.</p>
<p>In MPI applications, attaching a debugger to just one rank can also be useful, but it has limitations. Pausing one process can affect timing, hide or introduce race conditions, or cause other processes to wait at an MPI communication point.</p>
<p>This is why debugging parallel applications often requires tools and approaches designed for MPI.</p>
<h2>13. The important commands to remember</h2><p>You do not need to memorise every GDB command when you are starting out. Focus on understanding what the common commands allow you to do.</p>
<ul><li><p><code>run</code> starts the application.</p>
</li><li><p><code>start</code> starts and pauses at <code>main()</code>.</p>
</li><li><p><code>break</code> sets a breakpoint.</p>
</li><li><p><code>continue</code> resumes execution.</p>
</li><li><p><code>next</code> executes the next source line without entering a function.</p>
</li><li><p><code>step</code> enters a function.</p>
</li><li><p><code>finish</code> runs until the current function returns.</p>
</li><li><p><code>until</code> runs out of a loop.</p>
</li><li><p><code>print</code> displays a variable or expression.</p>
</li><li><p><code>info locals</code> displays local variables.</p>
</li><li><p><code>info args</code> displays function arguments.</p>
</li><li><p><code>backtrace</code> or <code>bt</code> displays the call stack.</p>
</li><li><p><code>watch</code> stops when a variable changes.</p>
</li><li><p><code>catch</code> stops when a particular event occurs.</p>
</li></ul><h2>Conclusion</h2><p>Debugging is not simply about finding the line where an application crashes. It is about understanding what the application was doing, what data it was using and how it reached the point where something went wrong.</p>
<p>GDB provides a way to pause execution, inspect variables, follow function calls and investigate errors without repeatedly modifying the source code.</p>
<p>For HPC developers, these concepts become even more important when applications use MPI, multiple CPU threads and GPUs.</p>
<p>Tools such as ROCgdb extend this debugging approach to AMD GPU applications, helping developers investigate both CPU and GPU execution.</p>
<p>The best way to become comfortable with GDB is to practice with a small application. Compile it with debugging information, set a breakpoint, step through a function and inspect a few variables.</p>
<p>Once you understand how to control a simple program, the same concepts provide a foundation for investigating much more complex HPC applications.</p>
<h2>Acknowledgement</h2><p>This article is inspired by the knowledge and practical insights gained during the course attended at HLRS as well as CCFR EuroHPC.</p>
<p>A big thank you to the teams at <strong>HLRS and CCFR EuroHPC</strong>, along with the instructors, for sharing their expertise and providing such a valuable learning experience. The course offered an excellent opportunity to explore debugging concepts and tools used in real HPC and (AMD) GPU computing environments.</p>
<p>This article is an effort to share some of that knowledge in a simple and accessible way, especially for those who are beginning their journey into HPC and parallel computing.</p>