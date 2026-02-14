+++


title = "JNI技术初步(五)"
slug = "2008-10-18-JNI-ji-shu-chu-bu-wu"
date = 2008-10-18
description = "总的来说，JNI应当是java初学者须掌握的内容。尽管教科书中涉及的极少，JNI也破坏了java重要的可移植性，但JNI并未因此被弃用，反而被Sun列入JDK不可缺少的一部分——这至少说明了java并非像一些人说得那么神通广大。"

[taxonomies]
tags = ["Java", "jni", "转载"]
+++

总的来说，JNI应当是java初学者须掌握的内容。尽管教科书中涉及的极少，JNI也破坏了java重要的可移植性，但JNI并未因此被弃用，反而被Sun列入JDK不可缺少的一部分——这至少说明了java并非像一些人说得那么神通广大。

 正如原文作者最初所说的，JNI适用于许多程序设计语言，甚至包括汇编程序。但理解了java内涵的人都会小心翼翼去使用JNI，而非将其当成是万能的解决方案。

 感谢本系列第1-4篇文章的原作者，很多是被原文采纳，其余内容也做了详细的参考，在此一并感谢。

 cnweblog.com <span style="color: #000000;">刘正伟 </span><span style="color: #000000;">sundy26@126.com</span>

 blog.edu.cn  <span class="style3">xdsamuel</span>

<span class="style3"> gceclub.sun.com.cn Sun中国技术社区 陈健明 华中师范大学网络与通讯研究所 <span style="color: #000000;">chenjm2000@hotmail.com</span></span>