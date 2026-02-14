+++


title = "C++/C实习设计文档——基于Win32 console app的民航订票系统"
slug = "2008-08-24-C-C-shi-xi-she-ji-wen-dang-yu-Win32-ji-yu-Win32-console-app-ding-min-hang-ding"
date = 2008-08-24
description = "源码、演示ppt及测试结果待续…"

[taxonomies]
tags = ["c", "民航订票", "win32", "实习报告", "项目"]
+++

<div class="Section0" style="LAYOUT-GRID:  15.6pt none">
<p class="0" style="text-align: left;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;"><strong><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><strong>源码、演示ppt及测试结果待续…</strong></span></strong></span></span></p>
<p class="0" style="TEXT-ALIGN: center"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;"><strong>民航订票系统项目计划书</strong></span></span></p>
<p class="0" style="TEXT-ALIGN: center"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">V</span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">2.0 Final</span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"> <span style="font-family: 宋体;">韩翼 王毅飞</span></span></p>
<p class="0"> <span style="font-weight: bold; font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">一、系统简介</span></span></p>
<p class="0"> <strong><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">声明:本设计书最终版与配套源代码的实现有一定差距,这将在测试文档中详细说明,本文档仅在开发之前进行了整体的修改和完善,基本上展现了本系统的结构化设计.</span></span></strong></p>
<p class="0"> <span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">民航订票系统允许用户自由注册、登陆，用户权限分为三种级别，分别是一般浏览用户、注册用户、民航售票员和系统管理员，具体权限如下：</span></span></p>
<p class="0" style="MARGIN-LEFT: 15.75pt; TEXT-INDENT: -15.75pt"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">1<span style="font-family: 宋体;">、一般浏览用户</span></span><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">（默认权限为r即只读），</span></span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">可</span></span><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">按照各种方式查看</span></span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">航班信息。</span></span></p>
<p class="0"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">2<span style="font-family: 宋体;">、一般的注册用户</span></span><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">（默认权限为r即只读），</span></span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">可</span></span><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">按照各种方式查看数据</span></span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">。并且能查看自己的信息和订票情况，并且可以网上订票、退票，修改自己的信息等等功能</span></span><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">；</span></span></p>
<p class="0"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">3<span style="font-family: 宋体;">、民航机票售票员，</span></span><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">除了可以查看数据外还能编辑</span></span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">航班信息。</span></span></p>
<p class="0"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">4<span style="font-family: 宋体;">、系统管理员，他可以拥有管理航班的所有功能，并且可以创建民航机票售票员，</span></span><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">授权用户权限</span></span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">等功能</span></span><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">。</span></span></p>

<p class="0">
<div class="0"><span style="font-weight: bold; font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;"><span style="font-weight: bold; font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">二、流程图设计</span></span>
<div class="0"><span style="font-weight: bold; font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"></span></div>
</span></span></div>
<span style="font-weight: bold; font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;"><span style="font-weight: bold; font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">
<div class="Section0" style="layout-grid: 15.6pt none;">
<p class="0"><span style="font-weight: bold; font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">三、界面设计</span></span></p>
<p class="0" style="line-height: 12pt;"> <span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">1、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">主菜单</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Register <span style="font-family: 宋体;">用户注册</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Login   <span style="font-family: 宋体;">用户登录</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Flight query   <span style="font-family: 宋体;">航班查询</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Quit    <span style="font-family: 宋体;">退出系统</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">2、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">用户注册</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">……</span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Success <span style="font-family: 宋体;">返回主菜单</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Fail    <span style="font-family: 宋体;">返回主菜单</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">3、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">用户登录</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">User name <span style="font-family: 宋体;">用户名</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">User password <span style="font-family: 宋体;">用户密码</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Back <span style="font-family: 宋体;">返回上级</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">4、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">登陆界面</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Flight query <span style="font-family: 宋体;">航班查询</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Ticket info <span style="font-family: 宋体;">订票信息</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">U</span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">pdate info <span style="font-family: 宋体;">修改信息</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Back <span style="font-family: 宋体;">退出</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">5、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">航班查询</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Id <span style="font-family: 宋体;">航班代号</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Company <span style="font-family: 宋体;">航空公司</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Initial station <span style="font-family: 宋体;">起始站</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Destination <span style="font-family: 宋体;">终点站</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Price <span style="font-family: 宋体;">票价</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Discount <span style="font-family: 宋体;">打折信息</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Time <span style="font-family: 宋体;">飞行时间</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Back <span style="font-family: 宋体;">返回上级</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">6、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">管理登陆</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Admin login <span style="font-family: 宋体;">系统管理员</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Conductor <span style="font-family: 宋体;">售票员</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Back <span style="font-family: 宋体;">返回上级</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">7、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">系统管理员</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Flight query <span style="font-family: 宋体;">航班查询</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">U</span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">pdate flight <span style="font-family: 宋体;">编辑航班</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Grant user  <span style="font-family: 宋体;">用户授权</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Back <span style="font-family: 宋体;">返回上级</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">8、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">售票员</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Flight query <span style="font-family: 宋体;">航班查询</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Update flight <span style="font-family: 宋体;">编辑航班</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Back <span style="font-family: 宋体;">返回上级</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">9、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">编辑航班</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Id <span style="font-family: 宋体;">航班代号</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Company <span style="font-family: 宋体;">航空公司</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Initial station <span style="font-family: 宋体;">起始站</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Destination <span style="font-family: 宋体;">终点站</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Price <span style="font-family: 宋体;">票价</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">DIscount <span style="font-family: 宋体;">打折信息</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Time <span style="font-family: 宋体;">飞行时间</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Back <span style="font-family: 宋体;">返回上级</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">10<span style="font-family: 宋体;">、用户授权</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">User name <span style="font-family: 宋体;">用户名</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">G</span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">rant level <span style="font-family: 宋体;">授权级别</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Back <span style="font-family: 宋体;">返回上级</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">11<span style="font-family: 宋体;">、订票信息</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Back <span style="font-family: 宋体;">返回上级</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">12<span style="font-family: 宋体;">、网上订票</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">I</span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">d <span style="font-family: 宋体;">航班代号</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Time <span style="font-family: 宋体;">飞行时间</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Back <span style="font-family: 宋体;">返回上级</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">13<span style="font-family: 宋体;">、修改信息</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">……</span></p>
<p class="0" style="line-height: 12pt;"><span style="font-weight: bold; font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">四、模块设计</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">0<span style="font-family: 宋体;">、链表操作</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">1、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">航班模块</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">cl</span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">as</span><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">s</span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"> Flight</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">航班号</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">string Id</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">航线起始站</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">string Initial</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">航线终点站</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">string Destinition</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">飞行时间</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">string Time</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">成员订额</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">int maxcount</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">票价</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">float Price</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">折扣信息</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">int Discount</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">添加航班</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">AddFlight()</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">&amp;id,&amp;Initial,&amp;Destinition,&amp;Time,&amp;maxcount,&amp;Price,&amp;Discount</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">编辑航班</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">UpdateFlight</span><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">()</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">&amp;id,&amp;Initial,&amp;Destinition,&amp;Time,&amp;maxcount,&amp;Price,&amp;Discount</span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">2、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">用户模块</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">C</span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">lass Users</span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">用户名 </span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">string Username</span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">密码 </span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">string Password</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">权限</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">rank</span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">3<span style="font-family: 宋体;">、//普通用户模块 </span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">User:Users,Flight</span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">用户名</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">string Username</span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">密码</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">string Password</span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">性别</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">string Sex</span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">民族</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">string</span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"> People</span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">身份证号码</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">long Id</span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">护照号码</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">string VisaId</span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">级别</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">int Rank</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">注册用户</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Register()</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">用户登陆</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Login()</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">修改信息</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">UpdateInfo()</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">网上订票</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">Tickets()</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">订票信息</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">TicketsInfo()</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">附加密模块:</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">M</span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">d5()</span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">3、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">查询模块</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">C</span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">lass Query</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">查询函数</span></span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">FlightIdQuery(&amp;id)</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">FlightInitialQuery(&amp;Initial)</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">FlightDestinitionQuery(&amp;Destinition)</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">FlightTimeQuery(&amp;Time)</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">FlightMaxcountQuery(&amp;maxcount)</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">FlightPriceQuery(&amp;price)</span></p>
<p class="0" style="text-indent: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">FlightDiscountQuety(&amp;discount)</span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">7、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">排序模块</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">C</span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">lass sort:</span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">//<span style="font-family: 宋体;">排序函数</span></span></p>
<p class="0" style="margin-left: 18pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">8、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">统计模块</span></span></p>
<p class="0" style="text-indent: 21pt; line-height: 12pt;"><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">结合入各模块中</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-weight: bold; font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">五、文件设计</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">1、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">用户表 user.txt</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">2、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">航班表 flight.txt</span></span></p>
<p class="0" style="line-height: 12pt;"><span style="font-size: 10.5pt; font-family: 'Times New Roman'; mso-spacerun: 'yes';">3、 </span><span style="font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';"><span style="font-family: 宋体;">订票信息 ticket.txt</span></span></p>

</div>
<div></div>
</span></span></span><span style="font-weight: bold; font-size: 10.5pt; font-family: '宋体'; mso-spacerun: 'yes';">
<div class="Section0" style="layout-grid: 15.6pt none;">
<p class="0" style="line-height: 12pt;"> </p>

</div>
 

</span></span>
<div class="Section0" style="layout-grid: 15.6pt none;">
<p class="0" style="line-height: 12pt;"> </p>

</div>
</div>