---
author: Ramblings of a supercomputing enthusiast.
author_tag: gaborsamu
blog_subtitle: Recent content in Blogs on Technical Computing Goulash
blog_title: Blogs on Technical Computing Goulash
blog_url: https://www.gaborsamu.com/blog/
category: gaborsamu
date: '2026-12-28 22:38:10'
layout: post
original_url: https://www.gaborsamu.com/blog/efika_linux/
slug: the-never-endian-story-reviving-my-efika-5200b
title: The Never-Endian Story- Reviving my Efika 5200B
---

<p>What&rsquo;s an Efika? One possible answer is that it&rsquo;s an Esperanto word meaning &ldquo;effective&rdquo;. But in this case, it&rsquo;s referring to a small, PowerPC based board from the mid-2000s with a 396 MHz processor and 128 MB of memory from Genesi, known as the <a href="https://genesi.company/products/efika/5200b">EfikaPPC or Efika 5200B</a>.</p>

<p>Around the holiday season, I invariably found a bit of downtime and decided to power on my old Efika system, which had been sitting on a shelf collecting dust for almost a decade. I had long given up on ever running a modern Linux on it. Of course, I&rsquo;d be remiss to not mention <a href="https://www.morphos-team.net/">MorphOS</a>, which it runs well. But that is a topic for another blog. The good folks at Genesi back in the day did provide a Linux image for the Efika, but that is based on a now old version of the Linux kernel.</p>

<p>I&rsquo;m happy to say that my Efika is now running kernel 6.18 with a graphical desktop, sound and a graphics card. I&rsquo;ve even managed to get Doom running at a reasonable framerate. Crysis though remains out of reach :)</p>

<p>I do want to say up front here that this work was done with some help from AI. Claude helped to put together a lot of the code including the Yocto recipes, the patches and the scripts. It was an iterative process with runs on the real board, some trial and error and working through the steps with Claude. It wasn&rsquo;t magic by any means, and in some cases I ended up with kernels that would hang or panic. But this got me much further than my attempts in vain from a decade ago. And it was a real learning experience overall.</p>

<p>And to add an interesting twist, the whole system for Efika was built using <a href="https://www.yoctoproject.org/">Yocto</a>, which in simple terms makes a complete Linux from source, with only those specific bits that I need. This helped to squeeze things down for the modest memory that the Efika has. Of course, I didn&rsquo;t build it on the Efika - as that would have taken forever. So I called up my dual-socket IBM POWER9 system. It was cool to use a POWER9 system to build Linux for one of its small, distant relatives :)</p>

<h2 id="specifications">Specifications</h2>
<p>Check out these specifications! At the heart of the Efika is the Freescale (now NXP) <a href="https://www.nxp.com/products/MPC5200B">MPC5200B</a>, a 32-bit PowerPC chip based on the 603e core, made for embedded and industrial use. It packs the processor, network, USB, sound and memory &amp; storage controllers into a system on a chip (SoC). And this all fits into the surface area of a small paperback book.</p>

<table>
  <thead>
      <tr>
          <th>Component</th>
          <th>Details</th>
      </tr>
  </thead>
  <tbody>
      <tr>
          <td><strong>Board</strong></td>
          <td>bplan/Genesi Efika 5200B</td>
      </tr>
      <tr>
          <td><strong>Processor</strong></td>
          <td>Freescale MPC5200B, a PowerPC G2_LE core (603e family) at 396 MHz</td>
      </tr>
      <tr>
          <td><strong>Byte order</strong></td>
          <td>Big-endian, 32-bit</td>
      </tr>
      <tr>
          <td><strong>Memory</strong></td>
          <td>128 MB</td>
      </tr>
      <tr>
          <td><strong>Graphics</strong></td>
          <td>ATI Radeon 7000, 64 MB</td>
      </tr>
      <tr>
          <td><strong>Network</strong></td>
          <td>100 Mbit/s Ethernet</td>
      </tr>
      <tr>
          <td><strong>USB</strong></td>
          <td>1.1</td>
      </tr>
      <tr>
          <td><strong>Storage</strong></td>
          <td>80 GB Fujitsu laptop drive (MorphOS) and a USB stick (Linux)</td>
      </tr>
      <tr>
          <td><strong>Firmware</strong></td>
          <td>SmartFirmware 1.3, a version of Open Firmware</td>
      </tr>
      <tr>
          <td><strong>Linux</strong></td>
          <td>Kernel 6.18.59, built with Yocto</td>
      </tr>
      <tr>
          <td><strong>Desktop</strong></td>
          <td><a href="https://i3wm.org/">i3</a></td>
      </tr>
  </tbody>
</table>
<h2 id="small-board-big-endian">Small board, big endian</h2>
<p>A few words about endianness. Most common computing platforms today based on x86 and Arm are little-endian. The small Efika runs in big-endian mode. And as it turns out, this posed a snag during this effort. The package manager rejected perfectly good packages because it got the checksums wrong on Efika, in big-endian mode.</p>

<h2 id="speeds-and-feeds">Speeds and feeds</h2>
<p>For those who are looking for a bit more detail, you can find the output of <em>cat /proc/cpu</em>, <em>lscpu</em> and <em>free -m</em>:</p>

<pre tabindex="0"><code>root@efika5k2:/# cat /proc/cpuinfo
processor	: 0
cpu		: G2_LE
clock		: 396.000000MHz
revision	: 1.4 (pvr 8082 2014)
bogomips	: 66.00

timebase	: 33000000
platform	: Efika
model		: EFIKA5K2
machine		: Efika 5200B PowerPC System
revision	: 2B3
vendor		: bplan
Memory		: 128 MB
root@efika5k2:/# lscpu
Architecture:          ppc
  CPU op-mode(s):      32-bit
  Byte Order:          Big Endian
CPU(s):                1
  On-line CPU(s) list: 0
Model name:            G2_LE
  Model:               1.4 (pvr 8082 2014)
  Thread(s) per core:  0
  Core(s) per socket:  0
  Socket(s):           0
  BogoMIPS:            66.00
Model name:            -
  Model:               2B3
  Thread(s) per core:  1
  Core(s) per socket:  1
  Socket(s):           1
Caches (sum of all):   
  L1d:                 16 KiB (1 instance)
  L1i:                 16 KiB (1 instance)
root@efika5k2:/# free -m
               total        used        free      shared  buff/cache   available
Mem:             114          50          21           1          48          63
Swap:             57          14          42
</code></pre><p>Of course, I wasn&rsquo;t going to let it off easy. In the interest of stability testing, here are a few speeds and feeds from some testing I&rsquo;ve performed.</p>

<table>
  <thead>
      <tr>
          <th>Test</th>
          <th>Tool</th>
          <th>Result</th>
          <th>What it means</th>
      </tr>
  </thead>
  <tbody>
      <tr>
          <td><strong>Processor</strong></td>
          <td><a href="https://github.com/eembc/coremark">coremark</a></td>
          <td>524</td>
          <td>1.32 per MHz, on one core at 396 MHz</td>
      </tr>
      <tr>
          <td><strong>Network, one way</strong></td>
          <td><a href="https://github.com/esnet/iperf">iperf3</a></td>
          <td>88 Mbit/s</td>
          <td>About 94% of what its 100 Mbit port can carry</td>
      </tr>
      <tr>
          <td><strong>Network, both ways, 3¼ hours</strong></td>
          <td>iperf3 (bidir mode)</td>
          <td>127 GB moved</td>
          <td>About 92 Mbit/s in total, with no slowdown</td>
      </tr>
      <tr>
          <td><strong>Stress test</strong></td>
          <td><a href="https://github.com/ColinIanKing/stress-ng">stress-ng</a></td>
          <td>Almost 4 hours, 0 errors</td>
          <td>Old, but solid</td>
      </tr>
      <tr>
          <td><strong>ChaCha20-Poly1305</strong></td>
          <td><a href="https://github.com/openssl/openssl">openssl speed</a></td>
          <td>130 Mbit/s</td>
          <td>Modern encryption, faster than its network port</td>
      </tr>
      <tr>
          <td><strong>AES-128-GCM</strong></td>
          <td>openssl speed</td>
          <td>31 Mbit/s</td>
          <td>Four times slower, with no AES hardware to help</td>
      </tr>
      <tr>
          <td><strong>Doom, 640×480</strong></td>
          <td>doom -timedemo</td>
          <td>70 fps</td>
          <td>Twice the original&rsquo;s 35 fps limit</td>
      </tr>
      <tr>
          <td><strong>Doom, 1920×1200</strong></td>
          <td>doom -keepres -timedemo</td>
          <td>35 fps</td>
          <td>The graphics card is the limit here</td>
      </tr>
      <tr>
          <td><strong>Crysis</strong></td>
          <td>Say what?</td>
          <td>LOL</td>
          <td>LOL x2</td>
      </tr>
  </tbody>
</table>
<p><em>CoreMark 1.0 : 523.809524 / GCC15.3.0 -O2 -lrt / Heap</em></p>

<figure><img alt="Efika and Dillo" src="https://www.gaborsamu.com/images/efika_image1.png" /><figcaption>
      <p>Efika running Dillo and a nifty ATI RV100 top utility</p>

    </figcaption>
</figure>

<figure><img alt="Efika and Doom" src="https://www.gaborsamu.com/images/efika_image6.png" /><figcaption>
      <p>Efika running Doom</p>

    </figcaption>
</figure>

<h2 id="conclusion">Conclusion</h2>
<p>So, a long neglected board is now happily running a recent Linux kernel and has found a new life. And at the same time this taught me more than any new device could have. Not bad for something that was gathering dust! Up next is installing the latest MorphOS — once I sort out my license key, and also moving to a CF to IDE adapter to have a completely silent running system.</p>

<p>What&rsquo;s sitting on your shelf?</p>