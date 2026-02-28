+++


title = "自由和开源软件供应链概述"
slug = "2026-02-24-introduction-to-software-supply-chain"
date = 2026-02-24
description = "**软件供应链**(Software Supply Chain)是指软件从开发、构建、测试到分发、部署和运维的完整生命周期中所涉及的所有组件、工具、服务和流程的总和。与传统制造业供应链类似，软件供应链包含了上游供应商(代码依赖的提供方)、中游生产环节(开发、构建、测试)和下游消费环节(发布、运维)。现代软件开发高度依赖开源生态和第三方组件，据估算，多达96%的代码仓库使用了**自由和开源软件**(Free and Open Source Software, FOSS)[FKRD24]，后者已经成为数字文明时代的基础工业，也是软件供应链的重要组成部分。"

[taxonomies]
tags = ["software supply chain", "软件供应链"]
+++

**软件供应链**(Software Supply Chain)是指软件从开发、构建、测试到分发、部署和运维的完整生命周期中所涉及的所有组件、工具、服务和流程的总和。与传统制造业供应链类似，软件供应链包含了上游供应商(代码依赖的提供方)、中游生产环节(开发、构建、测试)和下游消费环节(发布、运维)。现代软件开发高度依赖开源生态和第三方组件，据估算，多达96%的代码仓库使用了**自由和开源软件**(Free and Open Source Software, FOSS)[FKRD24]，后者已经成为数字文明时代的基础工业，也是软件供应链的重要组成部分。

### 背景

在讨论FOSS供应链之前，有必要澄清**自由软件**(Free Software)与**开源软件**(Open Source Software)这两个概念的联系与区别。"Free Software"中的"Free"指的是自由(Freedom)，而非免费。随着软件等新兴技术的蓬勃发展，美国先后颁布了1976年《版权法》[ML76]和1980年《计算机软件版权法》[KW80]，规定软件自开发完成之日起就自动受版权保护。在专有(闭源)软件受法律保护的这一背景下，大批软件公司得以迅速发展起来并在今后几十年里逐渐占据垄断地位，成为当今资本主义制度下的大而不倒。但几乎与此同时，在香草时期未艾方兴的黑客文化[PG04]催生了一批“版权法黑客”，执数字平权之理想，以Copyright赋予的权利推广Copyleft[RS85]，即版权反转：允许软件的代码被任何人修改和重发布，但衍生软件也必须遵守Copyleft，以此对抗资本集中的专有软件。这种反资本主义的做法看似有些逆势而为，然而精英黑客们还是几乎仅凭自己的力量使火种延续至今，成为数字基础工业的一部分。

1983年，知名自由软件活动家理查德·斯托曼(Richard Matthew Stallman, RMS)发起GNU项目[GNU85]，该项目维护了Emacs、GCC、binutils、GDB以及类Unix操作系统下几乎全部用户空间基础设施。RMS于1985年先后发表了GNU宣言并创立了自由软件基金会(Free Software Foundation, FSF)[FSF85]，其核心主张是软件用户享有运行、复制、分发、研究、修改和改进软件的自由。1989年，FSF推出GNU通用公共许可证(GNU General Public License, GPL)[GPL89]，这是最早也是影响最广泛的自由软件许可证之一。GPL是一种Copyleft许可证，要求任何基于GPL软件修改后发布的作品也必须开源，从而确保软件的自由属性能够传递到任何衍生作品中。1991年，林纳斯·托瓦兹(Linus Benedict Torvalds)使用GNU工具开发了Linux kernel[LBT91]，并使用GPLv2许可证发布，如今已成为全球最重要的操作系统内核软件。

虽然自由软件运动无论在思想史还是技术史上都极具前瞻性，但在全世界最大的资本主义国家里无疑是个另类，甚至被视为极端主义。一批中立开发者随即提出了"开源"(Open Source)这一概念，旨在用更政治中立且商业友好的方式推广自由软件的理念。1998年，网景公司(Netscape)宣布开放其Navigator浏览器的源代码，成为专有软件企业拥抱开源的标志[ESR99]。同年，埃里克·雷蒙德(Eric Raymond)等创立了开源促进会(Open Source Initiative, OSI)[OSI99]，负责维护开源定义(Open Source Definition, OSD)[OSD06]和审核认证开源许可证。目前OSI已认证了超过120种开源许可证[OSI26]，包括MIT、Apache、BSD等，这些许可证通常比GPL等Copyleft许可证更宽松(Permissive)，允许在商业产品中自由使用而无需开源衍生代码。与自由软件运动相比，开源软件运动更加温和且务实，侧重工程实践和产业发展，进而受到了更广泛认同并得以爆发式增长。

今天，开源软件已经拥有绝对影响力，但业内通常还是将其和自由软件并列称为FOSS[FOSS]。

### 动机

FSF强调软件四种自由，这也是FOSS理念的共同基石:

**0**: 运行程序的自由，即运行软件不受用途限制，不受地域限制。

**1**: 研究程序如何工作的自由，即公开软件源代码。

**2**: 再分发副本的自由，即重新分发软件不需要原作者许可。

**3**: 分发修改版本的自由，即重新分发修改后软件不需要原作者许可。

进入21世纪，软件复杂度指数提升、互联网普及、软件工程经济学变革、商业模式成功以及商业竞争加剧，成为FOSS得以真正爆发的五大导火索。

**软件复杂度指数提升**: 随着软件开发方法论和工具链的不断演进，现代软件系统拥有了前所未有的复杂度。分布式、平台化、生态化，任何单一组织都不可能实现全栈自主维护，开源是实现行业级协作的有效途径，例如编程语言、操作系统等高复杂度的基础设施软件已经全面拥抱开源。开源模式通过汇聚全球开发者的智慧，成为解决高复杂度软件研发的制度保障。

**互联网普及**: 互联网的蓬勃发展使得软件的传播成本趋近于零，也催生了"LAMP"技术栈(Linux、Apache、MySQL、PHP)的黄金时代。Web应用的兴起要求服务器操作系统、Web服务器、数据库、脚本语言实现可定制、可互操作、可审计——这与FOSS的理念高度契合。GitHub平台的推出更是将开源协作推向大众化，使得任何人都能便捷地参与全球开源项目，极大地降低了协作门槛。

**软件工程经济学变革**: 开源本质上是一种全球众包研发外包。企业只需维护核心业务代码，基础设施、工具链、中间件等均由全球程序员免费贡献。这种"不重复造轮子"的理念彻底改变了软件研发的经济学模型：研发成本大幅降低，创新速度显著提升。《人月神话》中指出的"buy, don't build"已经进化成"use, don't buy or build"。

**商业模式成功**: 开源软件的商业价值在近十年得到了充分验证，涌现出一批知名开源企业和商业案例，例如Red Hat、Elastic、MongoDB、Docker等。这些企业通过开源获得技术影响力和主导权，开源项目维护者通过订阅服务、培训、托管等方式获得可持续收入，形成了良性的正反馈循环。云计算与云原生技术的兴起更是将开源推向了核心地位：容器、编排、监控——几乎所有云原生基础设施都是FOSS。

**商业竞争加剧**: 开源已成为科技巨头构建生态壁垒的核心战略，例如Android之于iOS。Microsoft也通过收购GitHub并开源VS Code，试图在开发者工具领域重夺话语权。巨头们从"开源威胁论"转向"开源投资论"，纷纷投入大量资源维护FOSS，既是为了构建开发者生态，更重要的是为了在竞争中占据有利位置。

上述这些因素的叠加使得FOSS从最初的"小众理想"成长为现代软件工业的基础设施，也为软件供应链议题的兴起埋下了伏笔。

### 挑战

当然，FOSS在带来软件革命的同时，其自身也面临着一系列严峻挑战，这些挑战不仅关乎开源生态的健康发展，也深刻影响着现代软件工业的可持续发展。

**安全风险**: FOSS的安全风险主要来自两方面: 1. 代码安全缺陷是首要风险来源。尽管促进了行业发展，但许多FOSS项目的维护资源有限，安全审计覆盖不足，导致漏洞长期存在。开发者也可能忽视依赖项的安全检查，引入存在漏洞的库。由于代码完全公开，攻击者能够直接审查源码发现漏洞，因此FOSS更易受到攻击。2. 攻击者利用FOSS实施攻击。攻击方式包括但不限于: 依赖项投毒(Dependency Poisoning)，即在FOSS的开发、发布、使用等环节植入恶意代码；第三方服务入侵，即攻击代码托管平台、CI/CD平台等开源关键基础设施等。

由于软件开发大量采用FOSS，任何安全隐患会进一步传播至下游，这种"牵一发而动全身"的特性，使得开源安全成为信息安全的阿喀琉斯之踵，任何开源安全事件都可能会造成世界性影响: 2014年Heartbleed漏洞OpenSSL心脏出血事件影响了全球约17%的安全Web服务器；2017年Equifax数据泄露事件导致1.47亿用户信息泄露，根源在于使用了存在漏洞的Apache Struts；2020年SolarWinds供应链攻击事件波及18000+企业，包括多个美国政府机构；2021年Log4Shell漏洞(CVE-2021-44228)影响几乎所有Java应用；2024年xz-utils后门事件导致Linux系统远程代码执行漏洞。这些事件充分证明了FOSS安全风险的破坏力。

**合规风险**: FOSS的许可证复杂多样，除了Copyleft和Permissive等主要差异，还存在大量定制许可证，且不同许可证之间存在兼容性冲突。企业若忽视许可证合规，可能面临法律诉讼、产品召回、声誉受损等风险。2007年Citrix因开源许可证违规被起诉；2016年VMware因使用GPL授权的BusyBox而被起诉；许多中国企业在出海时因未充分理解开源许可证而收到律师函。此外，部分开源项目引入了第三方依赖，这些依赖可能带有传染性的许可证(如GPL)，导致整个产品被迫开源。随着全球各地数据保护法规(如GDPR)的实施，开源组件的数据处理行为也需纳入合规考量。

**技术风险**: 绝大多数FOSS的开发也会用FOSS，导致了较长的开源依赖链路，给后续维护造成了更大挑战。具体而言，一个普通的Node.js项目可能依赖超过1000个npm包，而这些包的传递依赖更是数以千计。2016年，因涉嫌商标纠纷npm官方强行转移了开源库kik的所有权，同名库作者因不满npm的做法下架了自己在npm发布的全部依赖库，包括许多项目引用的left-pad，最终引发大规模下游构建失效；2021年，知名开源库colors.js和faker.js的维护者故意在代码中植入无限循环导致数千个项目崩溃；这些事件说明了传递依赖的脆弱性。此外，FOSS虽然通常都易于使用，但升级往往比较困难，开发者有时会为了解决问题绕过升级而直接修改FOSS，进一步导致架构腐化问题。由于FOSS也面临竞争，许多领域通常不止一种软件，因此针对FOSS的技术选型也成为现代软件开发的必修课。

**组织风险**: 前文已经提到，许多FOSS项目的维护资源有限，可能陷入低维护甚至弃用状态，导致遗留bug和安全隐患等质量问题。开源生态日益成为地缘政治博弈的工具，部分国家通过出口管制、投资审查、实体清单等手段限制开源软件的跨境使用。FOSS可能因政治因素被删除、归档或限制特定地区用户的访问。2022年俄罗斯因制裁被限制使用GitHub上的部分开源项目；华为因美国实体清单限制无法使用开源基金会的一些项目；部分受制裁国家的开发者被移出FOSS项目贡献者列表等。

上述挑战相互交织、彼此放大，构成了现代软件供应链的核心议题。"供应链"一词源于传统制造业，指的是从原材料采购、生产制造、仓储物流到最终交付给消费者的完整价值链条。在这条链条中，任何一个环节出现问题都可能影响整体运作，例如上游供应商供货延迟、中游生产环节质量控制失效、下游物流中断等。软件供应链的概念正是借鉴了这一隐喻：它指的是软件从需求分析、设计开发、构建测试到分发部署、运维更新的完整生命周期中所涉及的所有组件、工具、服务和流程的总和。具体而言，FOSS供应链包含以下层次结构:

**上游软件**(Upstream): 上游FOSS由开发者、社区或开源基金会负责生产和维护。

**下游软件**(Downstream): FOSS可能同时作为上游和下游，作为下游时既是生产者也是消费者。

**分发层**(Distribution Layer): 现代FOSS发布大都通过公共平台提供，例如GitHub，Maven Central，PyPI等，也有少部分FOSS维护专有分发平台。分发层汇聚上下游软件，类似"集市"。

**产品开发**(Product Development): 开发者按照一定规则装配上游软件，同时聚焦于核心差异化内容开发，产品面向最终用户。

**运行时**(Runtime): 产品发布后被部署至可执行环境，实现交付使用。

FOSS供应链管理的重要目标，就是针对上述层次结构建立精确的可追溯体系，提前识别相关风险，对软件生产链条进行有效看护，以应对眼下和未来的各种挑战。

### 行动

由于其全球化属性，FOSS供应链管理体系的建设需要多方协作，共同推进才可能实现。尤其是近10年来，全球从政治、生态、学术和产业等层面展开行动，取得了显著成果。

#### 政治层面: 法规与标准驱动

立法机构和政府部门正在逐步加强对软件供应链安全的监管。

为了解决IT资产管理(ITAM)和软件资产管理(SAM)实际面临的痛点，ISO/IEC先后于2006年和2009年发布了ISO/IEC 19770-1和19770-2标准[ISO09]，后者全称软件识别标签(Software Identification Tagging, SWID)。SWID标签要求提供软件名称、版本、补丁、厂商、文件清单、依赖关系等信息，并通过Microsoft、Oracle、IBM等巨头在企业软件中推行。

2014年Heartbleed漏洞事件后，美国国会提出了《网络供应链管理与透明度法》提案(H.R.5793)[RR14]，试图强制软件供应链透明化，这是国际社会首次尝试通过立法手段规范软件供应链安全。由于当时缺乏有效的实施经验和工具支撑，该提案未能最终通过，但开创了立法关注的先河。

2021年，美国政府颁布14028号行政令《关于改善国家网络安全执行令》(EO 14028)[WH21]，明确要求联邦政府机构加强软件供应链安全，要求供应商提供软件物料清单(SBOM)并遵循NIST发布的《安全软件开发框架》(Secure Software Development Framework, SSDF)[NIST21]。EO 14028标志着美国政府对软件供应链安全的监管从倡导性转向强制性。NIST随后于2022年发布了SSDF 1.0版本(2024年更新至1.1版本)，并发布了《供应商安全验证标准》(Secure Software Supplier Verification Guide)等细化规范，为企业提供了具体实施指南。同年，美国国家电信和信息管理局(NTIA)发布《SBOM最低要素》[NTIA21]，定义了供应商应向客户提供的基础SBOM信息，包括组件名称、版本号、依赖关系、作者、时间戳等。

2022年，美国国防部发布《网络安全成熟度模型认证》(Cybersecurity Maturity Model Certification, CMMC)[DOD24]，要求承包商必须获得相应级别的安全认证才能参与国防部合同，进一步将供应链安全要求延伸至国防工业领域。

欧盟于2020年颁布《NIS2指令》(Network and Information Security Directive 2, NIS2)[EU20]，对关键基础设施运营者提出了更严格的供应链安全管理要求，涵盖能源、交通、金融、医疗等关键领域，并于2023年10月正式生效。2023年，欧盟正式通过《网络弹性法》(Cyber Resilience Act, CRA)[EU23]，要求在欧盟境内销售的数字产品必须满足安全要求，包括制造商需报告漏洞、提供安全更新、满足合规评估等，于2025年正式生效。

英国于2022年通过《产品安全和电信基础设施法》(Product Security and Telecommunications Infrastructure Act, PSTI)[UK22]，要求消费级联网产品必须满足最低安全标准，并禁止使用默认密码。

中国于2021年颁布第745号国务院令《关键信息基础设施安全保护条例》[CN21]，首次明确将供应链安全纳入关键基础设施保护的行政法规。2022年国家网信办等13部门联合发布修订版《网络安全审查办法》，适用于关键信息基础设施运营者采购网络产品和服务(包括核心网络设备、服务器、大型数据库、应用软件、云计算服务等)[CN22]。2025年修订《网络安全法》[CN25]，强化了软件供应链相关责任。

2024年11月1日，中国首个软件供应链领域国家标准《网络安全技术 软件供应链安全要求》(GB/T 43698-2024)[CN24]正式实施。国际标准层面，ISO/IEC于2023年发布了ISO/IEC 27036系列标准的更新版本，针对供应链安全提供了系统性指导框架；NIST也分别在2022年和2025年发布了SP 800-161[NIST22]和SP 800-218[NIST25]，为联邦机构和企业提供了详细的供应链风险管理指南。

全球范围内的软件供应链安全监管格局正在形成，各国立法虽在具体要求和实施节奏上存在差异，但整体方向一致:要求企业提升供应链可见性、建立漏洞响应机制、满足安全基线要求。

#### 生态层面: 开源社区自治

开源社区是软件供应链安全的重要力量。与政治层面的法规驱动不同，社区层面的行动更多依赖于开源生态的自治机制和行业自律。

2010年，Linux基金会发起SPDX(Software Package Data Exchange)项目[SPDX10]，目标是实现软件包信息的标准化交换，定义了软件组件、许可证、版权、安全等信息的元数据格式。截至2026年2月，SPDX已发布2.3版本，被多家企业和工具支持并广泛应用于合规审计和供应链安全管理。

开放Web应用安全项目(OWASP)于2017年发起CycloneDX标准[CLDX17]，这是一个轻量级SBOM标准，专为现代应用安全设计。CycloneDX支持BOM清单、服务依赖、漏洞关联、许可证信息、组件哈希、签名验证等丰富功能。与SPDX相比，CycloneDX更加简洁易用，特别适合容器化、云原生应用场景。

当前代码托管平台出现的许可证数超过2000种[LIDB26]，但是否符合开源定义则需要由相关法律和技术专家共同判断，给开源技术选型造成一定困难。截至2026年2月，OSI已累计审核认证超过120种开源许可证[OSI26]，包括MIT、Apache 2.0、BSD 3-Clause、GPLv3、LGPLv3、MPL 2.0、CDDL等主流许可证，并持续评估新出现的许可证(如Business Source License)。

现代开源软件的分发高度依赖包管理器生态系统。npmjs(Node Package Manager)成立于2010年，是全球最大的JavaScript包仓库，截至2024年托管超过300万个包，月下载量超过1000亿次。PyPI(Python Package Index)成立于2003年，是Python语言的官方包索引，目前托管超过40万个项目。Maven Central是Java生态最主要的组件仓库，由Sonatype运营，托管超过600万个构件。这些平台构成了现代软件供应链的关键分发层。

漏洞披露机制在开源社区的推动下不断完善。CVE(Common Vulnerabilities and Exposures)体系由MITRE公司于1999年发起，为漏洞提供统一标识。NVD(National Vulnerability Database)由美国NIST运营，提供漏洞数据库和分析服务。GitHub Security Advisories于2019年推出，允许项目维护者直接发布漏洞信息。协调漏洞披露(Coordinated Vulnerability Disclosure)理念得到推广，鼓励研究者与维护者合作优先修复漏洞而非公开披露。

2020年Log4Shell漏洞事件后，开源安全风险得到空前关注，开源社区开始系统性地推进安全治理。开源安全基金会(OpenSSF)[OSSF]于2020年由Linux基金会发起成立，汇聚了Google、Microsoft、Amazon、Intel等科技巨头，旨在改善开源软件的安全性。OpenSSF推出了多项关键项目:

Alpha-Omega(2022年启动)[AO22]，目的是资助关键开源项目的安全审计，已为数百个重点项目提供资金支持；

Scorecard(2020年启动)[SC20]，提供自动化安全评分，已评估超过100万个开源项目；

Sigstore(2022年正式发布)[SS22]，推动开源软件的签名和验证；

Best Practices Badge(2016年启动，原为CII Best Practices Badge)[BPB16]，帮助开源项目建立安全最佳实践，目前已有超过2000个项目获得徽章认证；

软件供应链保障框架(Supply chain Levels for Software Artifacts, SLSA)[SLSA]，Google于2021年提出，2022年后移交给OpenSSF维护，核心目标是防止供应链篡改(Tampering)，提供可验证的构建完整性，已成为行业事实标准。SLSA定义了源码和构建两条轨道，构件轨道包含L0-L3共4个级别，源码轨道则是L1-L4也是4个级别，级别越高要求越严格: 例如构建轨道L0无任何要求，L3则要求完整的可重现构建和防篡改机制。SLSA已被多家企业采用作为供应链安全评估标准。

CHAOSS(2023年启动)全称为"Critical High-Risk Open Source Software"[CAOS]，旨在识别和评估最关键的开源软件项目，基于Census III研究成果建立了关键项目清单，并推动这些项目采用安全最佳实践。

#### 学术层面: 研究与人才培养

学术界在软件供应链安全领域开展了一系列前沿研究。与政治层面的法规驱动不同，学术层面的行动更多依赖于科研机构的创新研究和人才培养。

**SBOM标准研究**: 在软件物料清单(SBOM)方面，NTIA奠定SBOM标准格式后，大量学术研究者围绕SBOM展开。AA22和MGD24系统分析了超过80个SBOM工具，并从工具原理、支持格式、功能性等维度进行了综合对比。SWC24通过业界调研，总结出SBOM的实际用例、价值以及应用痛点。NRP25通过对GitHub平台使用SBOM工具的开源仓库进行调研，揭示SBOM的实际落地存在差距。WWL26调研了现有SBOM工具对SPDX/CycloneDX格式的遵守度，识别出一致性差、准确率低、标准待完善等问题。

**第三方库(TPL)检测与风险识别**: TPL检测是构建SBOM的基础，尽管现代软件开发技术已经建立起比较完善的开源引用和可视化机制，但实践中依然存在难以准确获取SBOM的问题。BBD16提出了一种Android第三方库检测方法，通过提取库的API轮廓并与应用程序进行匹配，能够在无需源码的情况下准确识别应用中所使用的TPL。KWLO17针对代码复制的场景，提出了一种基于抽象语法树的漏洞代码克隆检测方法，能够识别源代码中存在的已知漏洞模式，并在多个大型代码仓库中发现了大量未修补的漏洞实例。DBX17通过二进制特征(字符串常量、控制流图、模糊签名、包结构分层索引)检测Android中的TPL及版本，由此识别潜在的许可证违规和已知/1-day漏洞。

**FOSS漏洞检测与传播分析**: 漏洞检测与传播分析是软件供应链安全研究的热点。传统方法基于元信息提取TPL和版本，然后查询NVD漏洞库，存在误报较高的问题，PPS20提出代码中心(code-centric)和使用感知(usage-based)方法，结合静态/动态分析判断漏洞代码是否可达和被实际使用，是业界的一次大规模应用。针对不同开源生态，WCH20、PSS21、TXL22、LCF22等分别通过对Maven、PyPI、GitHub、NPM等平台数千项目开展实证研究，揭示了漏洞传播链路长、影响范围广、修复速度慢、透明度低等问题。

**供应链攻击检测**: 软件供应链攻击是近年来学术界高度关注的研究方向。2003年LEVY03就提出了针对软件供应链投毒这一攻击向量。OPSM20和LPM23分别通过实证研究系统性梳理了FOSS供应链攻击的类型和方法。OS23系统梳理了供应链攻击检测的方法，从实用性角度对各类方法进行了综合评估，指出大量学术工具存在高误报且难以落地的问题，并进一步提出包括高质量数据集、开发面向工业就绪工具以及结合AI提高可解释性等未来方向。

**人才培养**: 人才培养方面，OpenSSF作为全球软件供应链安全(SSCS)教育的核心推动者，制定了明确的开发者安全教育路线图，提供包括免费在线课程在内的公共培训服务，已成为许多知名企业的内训课程。高校领域，普渡大学发起SecureChain项目构建包含1050万组件和440000漏洞的知识图谱，用于研究、教育和科技创新。纽约大学、苏黎世联邦理工等知名高校开设开源供应链风险课程等。

与安全领域传统的检测、补丁等思路不同，OSTD22系统性提出了安全设计属性的概念，该项研究通过安全事件分析，把软件供应链攻击抽象为4个通用阶段: 妥协(Compromise)、篡改(Alteration)、传播(Propagation)和利用(Exploitation)，并由此提出3个重要的安全属性: 透明度(Transparency)、有效完整性(Validity)、分离性(Separation)，作为评估任何供应链安全机制的"黄金标准"。

#### 产业层面: 产品与服务

安全行业和软件供应商正在开发多种工具和服务来应对软件供应链安全挑战。根据Gartner和Forrester等分析机构的定义，软件供应链安全产品主要涵盖以下几大类别: 软件成分分析(SCA)、软件物料清单(SBOM)管理、签名与验证、二进制/固件分析工具、应用安全态势管理(ASPM)等。

**软件成分分析工具**

软件成分分析(Software Composition Analysis, SCA)是供应链安全领域最成熟的产品类别，通过分析应用的依赖清单识别已知漏洞、许可证合规问题和风险组件。

商业工具方面，Snyk是市场上最知名的SCA平台之一，支持NPM、Maven、PyPI、Go、Cargo等主流生态系统。Snyk提供漏洞数据库、自定义规则引擎、修复建议自动生成等功能，并与GitHub、GitLab、Jenkins等代码托管和CI/CD平台深度集成。WhiteSource(现Mend.io)同样是最早进入SCA领域的厂商之一，支持超过200种编程语言和生态系统，提供漏洞优先级排序、许可证风险评估、合规报告等功能。BlackDuck则专注于企业级市场，提供全面的开源组件识别、漏洞管理和合规审计能力。类似商业工具还有FOSSA、Checkmarx SCA等。

免费/开源工具方面，OWASP Dependency-Check是经典的开源SCA工具，通过集成NVD数据库检测Java、.NET、Ruby、Python等项目的依赖漏洞。各生态社区也建设了自有SCA和漏洞检测能力，例如npm audit，python safety，ruby bundler audit等。代码托管平台GitHub 通过收购Dependabot，不仅为托管项目提供漏洞警报，还能自动创建拉取请求来升级存在漏洞的依赖。

**SBOM生成与管理**

主流SCA工具大都支持SBOM生成与管理，如前文提到的Snyk、WhiteSource、Black Duck、FOSSA等，都能够自动扫描代码仓库并生成符合SPDX、CycloneDX或SWID标准的SBOM文档。部分企业还提供专门的SBOM管理平台，例如Cybeats SBOM Studio，Keysight SBOM Studio等，支持SBOM的存储、版本管理、分发和验证。

免费/开源工具方面，SPDX工具链(SPDX Tools)提供了完整的SBOM生成能力；syft是开源的镜像和文件系统SBOM生成工具；cyclonedx-cli支持CycloneDX格式的生成和转换；Microsoft SBOM Tool支持多种输出格式；ScanCode Toolkit能够识别项目中版权、许可证、漏洞等内容并支持SBOM生成。

**软件签名与验证**

软件签名和验证是确保供应链可信性的关键技术。Sigstore是近年来最具影响力的开源项目之一，由Google、Red Hat、普渡大学等联合发起，旨在简化开源软件的签名和验证流程。Sigstore的核心组件包括: cosign(容器镜像签名工具)、fulcio(证书颁发服务)、rekor(透明日志服务)，实现了无需密钥管理的软件签名体验。2024年，Sigstore正式推出1.0版本，已被Kubernetes、Istio、Tekton等重要开源项目采用。in-toto提供构建provenance证明，确保软件构建过程的完整性和可追溯性。TUF(The Update Framework)是软件更新安全的基础框架，被Python pip、RubyGems等包管理器采用。

**二进制/固件分析工具**

二进制和固件分析工具用于检测闭源软件或无法获取源码的场景中的供应链风险。

商业工具方面，BlackDuck Binary Analysis通过指纹匹配识别二进制中的开源组件、支持固件扫描和无源代码分析、Finite State更专注于IoT/嵌入式/固件领域、类似工具还有NetRise、Exiger、Cybellum和ONEKEY等。

免费/开源工具方面，Syft不仅支持源码扫描，还支持容器镜像和文件系统的SBOM生成；EMBA支持固件提取、静态/动态分析、导出漏洞报告等。FACT(Firmware Analysis and Comparison Tool)支持固件比较、相似性分析、组件提取等功能。

**应用安全态势管理**

应用安全态势管理(Application Security Posture Management, ASPM)是将供应链安全纳入整体应用安全管理的新兴领域，ASPM的目标是帮助组织从"工具孤岛"转向"统一应用安全风险视图"。

商业工具方面，代表产品有Apiiro，Cycode，OX Security和ArmorCode等。

免费/开源工具方面，该领域覆盖完整ASPM功能的产品较少，通常采用工具链组合实现，例如前文提到的OWASP Dependency-Track，提供SCA检测和SBOM管理；OpenSSF Scorecard提供开源项目的安全评分，评估项目的安全最佳实践遵守情况；OSV-Scanner提供公共漏洞数据库查询。

综合来看，商业层面的供应链安全产品已经形成较为完整的生态，从SCA扫描、SBOM管理、签名验证到安全态势管理，覆盖了软件生命周期的各个环节。然而，工具成熟度和SBOM标准一致性仍是业界面临的主要挑战。

### 未来

WBH25从代码依赖、构建、人这三个攻击向量的角度讨论了FOSS供应链领域的发展方向:

代码依赖方面，当前以"检测"为主要目的进一步转向至"可行动决策支持"和"数据完善"。具体而言:

1. 针对FOSS选型的场景，通过改进当前以Scorecard为代表的指标系统或提出新指标，实现开源生态、工具开发者和用户之间的共识指标。

2. 针对CVE完整性和一致性不足、数据质量较差的问题，通过自动化手段加强CVE披露质量和效率。鼓励开源生态主动公布历史发布的恶意软件，改进公共恶意软件数据集并促进检测能力。

3. 针对检测工具高误报问题，从开发者视角重新设计检测工具，减少误报困扰，推动工具实际落地。

4. 针对不同漏洞平台、生态数据不一致问题，推动OSV等统一标准元数据，实现跨平台数据交换框架。

构建方面，从"遗留环境改造"发展到"全平台透明性"。

1. 透明性，从传统"SBOM生成"到"起源证明生成"，实现满足SLSA标准的全CI/CD流程透明性。开源生态内置SBOM生成能力，进一步实现跨生态SBOM生成。

2. 一致性，降低代码签名技术使用门槛，使其在更广泛生态中落地，普及代码一致性验证。

3. 信任，加强可重现构建，消除构建过程中的非确定性部分。

4. CI/CD漏洞，软件威胁模型覆盖构建基础设施，检测、预防、减少CI/CD环境的漏洞。

除了技术因素外，人始终是FOSS供应链安全的重要环节，随着LLM技术普及，钓鱼和鱼叉式钓鱼攻击会更加高级，内部威胁将成为主要脆弱面。因此推动教育培训、法律法规、组织内行为监控和自适应安全协议也会变得愈加重要。

除上述三个主要攻击向量外，FOSS供应链领域的其它发展主题还涉及:

1. 提高SBOM生成/消费的准确性、Vulnerability Exploitability Exchange(VEX)在漏洞可达性、可利用性验证等方面的自动化和实际落地。

2. 应对LLM技术介入SDLC全链路引发的新风险，包括漏洞代码、依赖幻觉、提示注入和恶意代码生成问题，以及LLM自身在训练阶段潜在的AIBOM问题等。

3. 进一步统一软件供应链相关标准、指南、框架，当前已经推出了ISO/IEC 27036, GB/T 43698-2024, NIST SP 800-218, NIST SP 800-161, S2C2F以及最被产业界广泛采纳的SLSA等。这些标准内容繁杂亟待统一，降低实践者成本，才能真正有效使软件供应链管理落地。

### 结论

本文从定义、历史和现状出发，详细讨论了软件供应链，尤其是FOSS供应链管理面临的挑战和各方措施，展望未来，标准化推进、安全左移、可信计算以及开源生态治理将是主要发展趋势。同时，由于软件供应链管理体系的建设仍处于早期阶段。大量历史遗留代码需要审计，新兴的供应链攻击手法不断涌现，不同国家和地区的监管要求尚待协调。企业和开发者需要持续关注这一领域，将供应链安全纳入整体安全战略，共同构建更安全的软件生态。唯有如此，才能在享受开源红利的同时，有效防范供应链风险，确保产业可持续发展。

黑客已死，黑客精神长存。

### 引用

FKRD24, [Census III of Free and Open Source Software](https://www.linuxfoundation.org/research/census-iii?hsLang=en)

ML76, [An Act for the general revision of the Copyright Law, title 17 of the United States Code, and for other purposes](https://www.congress.gov/bill/94th-congress/senate-bill/22)

KW80, [Computer Software Copyright Act of 1980](https://www.congress.gov/bill/96th-congress/house-bill/6934)

PG04, [Hackers & Painters: Big Ideas from the Computer Age](https://en.wikipedia.org/wiki/Hackers_%26_Painters)

RS85, [Copyleft](https://en.wikipedia.org/wiki/Copyleft)

GNU85, [GNU Project](https://www.gnu.org/)

FSF85, [Free Software Foundation](https://www.fsf.org/)

GPL89, [GNU General Public License](https://en.wikipedia.org/wiki/GNU_General_Public_License)

LBT91, [Linux Kernel](https://www.kernel.org/)

ESR99, [The Cathedral and the Bazaar](https://en.wikipedia.org/wiki/The_Cathedral_and_the_Bazaar)

OSI99, [Open Source Initiative](https://opensource.org/)

OSD06, [The Open Source Definition](https://opensource.org/osd)

OSI26, [OSI Approved Licenses](https://opensource.org/licenses)

FOSS, [Free and open-source software](https://en.wikipedia.org/wiki/Free_and_open-source_software)

ISO09, [ISO/IEC 19770](https://en.wikipedia.org/wiki/ISO/IEC_19770)

RR14, [Cyber Supply Chain Management and Transparency Act of 2014](https://www.congress.gov/bill/113th-congress/house-bill/5793)

WH21, [Executive Order 14028, Improving the Nation's Cybersecurity](https://www.federalregister.gov/documents/2021/05/17/2021-10460/improving-the-nations-cybersecurity)

NIST21, [Secure Software Development Framework](https://csrc.nist.gov/projects/ssdf)

NTIA21, [The Minimum Elements For a Software Bill of Materials (SBOM)](https://www.ntia.gov/report/2021/minimum-elements-software-bill-materials-sbom)

DOD24, [Cybersecurity Maturity Model Certification (CMMC) Program](https://www.federalregister.gov/documents/2024/10/15/2024-22905/cybersecurity-maturity-model-certification-cmmc-program)

EU20, [NIS2 Directive: securing network and information systems](https://digital-strategy.ec.europa.eu/en/policies/nis2-directive)

EU23, [Cyber Resilience Act](https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act)

UK22, [Product Security and Telecommunications Infrastructure Act 2022](https://www.legislation.gov.uk/ukpga/2022/46/contents)

CN21, [关键信息基础设施安全保护条例](https://www.gov.cn/gongbao/content/2021/content_5636138.htm)

CN22, [网络安全审查办法](https://www.cac.gov.cn/2022-01/04/c_1642894602182845.htm)

CN24, [网络安全技术 软件供应链安全要求](https://openstd.samr.gov.cn/bzgk/gb/newGbInfo?hcno=94FEB278E715BD48566C48804F1A56EC)

CN25, [全国人民代表大会常务委员会关于修改《中华人民共和国网络安全法》的决定](http://www.npc.gov.cn/npc/c1773/c1848/c21114/wlaqfxz/wlaqfxz002/202511/t20251103_449242.html)

NIST22, [Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)

NIST25, [Secure Software Development Framework (SSDF) Version 1.2: Recommendations for Mitigating the Risk of Software Vulnerabilities](https://csrc.nist.gov/pubs/sp/800/218/r1/ipd)

SPDX10, [The System Package Data Exchange](https://spdx.dev/)

CLDX17, [CycloneDX: The International Standard for Bill of Materials](https://cyclonedx.org/)

LIDB26, [ScanCode LicenseDB](https://scancode-licensedb.aboutcode.org/)

OSSF, [The Open Source Security Foundation](https://openssf.org/)

AO22, [Alpha-Omega](https://openssf.org/community/alpha-omega/)

SC20, [Scorecard](https://openssf.org/projects/scorecard/)

SS22, [Sigstore](https://openssf.org/community/sigstore/)

BPB16, [Best Practices Badge Program](https://openssf.org/projects/best-practices-badge/)

SLSA, [Supply-chain Levels for Software Artifacts](https://slsa.dev/)

CAOS, [Community Health Analytics in Open Source Software](https://chaoss.community/)

AA22, [SoK: A Framework for and Analysis of Software Bill of Materials Tools](https://inldigitallibrary.inl.gov/sites/sti/sti/Sort_63474.pdf)

MGD24, [A Landscape Study of Open Source and Proprietary Tools for Software Bill of Materials (SBOM)](https://arxiv.org/abs/2402.11151)

SWC24, [BOMs Away! Inside the Minds of Stakeholders: A Comprehensive Study of Bills of Materials for Software Systems](https://dl.acm.org/doi/10.1145/3597503.3623347)

NRP25, [On the adoption of software bill of materials in open-source software projects](https://dl.acm.org/doi/10.1016/j.jss.2025.112540)

WWL26, [A Large Scale Empirical Analysis on the Adherence Gap between Standards and Tools in SBOM](https://dl.acm.org/doi/10.1145/3788692)

BBD16, [Reliable Third-Party Library Detection in Android and its Security Applications](https://github.com/reddr/LibScout?tab=readme-ov-file)

KWLO17, [VUDDY: A Scalable Approach for Vulnerable Code Clone Discovery](https://ieeexplore.ieee.org/document/7958600)

DBX17, [Identifying Open-Source License Violation and 1-day Security Risk at Large Scale](https://dl.acm.org/doi/10.1145/3133956.3134048)

LEVY03, [Poisoning the Software Supply Chain](https://ieeexplore.ieee.org/document/1203227)

OPSM20, [Backstabber’s Knife Collection: A Review of Open Source Software Supply Chain Attacks](https://dl.acm.org/doi/10.1007/978-3-030-52683-2_2)

LPM23, [SoK: Taxonomy of Attacks on Open-Source Software Supply Chains](https://ieeexplore.ieee.org/document/10179304)

OS23, [SoK: Practical Detection of Software Supply Chain Attacks](https://dl.acm.org/doi/10.1145/3600160.3600162)

PPS20, [Detection, assessment and mitigation of vulnerabilities in open source dependencies](https://link.springer.com/article/10.1007/s10664-020-09830-x)

WCH20, [An Empirical Study of Usages, Updates and Risks of Third-Party Libraries in Java Projects](https://ieeexplore.ieee.org/document/9240619)

PSS21, [Out of sight, out of mind? How vulnerable dependencies affect open-source projects](https://dl.acm.org/doi/abs/10.1007/s10664-021-09959-3)

TXL22, [Towards Understanding Third-party Library Dependency in C/C++ Ecosystem](https://dl.acm.org/doi/10.1145/3551349.3560432)

LCF22, [Demystifying the Vulnerability Propagation and Its Evolution via Dependency Trees in the NPM Ecosystem](https://ieeexplore.ieee.org/document/9794026)

OSTD22, [SoK: Analysis of Software Supply Chain Security by Establishing Secure Design Properties](https://dl.acm.org/doi/10.1145/3560835.3564556)

WBH25, [Research Directions in Software Supply Chain Security](https://dl.acm.org/doi/10.1145/3714464)