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
date: '2026-11-29 15:24:07'
layout: post
original_url: https://hpcpulse.substack.com/p/ai-and-modern-computing-understanding
slug: ai-and-modern-computing-understanding-what-is-changing-behind-the-scenes
title: AI and Modern Computing- Understanding What Is Changing Behind the Scenes
---

<div class="captioned-image-container"><figure><a class="image-link image2 is-viewable-img" href="https://substackcdn.com/image/fetch/$s_!0ctv!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F79fbd9bb-6b0c-4d10-b930-38f97f16dfef_3999x2666.jpeg" target="_blank"><div class="image2-inset"><source type="image/webp" /><img alt="" class="sizing-normal" height="971" src="https://substackcdn.com/image/fetch/$s_!0ctv!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F79fbd9bb-6b0c-4d10-b930-38f97f16dfef_3999x2666.jpeg" width="1456" /><div class="image-link-expand"><div class="pencraft pc-display-flex pc-gap-8 pc-reset"><button class="pencraft pc-reset pencraft icon-container restack-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="icon-noB79L" fill="none" height="20" stroke="var(--color-fg-primary)" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" viewBox="0 0 20 20" width="20" xmlns="http://www.w3.org/2000/svg"><g><path d="M2.53001 7.81595C3.49179 4.73911 6.43281 2.5 9.91173 2.5C13.1684 2.5 15.9537 4.46214 17.0852 7.23684L17.6179 8.67647M17.6179 8.67647L18.5002 4.26471M17.6179 8.67647L13.6473 6.91176M17.4995 12.1841C16.5378 15.2609 13.5967 17.5 10.1178 17.5C6.86118 17.5 4.07589 15.5379 2.94432 12.7632L2.41165 11.3235M2.41165 11.3235L1.5293 15.7353M2.41165 11.3235L6.38224 13.0882"></path></g></svg></button><button class="pencraft pc-reset pencraft icon-container view-image buttonBase-nxj3kw" tabindex="0" type="button"><svg class="lucide lucide-maximize2 lucide-maximize-2 icon-noB79L" fill="none" height="20" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" width="20" xmlns="http://www.w3.org/2000/svg"><polyline points="15 3 21 3 21 9"></polyline><polyline points="9 21 3 21 3 15"></polyline><line x1="21" x2="14" y1="3" y2="10"></line><line x1="3" x2="10" y1="21" y2="14"></line></svg></button></div>
</div>
</div>
</a></figure></div>
<p>Before we begin, I want to make one thing clear. I am not claiming to be an AI expert, nor is this article written from the perspective of someone who has spent years researching artificial intelligence. It is simply based on my observations, the things I have read, and what I have gradually come to understand about how AI is influencing modern computing.</p>
<p>My intention is not to get into complicated mathematics, algorithms, or deep technical explanations. Instead, I want to share a broader picture for people who are new to technology, students, and anyone curious about what is happening behind the scenes.</p>
<p>AI is everywhere these days. We hear about ChatGPT, large language models, AI assistants, GPUs, and AI data centres almost every day. But have we ever stopped to think about what actually makes all of this possible? What kind of computing infrastructure sits behind these technologies? And why has AI suddenly changed the way we think about computers and data centres?</p>
<p>That is what I want to explore in this article.</p>
<h2>Computing Before the AI Boom</h2><p>For decades, computing has been built around a relatively familiar model.</p>
<p>We have computers with processors, memory, storage, and operating systems. We use them to run applications, browse the internet, manage databases, host websites, process business transactions, and perform countless other tasks.</p>
<p>Most traditional computing workloads were designed around CPUs (Central Processing Units). A CPU is essentially the general purpose brain of a computer. It handles instructions, makes decisions, manages processes, and coordinates different operations.</p>
<p>Think about opening a web browser, running a Linux command, or managing files on your computer. The CPU plays an important role in making these activities happen.</p>
<p>Over time, computing became more powerful. Servers started handling thousands of requests, cloud platforms made computing resources available on demand, and data centres grew to support businesses and applications across the world.</p>
<p>However, as technology evolved, a new type of workload started demanding much more computing power.</p>
<p>That is where AI comes into the picture.</p>
<h2>What Changed with Artificial Intelligence?</h2><p>Artificial Intelligence itself is not new. Researchers have been working on AI for decades. What has changed significantly in recent years is the scale at which we can develop, train, and use AI models.</p>
<p>Modern AI systems can process enormous amounts of information, recognise patterns, understand language, generate images, and assist with complex tasks.</p>
<p>Consider a Large Language Model (LLM). Before a model can answer questions, it needs to be trained using enormous datasets. During training, the system performs billions or even trillions of mathematical operations to identify patterns and relationships within the data.</p>
<p>This is very different from simply opening an application or running a traditional business workload.</p>
<p>AI requires a tremendous amount of computing resources, particularly when training large models.</p>
<p>And this brings us to an important question: Are traditional CPUs enough to handle these workloads efficiently?</p>
<h2>Why GPUs Suddenly Became So Important</h2><p>You have probably heard about NVIDIA GPUs, especially in conversations about AI.</p>
<p>Traditionally, GPUs (Graphics Processing Units) were primarily associated with rendering graphics, gaming, and visual applications.</p>
<p>However, GPUs have another important capability: they can perform many calculations simultaneously.</p>
<p>To understand this, imagine a situation where you need to complete 1,000 mathematical calculations.</p>
<p>A CPU is designed to handle a wide variety of tasks, often processing instructions through a relatively small number of powerful cores.</p>
<p>A GPU, on the other hand, contains a much larger number of processing cores designed to handle many similar calculations in parallel.</p>
<p>AI workloads often involve performing the same mathematical operations across huge amounts of data. This makes GPUs particularly suitable for these tasks.</p>
<p>This is one of the major reasons why GPUs have become so important in modern AI infrastructure.</p>
<p>Companies are now investing heavily in GPU powered servers and specialised computing platforms to train and run AI models.</p>
<p>However, GPUs are only one part of the picture.</p>
<h2>AI Needs More Than Just GPUs</h2><p>One thing worth understanding is that building an AI system is not simply a matter of installing powerful GPUs inside a server.</p>
<p>There is an entire infrastructure behind it.</p>
<p>Think about a server containing several high performance GPUs. Those GPUs need CPUs to coordinate work, system memory to support processing, storage systems to provide access to datasets, and high speed networking to communicate with other servers.</p>
<p>If multiple servers are working together to train a large AI model, communication between them becomes extremely important.</p>
<p>Imagine hundreds or thousands of GPUs distributed across different servers. They need to exchange information, synchronise calculations, and share results throughout the training process.</p>
<p>If the networking infrastructure is slow, GPUs might spend valuable time waiting for data instead of performing calculations.</p>
<p>The same applies to storage. Large datasets need to be made available to computing systems quickly and efficiently.</p>
<p>This is why modern AI infrastructure involves much more than GPUs.</p>
<p>It requires a carefully designed combination of:</p>
<ul><li><p>CPUs for general processing and coordination.</p>
</li><li><p>GPUs and accelerators for parallel computing.</p>
</li><li><p>RAM and GPU memory for holding data during processing.</p>
</li><li><p>High performance storage for accessing large datasets.</p>
</li><li><p>High speed networking for communication between systems.</p>
</li><li><p>Power and cooling infrastructure to support energy intensive workloads.</p>
</li></ul><p>All these components need to work together.</p>
<h2>What Exactly Is an AI Data Centre?</h2><p>We often hear the term AI data centre, but what makes it different from a traditional data centre?</p>
<p>A traditional data centre might host virtual machines, databases, websites, enterprise applications, and cloud services.</p>
<p>An AI data centre is designed with the specific requirements of AI workloads in mind.</p>
<p>It may contain large numbers of GPU powered servers, high speed interconnects, specialised storage systems, and advanced cooling solutions.</p>
<p>These environments are designed to support demanding workloads such as training large AI models, running inference services, and processing enormous datasets.</p>
<p>Power consumption and cooling also become major considerations.</p>
<p>High performance GPUs generate considerable heat and consume significant amounts of electricity. When hundreds or thousands of these accelerators operate together, the requirements for power distribution and cooling become even more challenging.</p>
<p>This is one reason why modern AI data centres are receiving so much attention.</p>
<p>We are no longer talking about simply putting more servers into a room. We are talking about designing entire computing environments around high density, interconnected infrastructure.</p>
<h2>Where Does High Performance Computing Fit Into All This?</h2><p>This is probably the part I find particularly interesting from an infrastructure perspective.</p>
<p>High Performance Computing (HPC) has been solving complex computational problems long before the recent AI boom.</p>
<p>HPC environments are commonly used in scientific research, weather forecasting, climate modelling, engineering simulations, molecular research, and many other fields.</p>
<p>Instead of relying on a single computer, HPC systems use multiple interconnected computing nodes to solve large problems together.</p>
<p>For example, imagine a scientific simulation that would take months to complete on an ordinary computer. An HPC cluster can distribute parts of that workload across multiple compute nodes, allowing the problem to be solved much faster.</p>
<p>Technologies such as Linux, Slurm, MPI, InfiniBand, and high performance storage play important roles in these environments.</p>
<p>Interestingly, many of these technologies and concepts are also relevant to modern AI infrastructure.</p>
<p>Large AI training workloads also require multiple computing systems to work together. They need fast communication, efficient resource management, and carefully designed infrastructure.</p>
<p>There are differences between traditional HPC and AI workloads, but there is considerable overlap in the underlying infrastructure.</p>
<p>In fact, the boundaries between HPC and AI infrastructure are becoming increasingly blurred.</p>
<p>The world of scientific computing and the world of artificial intelligence are finding more common ground than ever before.</p>
<h2>What Does This Mean for the Future of Computing?</h2><p>I think one of the biggest changes we are witnessing is that computing is becoming increasingly infrastructure driven.</p>
<p>For years, much of the technology conversation focused on software applications, websites, cloud services, and programming frameworks.</p>
<p>These are still extremely important.</p>
<p>But AI is bringing renewed attention to the hardware and infrastructure underneath everything.</p>
<p>We are seeing growing interest in GPU computing, high speed networking, advanced storage, specialised processors, and large scale data centre design.</p>
<p>Cloud providers are investing in AI infrastructure. Hardware manufacturers are developing specialised accelerators. Organisations are exploring how to build their own AI environments.</p>
<p>At the same time, this creates opportunities for people working in different areas of IT.</p>
<p>Linux administrators, system engineers, Dev Ops, network engineers, storage specialists, cloud engineers, HPC engineers, and infrastructure architects all have relevant knowledge that can contribute to this evolving environment.</p>
<p>You do not necessarily need to become a machine learning researcher to understand or work with AI infrastructure.</p>
<p>Understanding how computing systems work together is also an important part of the bigger picture.</p>
<h2>A Few Thoughts to Take Away</h2><p>Artificial intelligence is changing many things, but perhaps one of the most interesting changes is happening behind the scenes.</p>
<p>What looks like a simple interaction with an AI application can involve enormous computing resources, complex networking, specialised hardware, and sophisticated data centre infrastructure.</p>
<p>For anyone starting their journey in technology, I think it is worth looking beyond the applications we use every day.</p>
<p>Understand what happens underneath them. Learn how processors work, why memory matters, how servers communicate, what storage does, and how computing resources are managed.</p>
<p>You do not need to understand everything at once.</p>
<p>Start with the basics and gradually connect the dots.</p>
<p>The technology industry is much bigger than web development, applications, or programming alone. There is an entire world of computing infrastructure, research, networking, storage, and high performance systems waiting to be explored.</p>
<p>And with AI becoming such an important part of modern technology, understanding this world has arguably become more relevant than ever.</p>
<p><strong>Sometimes, to understand where technology is going, we first need to understand what is happening behind the scenes.</strong></p>