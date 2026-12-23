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


<style>
@keyframes bannerPop {
  0%   { transform: scale(1); }
  50%  { transform: scale(1.03); }
  100% { transform: scale(1); }
}
.open-banner {
  display: block;
  background: linear-gradient(90deg, #1565c0, #42a5f5);
  color: #ffffff;
  text-align: center;
  font-weight: bold;
  font-size: 18px;
  padding: 12px 18px;
  border-radius: 8px;
  margin: 0 0 28px 0;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.15);
  text-decoration: none;
  animation: bannerPop 1.8s ease-in-out infinite;
}
.open-banner:hover {
  color: #ffffff;
  background: linear-gradient(90deg, #0d47a1, #1e88e5);
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.25);
  text-decoration: none;
}
</style>

<a class="open-banner" href="mailto:liangrj5@gmail.com?subject=Internship%2FCollaboration%20Opportunity">🚀 Open for Internship Opportunities and Collaboration</a>


# About Me
<span class='anchor' id='about-me'></span>

I am Renjie Liang, a Ph.D. student at the University of Florida (UF), where I serve as a research assistant in the Health Outcomes & Biomedical Informatics (HOBI) department. My research interests focus on medical image report generation using Large Language Models (LLMs), particularly for 3D CT images. My recent work includes compressing 3D CT visual tokens (ORCA), forecasting encoder performance with a lightweight probe (CheapCT), retrieval-augmented report generation (AdaRAG-CT), contrastive decoding that makes a report generator state what it has detected (SelfCue), and an agent with a learnable rule memory that revises each section of a generated report.
My goal is to develop amazing models with real-world data to reduce the tedious workload for medical scripting and improve its quality. Eventually, I hope to contribute to the advancement of medical report generation and improve healthcare outcomes for humanity.


# Publications
<span class='anchor' id='publications'></span>
please refer to [google scholar](https://scholar.google.com/citations?user=1s5SSfkAAAAJ&hl) page to check all my publications. (* Equal Contribution)


<table style="MARGIN-BOTTOM: 10px; FONT-SIZE: 13px; BORDER-COLLAPSE: collapse; TEXT-ALIGN: left; WIDTH: 98%; BACKGROUND-COLOR: #f6fbfe">
  <tbody>
  <tr>
    <td class="left" style="FONT-SIZE: 10px; TEXT-ALIGN: center; WIDTH: 60px; BACKGROUND-COLOR: #e2eff9"><a href="https://arxiv.org/pdf/2607.22771" target="_blank"><img src="./images/pdf.png" width="100" height="100"></a></td>
    <td><span class="title" style="FONT-WEIGHT: bold">When Do Cheap Probes Predict Expensive Training? Probing 3D-CT Encoders for Text Generation</span>
      <br> <b>Renjie Liang</b>, Zijian Xu, Jinqian Pan, Chengkun Sun, Zhengkang Fan, Shawn Li, You Qin, Mei Liu, Jie Xu
    <br>ICLR 2027&nbsp;&nbsp;
  </td>
  </tr>
 </tbody>
</table>


<table style="MARGIN-BOTTOM: 10px; FONT-SIZE: 13px; BORDER-COLLAPSE: collapse; TEXT-ALIGN: left; WIDTH: 98%; BACKGROUND-COLOR: #f6fbfe">
  <tbody>
  <tr>
    <td class="left" style="FONT-SIZE: 10px; TEXT-ALIGN: center; WIDTH: 60px; BACKGROUND-COLOR: #e2eff9"><a href="https://arxiv.org/pdf/2612.35529" target="_blank"><img src="./images/pdf.png" alt="Read the survey PDF" width="100" height="100"></a></td>
    <td><span class="title" style="FONT-WEIGHT: bold">A Survey of 3D CT Report Generation: From Volume to Text</span>
      <br> <b>Renjie Liang</b>
    <br>arXiv 2026&nbsp;&nbsp;
  </td>
  </tr>
 </tbody>
</table>


<table style="MARGIN-BOTTOM: 10px; FONT-SIZE: 13px; BORDER-COLLAPSE: collapse; TEXT-ALIGN: left; WIDTH: 98%; BACKGROUND-COLOR: #f6fbfe">
  <tbody>
  <tr>
    <td class="left" style="FONT-SIZE: 10px; TEXT-ALIGN: center; WIDTH: 60px; BACKGROUND-COLOR: #e2eff9"><a href="https://arxiv.org/pdf/2609.31788" target="_blank"><img src="./images/pdf.png" width="100" height="100"></a></td>
    <td><span class="title" style="FONT-WEIGHT: bold">SelfCue: Making a 3D CT Report Generator Say What It Already Knows</span>
      <br> <b>Renjie Liang</b>, Yang Yang, Jinqian Pan, Zhengkang Fan, Chengkun Sun, Jie Xu
    <br>arXiv 2026&nbsp;&nbsp;
  </td>
  </tr>
 </tbody>
</table>


<table style="MARGIN-BOTTOM: 10px; FONT-SIZE: 13px; BORDER-COLLAPSE: collapse; TEXT-ALIGN: left; WIDTH: 98%; BACKGROUND-COLOR: #f6fbfe">
  <tbody>
  <tr>
    <td class="left" style="FONT-SIZE: 10px; TEXT-ALIGN: center; WIDTH: 60px; BACKGROUND-COLOR: #e2eff9"><a href="https://arxiv.org/pdf/2608.00345" target="_blank"><img src="./images/pdf.png" width="100" height="100"></a></td>
    <td><span class="title" style="FONT-WEIGHT: bold">ORCA: ORgan-Centroid Aggregation for Training-Free 3D CT Visual Token Compression</span>
      <br> <b>Renjie Liang</b>, Zijian Xu, Jinqian Pan, Chengkun Sun, Zhengkang Fan, Shawn Li, You Qin, Mei Liu, Jie Xu
    <br>arXiv 2026&nbsp;&nbsp;
  </td>
  </tr>
 </tbody>
</table>


<table style="MARGIN-BOTTOM: 10px; FONT-SIZE: 13px; BORDER-COLLAPSE: collapse; TEXT-ALIGN: left; WIDTH: 98%; BACKGROUND-COLOR: #f6fbfe">
  <tbody>
  <tr>
    <td class="left" style="FONT-SIZE: 10px; TEXT-ALIGN: center; WIDTH: 60px; BACKGROUND-COLOR: #e2eff9"><a href="https://arxiv.org/pdf/2606.04365" target="_blank"><img src="./images/pdf.png" width="100" height="100"></a></td>
    <td><span class="title" style="FONT-WEIGHT: bold">Multi-Granularity 3D Kidney Lesion Characterization from CT Volumes</span>
      <br> <b>Renjie Liang</b>, Zhengkang Fan, Jinqian Pan, Chenkun Sun, Jiang Bian, Russell Terry, Jie Xu
    <br>arXiv 2026, submitted to Medical Image Analysis&nbsp;&nbsp;
  </td>
  </tr>
 </tbody>
</table>


<table style="MARGIN-BOTTOM: 10px; FONT-SIZE: 13px; BORDER-COLLAPSE: collapse; TEXT-ALIGN: left; WIDTH: 98%; BACKGROUND-COLOR: #f6fbfe">
  <tbody>
  <tr>
    <td class="left" style="FONT-SIZE: 10px; TEXT-ALIGN: center; WIDTH: 60px; BACKGROUND-COLOR: #e2eff9"><a href="https://arxiv.org/pdf/2603.15822" target="_blank"><img src="./images/pdf.png" width="100" height="100"></a></td>
    <td><span class="title" style="FONT-WEIGHT: bold">Beyond the Embedding Bottleneck: Adaptive Retrieval-Augmented 3D CT Report Generation</span>
      <br> <b>Renjie Liang</b>, Yiling Ma, Yang Xing, Zhengkang Fan, Jinqian Pan, Chengkun Sun, Li Li, Kuang Gong, Jie Xu
    <br>arXiv 2026&nbsp;&nbsp;
  </td>
  </tr>
 </tbody>
</table>


<table style="MARGIN-BOTTOM: 10px; FONT-SIZE: 13px; BORDER-COLLAPSE: collapse; TEXT-ALIGN: left; WIDTH: 98%; BACKGROUND-COLOR: #f6fbfe">
  <tbody>
  <tr>
    <td class="left" style="FONT-SIZE: 10px; TEXT-ALIGN: center; WIDTH: 60px; BACKGROUND-COLOR: #e2eff9"><a href="https://arxiv.org/pdf/2407.06597" target="_blank"><img src="./images/pdf.png" width="100" height="100"></a></td>
    <td><span class="title" style="FONT-WEIGHT: bold">TVR-Ranking: A Dataset for Ranked Video Moment Retrieval with  Imprecise  Queries</span>
      <br> <b>Renjie Liang</b>, Chongzhi Zhang, Li Li, Jing Wang, Xizhou Zhu, Aixin Sun
    <br>ACM SIGIR-AP 2025&nbsp;&nbsp;
  </td>
  </tr>
 </tbody>
</table>


<table style="MARGIN-BOTTOM: 10px; FONT-SIZE: 13px; BORDER-COLLAPSE: collapse; TEXT-ALIGN: left; WIDTH: 98%; BACKGROUND-COLOR: #f6fbfe">
  <tbody>
  <tr>
    <td class="left" style="FONT-SIZE: 10px; TEXT-ALIGN: center; WIDTH: 60px; BACKGROUND-COLOR: #e2eff9"><a href="https://arxiv.org/pdf/2503.06166" target="_blank"><img src="./images/pdf.png" width="100" height="100"></a></td>
    <td><span class="title" style="FONT-WEIGHT: bold">Secure On-Device Video OOD Detection Without Backpropagation</span>
      <br> Shawn Li, Peilin Cai, Yuxiao Zhou, Zhiyu Ni, <b>Renjie Liang</b>, You Qin, Yi Nian, Zhengzhong Tu, Xiyang Hu, Yue Zhao
    <br>ICCV 2025&nbsp;&nbsp;
  </td>
  </tr>
 </tbody>
</table>


<table style="MARGIN-BOTTOM: 10px; FONT-SIZE: 13px; BORDER-COLLAPSE: collapse; TEXT-ALIGN: left; WIDTH: 98%; BACKGROUND-COLOR: #f6fbfe">
  <tbody>
  <tr>
    <td class="left" style="FONT-SIZE: 10px; TEXT-ALIGN: center; WIDTH: 60px; BACKGROUND-COLOR: #e2eff9"><a href="https://arxiv.org/pdf/2506.23584" target="_blank"><img src="./images/pdf.png" width="100" height="100"></a></td>
    <td><span class="title" style="FONT-WEIGHT: bold">A Clinically-Grounded Two-Stage Framework for Renal CT Report Generation</span>
      <br> <b>Renjie Liang</b>, Zhengkang Fan, Jinqian Pan, Chenkun Sun, Bruce Daniel Steinberg, Russell Terry, Jie Xu
    <br>arXiv 2025&nbsp;&nbsp;
  </td>
  </tr>
 </tbody>
</table>


<table style="MARGIN-BOTTOM: 10px; FONT-SIZE: 13px; BORDER-COLLAPSE: collapse; TEXT-ALIGN: left; WIDTH: 98%; BACKGROUND-COLOR: #f6fbfe">
  <tbody>
  <tr>
    <td class="left" style="FONT-SIZE: 10px; TEXT-ALIGN: center; WIDTH: 60px; BACKGROUND-COLOR: #e2eff9"><a href="https://arxiv.org/pdf/2308.03725.pdf" target="_blank"><img src="./images/pdf.png" width="100" height="100"></a></td>
    <td><span class="title" style="FONT-WEIGHT: bold">Efficient Temporal Sentence Grounding in Videos with Multi-Teacher Knowledge Distillation</span> 
      <br> <b> Renjie Liang </b>, Yiming Yang, Hui Lu, Li Li
    <br>arXiv 2023&nbsp;&nbsp; 
  </td> 
  </tr>
 </tbody>
</table>


<table style="MARGIN-BOTTOM: 10px; FONT-SIZE: 13px; BORDER-COLLAPSE: collapse; TEXT-ALIGN: left; WIDTH: 98%; BACKGROUND-COLOR: #f6fbfe">
  <tbody>
  <tr>
    <td class="left" style="FONT-SIZE: 10px; TEXT-ALIGN: center; WIDTH: 60px; BACKGROUND-COLOR: #e2eff9"><a href="https://liziliao.github.io/papers/ACM_MM_2023_Weakly_VMR.pdf" target="_blank"><img src="./images/pdf.png" width="100" height="100"></a></td>
    <td><span class="title" style="FONT-WEIGHT: bold">Partial Annotation-based Video Moment Retrieval via Iterative Learning</span> 
      <br>Wei Ji, <b>Renjie Liang</b>, Lizi Liao, Hao Fei, Fuli Feng
    <br>ACM MM 2023&nbsp;&nbsp; 
  </td> 
  </tr>
 </tbody>
</table>


<table style="MARGIN-BOTTOM: 10px; FONT-SIZE: 13px; BORDER-COLLAPSE: collapse; TEXT-ALIGN: left; WIDTH: 98%; BACKGROUND-COLOR: #f6fbfe">
  <tbody>
  <tr>
    <td class="left" style="FONT-SIZE: 10px; TEXT-ALIGN: center; WIDTH: 60px; BACKGROUND-COLOR: #e2eff9"><a href="https://openaccess.thecvf.com/content/CVPR2023/papers/Ji_Are_Binary_Annotations_Sufficient_Video_Moment_Retrieval_via_Hierarchical_Uncertainty-Based_CVPR_2023_paper.pdf" target="_blank"><img src="./images/pdf.png" width="100" height="100"></a></td>
    <td><span class="title" style="FONT-WEIGHT: bold">Are Binary Annotations Sufficient? Video Moment Retrieval via Hierarchical Uncertainty-based Active Learning</span> 
      <br> Wei Ji, <b>Renjie Liang</b>, Zhedong Zheng, Wenqiao Zhang, Shengyu Zhang, Juncheng Li, Mengze Li, Tat-Seng Chua
    <br>CVPR 2023&nbsp;&nbsp; 
  </td> 
  </tr>
 </tbody>
</table>


# Work Experiences
<span class='anchor' id='work-experiences'></span>

<div>
  <p><strong>2024. Aug - Present</strong><br>
  Research Assistant, HOBI, University of Florida<br>
  Prof. <a href="https://hobi.med.ufl.edu/profile/xu-jie/" target="_blank">Jie Xu</a>
  </p>
</div>

<hr>

<div>
  <p><strong>2023. Apr - 2024. Aug</strong><br>
  Research Associate, S-Lab, Nanyang Technological University<br>
  Prof. <a href="https://scholar.google.com/citations?user=wyKGVKUAAAAJ&hl=zh-CN" target="_blank">Aixin Sun</a>
  </p>
</div>

<hr>

<div>
  <p><strong>2022. Feb - 2023. Apr</strong><br>
  Research Intern, NExT++, National University of Singapore<br>
  Prof. <a href="https://scholar.google.com/citations?user=Z9DWCBEAAAAJ&hl=zh-CN&oi=ao" target="_blank">Tat-Seng Chua</a> 
  and Postdoc <a href="https://jiwei0523.github.io/" target="_blank">Wei Ji</a>
  </p>
</div>

<hr>

<div>
  <p><strong>2020. Oct - 2021. Dec</strong><br>
  Engineer, Bytedance
  </p>
</div>


# Education
<span class='anchor' id='educations'></span>

<div>
  <p><strong>2024. Aug - Present</strong><br>
  Doctor of Philosophy in Biomedical Informatics<br>
  University of Florida, USA</p>
</div>

<hr>

<div>
  <p><strong>2018. Sep - 2020. Jun</strong><br>
  Master of Engineering in Computer Science<br>
  Sun Yat-sen University, China</p>
</div>

<hr>

<div>
  <p><strong>2013. Sep - 2017. Jun</strong><br>
  Bachelor of Engineering in Mining Engineering<br>
  Central South University, China</p>
</div>


  
<!--
# Educations


- Supervised by Prof. [Jie Xu](https://hobi.med.ufl.edu/profile/xu-jie/)
- Research on AI for healthcare



<div style="display: flex; justify-content: space-between; align-items: center;">
    <span style="margin: 0; font-weight: bold;"></span>
    <span style="text-align: right; font-weight: bold;"> </span>
</div>


# Work Experiences
<span class='anchor' id='work-experiences'></span>

<div style="display: flex; justify-content: space-between; align-items: center; width: 100%;">
    <span style="margin: 0; font-weight: bold; flex-grow: 1;">2023. Apr - 2024. Aug</span>
    <span style="margin: 0; font-weight: bold; flex-grow: 1; text-align: right;">Research Associate, S-Lab, NTU</span>
</div>

- Supervised by Prof. [Aixin Sun](https://scholar.google.com/citations?user=wyKGVKUAAAAJ&hl=zh-CN)
- Proposed a novel task, Ranked Video Moment Retrieval, and curated the TVR-Ranking dataset.
      

<div style="display: flex; justify-content: space-between; align-items: center;">
    <span style="margin: 0; font-weight: bold;">2022. Mar - 2023. Apr</span>
    <span style="text-align: right; font-weight: bold;">Research Intern, NExT++, NUS</span>
</div>

- Under the guidance of Prof. [Tat-Seng Chua](https://scholar.google.com/citations?user=Z9DWCBEAAAAJ&hl=zh-CN&oi=ao) and Postdoctoral Fellow [Wei Ji](https://jiwei0523.github.io/).
- Focused on information retrieval for multimodal data.

-->
         



<!--
# Honors and Awards
-->


<br>
<br>
