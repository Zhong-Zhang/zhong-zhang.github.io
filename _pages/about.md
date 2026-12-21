---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

{% include_relative include/bib.md %}

<!-- Bio -->
<span class='anchor' id='about-me'></span>
<h1><i class="fas fa-address-card" style="color: #6495ED;"></i> <span data-i18n="about.title">Bio</span></h1>

<p 
  data-i18n-inline
  data-lang-zh='现为 <a href="https://www.uestc.edu.cn">电子科技大学</a> <a href="https://www.scse.uestc.edu.cn">计算机科学与工程学院（网络空间安全学院）</a> 讲师，<a href="https://dm.uestc.edu.cn">数据挖掘实验室（DMLab）</a> 成员。此前在 <a href="https://www.tsinghua.edu.cn">清华大学</a> <a href="https://nlp.csai.tsinghua.edu.cn">自然语言处理实验室</a> 从事博士后研究工作，入选清华大学 <a href="https://postdoctor.tsinghua.edu.cn/info/zxtz/2097">“水木学者”</a> 计划，合作导师为 <a href="https://nlp.csai.tsinghua.edu.cn/~lzy/zh.html">刘知远</a> 教授。本科（2016）与博士（2023）均毕业于 <a href="https://www.uestc.edu.cn">电子科技大学</a>，博士导师为 <a href="https://dm.uestc.edu.cn">邵俊明</a> 教授。2022年曾在 <a href="https://www.umontreal.ca/">蒙特利尔大学</a> <a href="https://www-labs.iro.umontreal.ca/~liubang/">刘邦</a> 副教授课题组访学。'>

  I am currently a Lecturer at <a href="https://dm.uestc.edu.cn">DMLab</a>, <a href="https://www.scse.uestc.edu.cn/en/">School of Computer Science and Engineering (School of Cyber Security)</a>, <a href="https://en.uestc.edu.cn">University of Electronic Science and Technology of China (UESTC)</a>. Prior to this, I was a postdoctoral researcher in the "<a href="https://postdoctor.tsinghua.edu.cn/info/zxtz/2097">Shuimu Tsinghua Scholar Program</a>" at the <a href="https://nlp.csai.tsinghua.edu.cn">THUNLP</a> Lab, <a href="https://www.tsinghua.edu.cn/en/">Tsinghua University</a>, advised by Prof. <a href="https://nlp.csai.tsinghua.edu.cn/~lzy/">Zhiyuan Liu</a>. I received my B.E. (2016) and Ph.D. (2023) from <a href="https://en.uestc.edu.cn">UESTC</a>, advised by Prof. <a href="https://dm.uestc.edu.cn">Junming Shao</a>. In 2022, I was a visiting scholar at the <a href="https://www.umontreal.ca/">Université de Montréal</a>, working with Assoc. Prof. <a href="https://www-labs.iro.umontreal.ca/~liubang/">Bang Liu</a>.
</p>

<p 
  data-i18n-inline
  data-lang-zh='主要研究方向为预训练大模型与大模型智能体，重点关注GUI智能体与工具学习等方向。在ACL、ICLR、EMNLP、SIGIR、IJCAI等重要国际会议和期刊发表多篇学术论文，谷歌学术引用<a href="https://scholar.google.com/citations?user=NX5TeR4AAAAJ"><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>。'>
  My research interests lie in Large Language Models and LLM-based Agents, with a particular focus on GUI Agents and Tool Learning. My work has appeared at top-tier venues including ACL, ICLR, EMNLP, SIGIR, and IJCAI, with <a href='https://scholar.google.com/citations?user=NX5TeR4AAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>.
</p>

<p
  data-i18n-inline
  data-lang-zh='长期招收大模型智能体方向实习生，欢迎加入我们！'>
  We are seeking highly motivated interns who are interested in LLM Agents. Feel free to reach out!
</p>

<!-- News -->
<span class='anchor' id='news'></span>
<h1><i class="fas fas fa-fire" style="color: #6495ED;"></i> <span data-i18n="about.news">News</span></h1>
<ul style="list-style-type: disc; padding-left: 2rem;">
<li data-i18n-inline 
    data-lang-zh="2026.07：一篇关于多模态表征对齐的论文被ACMMM'26接收。"
    style="display: list-item; list-style-type: disc;">
    2026.07: One paper on modality alignment was accepted by ACMMM'26.
</li>
<li data-i18n-inline 
    data-lang-zh='<strong style="color:#c00">2026.06：近期有骗子冒用我的身份发送诈骗邮件，请小心防范。</strong>'
    style="display: list-item; list-style-type: disc;">
    <strong style="color:#c00">2026.06: Fraud Alert — Beware of recent scam emails impersonating me.</strong>
</li>
<li data-i18n-inline 
    data-lang-zh="2026.05：两篇关于智能体和开放类发现的论文被KDD'26接收。"
    style="display: list-item; list-style-type: disc;">
    2026.05: Two papers on LLM Agents and Generalized Category Discovery were accepted by KDD'26.
</li>
<li data-i18n-inline 
    data-lang-zh='2026.03：加入电子科技大学计算机科学与工程学院。'
    style="display: list-item; list-style-type: disc;">
    2026.03: Joined the School of Computer Science and Engineering, UESTC.
</li>
<li data-i18n-inline 
    data-lang-zh='2025.11：🏠🏠🏠 个人主页上线！'
    style="display: list-item; list-style-type: disc;">
    2025.11: 🏠🏠🏠 My new homepage is online!
</li>
</ul>

<!-- Publications -->
<span class='anchor' id='selected-publications'></span>
<h1><i class="fa fa-book" style="color: #6495ED;"></i> <span data-i18n="publications.title">Selected Publications</span></h1>

<p data-i18n-inline data-lang-zh='<strong>完整论文列表请见<a href="https://scholar.google.com/citations?user=NX5TeR4AAAAJ">谷歌学术</a></strong>'>
  <strong>See full publications at <a href="https://scholar.google.com/citations?user=NX5TeR4AAAAJ">Google Scholar</a></strong>
</p>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP Demo 2025</div><video src='videos/agentcpm-gui.mp4' width="100%" controls poster="images/paper_poster/agentcpm-gui-poster.png"></video></div></div>
<div class='paper-box-text' markdown="1">

[AgentCPM-GUI: Building Mobile-Use Agents with Reinforcement Fine-Tuning](https://aclanthology.org/2025.emnlp-demos.12/)

**Zhong Zhang**\*, Yaxi Lu\*, Yikun Fu, Yupeng Huo, Shenzhi Yang, Yesai Wu, Han Si, Xin Cong, Haotian Chen, Yankai Lin<sup>✉︎</sup>, Jie Xie, Wei Zhou, Wang Xu, Yuanheng Zhang, Zhou Su, Zhongwu Zhai, Xiaoming Liu, Yudong Mei, Jianming Xu, Hongyan Tian, Chongyi Wang, Chi Chen, Yuan Yao, Zhiyuan Liu<sup>✉︎</sup>, Maosong Sun<sup>✉︎</sup>
<a href="https://aclanthology.org/2025.emnlp-demos.12.pdf" class="paper-icon" data-tooltip="Download PDF"><i class="fas fa-file-pdf" style="color: #D32F2F;"></i></a>
<a href="#" class="paper-icon" data-tooltip="Copy Citation" data-cite-id="agentcpm" onclick="copyCitation('agentcpm'); return false;"><i class="fas fa-quote-left"></i></a>

[![GitHub](https://img.shields.io/github/stars/OpenBMB/AgentCPM-GUI?style=social&label=AgentCPM-GUI)](https://github.com/OpenBMB/AgentCPM-GUI) \| [![HF Model](https://img.shields.io/badge/🤗%20Hugging%20Face-blue?label=Model)](https://huggingface.co/openbmb/AgentCPM-GUI) \| [![HF Dataset](https://img.shields.io/badge/🤗%20Hugging%20Face-blue?label=Data)](https://huggingface.co/datasets/openbmb/CAGUI)

<ul style="list-style-type: disc; padding-left: 2rem;">
<li data-i18n-inline 
    data-lang-zh='AgentCPM-GUI是一个基于<a href="https://huggingface.co/openbmb/MiniCPM-V-2_6" class="no-tooltip">MiniCPM-V 2.6</a>（最新模型<a href="https://github.com/OpenBMB/MiniCPM-V" class="no-tooltip">地址</a>）所构建的GUI智能体模型，具有强大的GUI感知和推理能力，可自主操作手机并完成复杂任务。'
    style="display: list-item; list-style-type: disc;">
  AgentCPM-GUI is a GUI agent built upon <a href="https://huggingface.co/openbmb/MiniCPM-V-2_6" class="no-tooltip">MiniCPM-V 2.6</a> (latest update <a href="https://github.com/OpenBMB/MiniCPM-V" class="no-tooltip">here</a>), delivering strong GUI perception and enhanced reasoning for autonomously operating mobile phones.
</li>
</ul>

</div>
</div>

<div class='paper-box-text' markdown="1">
- <span class="badge-inline">ICLR 2025</span> [Learning Evolving Tools for Large Language Models](https://openreview.net/forum?id=wtrDLMFU9v). Guoxin Chen, **Zhong Zhang**<sup>✉︎</sup>, Xin Cong<sup>✉︎</sup>, Fangda Guo, Yesai Wu, Yankai Lin, Wenzheng Feng, Yasheng Wang
<a href="https://openreview.net/pdf?id=wtrDLMFU9v" class="paper-icon" data-tooltip="Download PDF"><i class="fas fa-file-pdf" style="color: #D32F2F;"></i></a>
<a href="#" class="paper-icon" data-tooltip="Copy Citation" data-cite-id="toolevo" onclick="copyCitation('toolevo'); return false;"><i class="fas fa-quote-left"></i></a>&nbsp;
[![GitHub](https://img.shields.io/github/stars/Chen-GX/ToolEVO?style=social&label=ToolEVO)](https://github.com/Chen-GX/ToolEVO)

- <span class="badge-inline">ACL 2025</span> [Learning to Generate Structured Output with Schema Reinforcement Learning](https://aclanthology.org/2025.acl-long.243/). Yaxi Lu\*, Haolun Li\*, Xin Cong, **Zhong Zhang**<sup>✉︎</sup>, Yesai Wu, Yankai Lin, Zhiyuan Liu, Fangming Liu<sup>✉︎</sup>, Maosong Sun
<a href="https://aclanthology.org/2025.acl-long.243.pdf" class="paper-icon" data-tooltip="Download PDF"><i class="fas fa-file-pdf" style="color: #D32F2F;"></i></a>
<a href="#" class="paper-icon" data-tooltip="Copy Citation" data-cite-id="schemaRL" onclick="copyCitation('schemaRL'); return false;"><i class="fas fa-quote-left"></i></a>&nbsp;
[![GitHub](https://img.shields.io/github/stars/thunlp/SchemaReinforcementLearning?style=social&label=SchemaRL)](https://github.com/thunlp/SchemaReinforcementLearning)

- <span class="badge-inline">EMNLP Demo 2024</span> [RepoAgent: An LLM-Powered Open-Source Framework for Repository-level Code Documentation Generation](https://aclanthology.org/2024.emnlp-demo.46/). Qinyu Luo\*, Yining Ye\*, Shihao Liang, **Zhong Zhang**<sup>✉︎</sup>, Yujia Qin, Yaxi Lu, Yesai Wu, Xin Cong, Yankai Lin, Yingli Zhang, Xiaoyin Che, Zhiyuan Liu<sup>✉︎</sup>, Maosong Sun
<a href="https://aclanthology.org/2024.emnlp-demo.46.pdf" class="paper-icon" data-tooltip="Download PDF"><i class="fas fa-file-pdf" style="color: #D32F2F;"></i></a>
<a href="#" class="paper-icon" data-tooltip="Copy Citation" data-cite-id="repoagent" onclick="copyCitation('repoagent'); return false;"><i class="fas fa-quote-left"></i></a>&nbsp;
[![GitHub](https://img.shields.io/github/stars/OpenBMB/RepoAgent?style=social&label=RepoAgent)](https://github.com/OpenBMB/RepoAgent)

- <span class="badge-inline">ACL 2023</span> [Fine-tuning Happens in Tiny Subspaces: Exploring Intrinsic Task-specific Subspaces of Pre-trained Language Models](https://aclanthology.org/2023.acl-long.95). **Zhong Zhang**, Bang Liu<sup>✉︎</sup>, Junming Shao<sup>✉︎</sup>
<a href="https://aclanthology.org/2023.acl-long.95.pdf" class="paper-icon" data-tooltip="Download PDF"><i class="fas fa-file-pdf" style="color: #D32F2F;"></i></a>
<a href="#" class="paper-icon" data-tooltip="Copy Citation" data-cite-id="subspace" onclick="copyCitation('subspace'); return false;"><i class="fas fa-quote-left"></i></a>

- <span class="badge-inline">Knowledge-Based Systems 2022</span> [Mixhead: Breaking the low-rank bottleneck in multi-head attention language models](https://doi.org/10.1016/j.knosys.2021.108075). **Zhong Zhang**, Nian Shao, Chongming Gao, Rui Miao, Qinli Yang, Junming Shao<sup>✉︎</sup>
<a href="/assets/pdf/mixhead.pdf" class="paper-icon" data-tooltip="Download PDF"><i class="fas fa-file-pdf" style="color: #D32F2F;"></i></a>
<a href="#" class="paper-icon" data-tooltip="Copy Citation" data-cite-id="mixhead" onclick="copyCitation('mixhead'); return false;"><i class="fas fa-quote-left"></i></a>

- <span class="badge-inline">EMNLP Findings 2020</span> [Revisiting Representation Degeneration Problem in Language Modeling](https://aclanthology.org/2020.findings-emnlp.46/). **Zhong Zhang**, Chongming Gao, Cong Xu, Rui Miao, Qinli Yang, Junming Shao<sup>✉︎</sup>
<a href="https://aclanthology.org/2020.findings-emnlp.46.pdf" class="paper-icon" data-tooltip="Download PDF"><i class="fas fa-file-pdf" style="color: #D32F2F;"></i></a>
<a href="#" class="paper-icon" data-tooltip="Copy Citation" data-cite-id="degeneration" onclick="copyCitation('degeneration'); return false;"><i class="fas fa-quote-left"></i></a>

<!-- ## Earlier Research -->
<ul style="list-style:none; padding-left:2rem; margin:0;">
  <li><h2><span data-i18n="publications.prior">Earlier Research</span></h2></li>
</ul>
- <span class="badge-inline">SIGIR 2023</span> [Alleviating matthew effect of offline reinforcement learning in interactive recommendation](https://doi.org/10.1145/3539618.3591636). Chongming Gao, Kexin Huang, Jiawei Chen<sup>✉︎</sup>, Yuan Zhang, Biao Li, Peng Jiang, Shiqi Wang, **Zhong Zhang**, Xiangnan He<sup>✉︎</sup>
<a href="https://arxiv.org/pdf/2307.04571" class="paper-icon" data-tooltip="Download PDF"><i class="fas fa-file-pdf" style="color: #D32F2F;"></i></a>
<a href="#" class="paper-icon" data-tooltip="Copy Citation" data-cite-id="matthew" onclick="copyCitation('matthew'); return false;"><i class="fas fa-quote-left"></i></a>&nbsp;&nbsp;![Award](https://img.shields.io/badge/SIGIR-Best%20Paper%20Award%20Honorable%20Mention?label=Best%20Paper%20Award%20Honorable%20Mention&labelColor=red&color=gray)

- <span class="badge-inline">DASFAA 2019</span> [Towards robust arbitrarily oriented subspace clustering](https://doi.org/10.1007/978-3-030-18576-3_17). **Zhong Zhang**, Chongming Gao, Chongzhi Liu, Qinli Yang, Junming Shao<sup>✉︎</sup>
<a href="/assets/pdf/Zhang2019_Chapter_TowardsRobustArbitrarilyOrient.pdf" class="paper-icon" data-tooltip="Download PDF"><i class="fas fa-file-pdf" style="color: #D32F2F;"></i></a>
<a href="#" class="paper-icon" data-tooltip="Copy Citation" data-cite-id="RAOSC" onclick="copyCitation('RAOSC'); return false;"><i class="fas fa-quote-left"></i></a>&nbsp;&nbsp;![Award](https://img.shields.io/badge/DASFAA-Best%20Paper%20Award?label=Best%20Paper%20Award&labelColor=red&color=gray)

- <span class="badge-inline">DASFAA 2019</span> [SemiSync: Semi-supervised clustering by synchronization](https://doi.org/10.1007/978-3-030-18590-9_45). **Zhong Zhang**, Didi Kang, Chongming Gao, Junming Shao<sup>✉︎</sup>
<a href="/assets/pdf/Zhang2019_Chapter_SemiSyncSemi-supervisedCluster.pdf" class="paper-icon" data-tooltip="Download PDF"><i class="fas fa-file-pdf" style="color: #D32F2F;"></i></a>
<a href="#" class="paper-icon" data-tooltip="Copy Citation" data-cite-id="semisync" onclick="copyCitation('semisync'); return false;"><i class="fas fa-quote-left"></i></a>

- <span class="badge-inline">IJCAI 2019</span> [Community Detection and Link Prediction via Cluster-driven Low-rank Matrix Completion](https://doi.org/10.24963/ijcai.2019/469). Junming Shao<sup>✉︎</sup>, **Zhong Zhang**, Zhongjing Yu, Jun Wang, Yi Zhao, Qinli Yang
<a href="https://www.ijcai.org/proceedings/2019/0469.pdf" class="paper-icon" data-tooltip="Download PDF"><i class="fas fa-file-pdf" style="color: #D32F2F;"></i></a>
<a href="#" class="paper-icon" data-tooltip="Copy Citation" data-cite-id="community-detection" onclick="copyCitation('community-detection'); return false;"><i class="fas fa-quote-left"></i></a>

- <span class="badge-inline">Schizophr Bull. 2019</span> [Classification of first-episode schizophrenia using multimodal brain features: a combined structural and diffusion imaging study](https://doi.org/10.1093/schbul/sby091). Sugai Liang, Yinfei Li, **Zhong Zhang**, Xiangzhen Kong, Qiang Wang, Wei Deng, Xiaojing Li, Liansheng Zhao, Mingli Li, Yajing Meng, Feng Huang, Xiaohong Ma, Xin-Min Li, Andrew J Greenshaw, Junming Shao, Tao Li<sup>✉︎</sup>
<a href="/assets/pdf/sby091.pdf" class="paper-icon" data-tooltip="Download PDF"><i class="fas fa-file-pdf" style="color: #D32F2F;"></i></a>
<a href="#" class="paper-icon" data-tooltip="Copy Citation" data-cite-id="schizophrenia" onclick="copyCitation('schizophrenia'); return false;"><i class="fas fa-quote-left"></i></a>

- <span class="badge-inline">DASFAA 2018</span> [Multi-view discriminative learning via joint non-negative matrix factorization](https://doi.org/10.1007/978-3-319-91458-9_33). **Zhong Zhang**, Zhili Qin, Peiyan Li, Qinli Yang, Junming Shao<sup>✉︎</sup>
<a href="/assets/pdf/Zhang2018_Chapter_Multi-viewDiscriminativeLearni.pdf" class="paper-icon" data-tooltip="Download PDF"><i class="fas fa-file-pdf" style="color: #D32F2F;"></i></a>
<a href="#" class="paper-icon" data-tooltip="Copy Citation" data-cite-id="nmf" onclick="copyCitation('nmf'); return false;"><i class="fas fa-quote-left"></i></a>

</div>

<!-- Research Grants -->
<span class='anchor' id='research-grants'></span>
<h1><i class="fa fa-university" style="color: #6495ED;"></i> <span data-i18n="grants.title">Research Grants</span></h1>
<ul style="list-style-type: disc; padding-left: 2rem;">
<li data-i18n-inline 
    data-lang-zh='2027-2029，项目负责人，国家自然科学基金，青年科学基金项目'
    style="display: list-item; list-style-type: disc;">
    2027-2029, PI, National Natural Science Foundation of China, Young Scientists Fund.
</li>
<li data-i18n-inline 
    data-lang-zh='2025-2026，项目负责人，中国博士后科学基金，面上项目'
    style="display: list-item; list-style-type: disc;">
    2025-2026, PI, China Postdoctoral Science Foundation, General Program.
</li>
<li data-i18n-inline 
    data-lang-zh='2024-2026，项目负责人，中国博士后科学基金，国家资助博士后研究人员计划'
    style="display: list-item; list-style-type: disc;">
    2024-2026, PI, China Postdoctoral Science Foundation, Postdoctoral Fellowship Program.
</li>
</ul>

<!-- Invited Talks -->
<span class='anchor' id='invited-talks'></span>
<h1><i class="fa fa-microphone" style="color: #6495ED;"></i> <span data-i18n="talks.title">Invited Talks</span></h1>
<ul style="list-style-type: disc; padding-left: 2rem;">
<li data-i18n-inline
    data-lang-zh='2025.11，GUI智能体，华为报告'
    style="display: list-item; list-style-type: disc;">
    2025.11, GUI Agents Tutorial, Huawei Talk.
</li>
<li data-i18n-inline
    data-lang-zh='2025.08，大模型研究起步与个人发展心得分享，CCL 2025'
    style="display: list-item; list-style-type: disc;">
    2025.08, Getting Started with LLM Research, CCL 2025.
</li>
<li data-i18n-inline
    data-lang-zh='2025.06，AgentCPM-GUI：基于强化微调构建的GUI智能体'
    style="display: list-item; list-style-type: disc;">
    2025.06, AgentCPM-GUI: Building Mobile-Use Agents with Reinforcement Fine-Tuning, Wisemodel Talk.
</li>
<li data-i18n-inline
    data-lang-zh='2024.08，大模型驱动的自主智能体，MLNLP 2024'
    style="display: list-item; list-style-type: disc;">
    2024.08, Large Language Model-driven Autonomous Agents, MLNLP 2024.
</li>
<li data-i18n-inline
    data-lang-zh='2024.08，大模型前沿技术，InfiniTensor 2024'
    style="display: list-item; list-style-type: disc;">
    2024.08, Latest Advances in LLMs, InfiniTensor 2024.
</li>
</ul>

<!-- Professional Services -->
<span class='anchor' id='professional-services'></span>
<h1><i class="fa fa-id-badge" style="color: #6495ED;"></i> <span data-i18n="services.title">Professional Services</span></h1>
<div class="service-scroll" markdown="1">

<h3><span data-i18n="services.ac">Area Chair</span></h3>
1. ARR Area Chair, Oct 2025, Jan 2026, Oct 2026

<h3><span data-i18n="services.cr">Conference Reviewer</span></h3>
1. ICLR 2025, 2026, 2027
2. ACL 2024, 2025, 2026
3. EMNLP 2024, 2025, 2026
4. NeurIPS ~~2026~~
5. NLPCC 2024, 2025, 2026
6. KDD 2026
7. ECMLPKDD 2025, 2026
8. ACM MM 2026, 2027
9. AAAI 2025, 2026, 2027
10. WWW 2027
11. CVPR 2027
12. EMNLP DocInsights Workshop 2026
13. ACL Student Research Workshop 2026
14. WiNLP Workshop 2024
15. DLG4NLP Workshop Technical Program Committee 2022

<h3><span data-i18n="services.jr">Journal Reviewer</span></h3>
1. Information Sciences. 2022, 2025, 2026
2. Neural Networks. 2022, 2023, 2024
3. Information Fusion. 2025
4. Neurocomputing. 2022, 2024
5. AI Open. 2024, 2025
6. Science China Information Sciences. 2025
7. Knowledge Based Systems. 2026
8. Chinese Journal of Computers. 2026
9. Transactions on Big Data. 2026
10. Acta Electronica Sinica. 2026
11. Journal of Computer Research and Development. 2026

</div>

<!-- Teaching -->
<span class='anchor' id='teaching'></span>
<h1><i class="fa fa-graduation-cap" style="color: #6495ED;"></i> <span data-i18n="teaching.title">Teaching</span></h1>
<h3><span data-i18n="teaching.ta">Teaching Assistant</span></h3>
<ul style="list-style-type: disc; padding-left: 2rem;">
<li data-i18n-inline
    data-lang-zh='《大数据分析与挖掘》（英）：2017春、2020春'
    style="display: list-item; list-style-type: disc;">
    Big Data Analysis and Mining (EN): Spring 2017, Spring 2020
</li>

<li data-i18n-inline
    data-lang-zh='《数据挖掘与大数据分析》：2019春'
    style="display: list-item; list-style-type: disc;">
    Data Mining and Big Data Analysis: Spring 2019
</li>

<li data-i18n-inline
    data-lang-zh='《概率论与数理统计》（英）：2016秋'
    style="display: list-item; list-style-type: disc;">
    Probability and Statistics (EN): Autumn 2016
</li>

</ul>
