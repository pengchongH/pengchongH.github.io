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

<span class='anchor' id='about-me'></span>

# About Me

I am a fourth-year Ph.D. candidate in the [Department of Computer Science](https://engineering.wayne.edu/computer-science) at [Wayne State University](https://wayne.edu/), advised by Prof. [Zhizhong Han](https://h312h.github.io/). I obtained my B.S. degree from [Sichuan University](https://en.scu.edu.cn/) and my M.S. degree from [Tongji University](https://en.tongji.edu.cn/). My research focuses on 3D computer vision, with an emphasis on scalable 3D scene representations and advancing SLAM systems to achieve greater robustness, accuracy, efficiency, and scalability. I work on leveraging deep learning and modern 3D representations to improve localization, mapping, and real-time performance in complex environments. 



# 🔥 News 
- *2026.12*: &nbsp;🎉🎉 Our paper FlowPlanar-SLAM is accepted to **AAAI 2027**!
- *2026.04*: &nbsp;🎉🎉 I won the **Michael E. Conrad Award** in the academic year 2025-2026 (The sole awardee among graduates in the Department of Computer Science, Wayne State University)!
- *2026.03*: &nbsp;🎉🎉 I will join Amazon as an Applied Scientist Intern this summer!
- *2026.03*: &nbsp;🎉🎉 I won the **Graduate Student Professional Travel Award**!
- *2026.02*: &nbsp;🎉🎉 Our paper SGAD-SLAM is accepted to **CVPR 2026**!

<details markdown="1" style="position: relative; z-index: 1;">
<summary style="cursor: pointer; color: #52adc8;">More news</summary>

- *2025.05*: &nbsp;🎉🎉 I won the **Graduate Student Professional Travel Award**!
- *2025.05*: &nbsp;🎉🎉 Our paper VTGaussian-SLAM is accepted to **ICML 2025**!
- *2023.09*: &nbsp;🎉🎉 I won the **Graduate Student Professional Travel Award**!
- *2023.09*: &nbsp;🎉🎉 Our paper DFPrior is accepted to **NeurIPS 2023**!
- *2022.08*: &nbsp;🎉🎉 I won the **Thomas C. Rumble University Graduate Fellowship**!

</details>

# 📝 Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2027</div><video src="images/FlowPlanar-SLAM.mp4" 
             autoplay loop muted playsinline 
             style="width:100%; height:auto;">
      </video></div></div>
<div class='paper-box-text' markdown="1">

<strong>RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations</strong><br>
    <!-- Author list -->
    <em>
      <strong><a href="https://pengchongh.github.io/" target="_blank">Pengchong Hu</a></strong>, 
      <a href="https://h312h.github.io/" target="_blank">Zhizhong Han</a>
    </em><br>
    <i>AAAI, 2027</i><br>
    <a href="https://arxiv.org/abs/2612.11255">[Paper]</a>
    <a href="https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project/" style="margin-left: 10px;">[Project]</a>
    <a href="https://github.com/MachinePerceptionLab/FlowPlanar-SLAM" style="margin-left: 10px;">[Code]</a>
</div>
</div>





<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026</div><img src="images/SGAD-SLAM.png" 
             style="width:100%; height:auto;"/>
      </div></div>
<div class='paper-box-text' markdown="1">

<strong>SGAD-SLAM: Splatting Gaussians at Adjusted Depth for Better Radiance Fields in RGBD SLAM</strong><br>
    <!-- Author list -->
    <em>
      <strong><a href="https://pengchongh.github.io/" target="_blank">Pengchong Hu</a></strong>, 
      <a href="https://h312h.github.io/" target="_blank">Zhizhong Han</a>
    </em><br>
    <i>CVPR, 2026</i><br>
    <a href="https://arxiv.org/pdf/2603.21055">[Paper]</a>
    <a href="https://machineperceptionlab.github.io/SGAD-SLAM-Project/" style="margin-left: 10px;">[Project]</a>
    <a href="https://github.com/MachinePerceptionLab/SGAD-SLAM" style="margin-left: 10px;">[Code]</a>
</div>
</div>





<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2025</div><video src="images/VTGaussian-SLAM.mp4" 
             autoplay loop muted playsinline 
             style="width:100%; height:auto;">
      </video></div></div>
<div class='paper-box-text' markdown="1">

<strong>VTGaussian-SLAM: RGBD SLAM for Large Scale Scenes with Splatting View-Tied 3D Gaussians</strong><br>
    <!-- Author list -->
    <em>
      <strong><a href="https://pengchongh.github.io/" target="_blank">Pengchong Hu</a></strong>, 
      <a href="https://h312h.github.io/" target="_blank">Zhizhong Han</a>
    </em><br>
    <i>ICML, 2025</i><br>
    <a href="https://arxiv.org/pdf/2506.02741">[Paper]</a>
    <a href="https://machineperceptionlab.github.io/VTGaussian-SLAM-Project/" style="margin-left: 10px;">[Project]</a>
    <a href="https://github.com/MachinePerceptionLab/VTGaussian-SLAM" style="margin-left: 10px;">[Code]</a>
</div>
</div>





<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2023</div><video src="images/DFPrior.mp4" 
             autoplay loop muted playsinline 
             style="width:100%; height:auto;">
      </video></div></div>
<div class='paper-box-text' markdown="1">

<strong>Learning Neural Implicit through Volume Rendering with Attentive Depth Fusion Priors</strong><br>
    <!-- Author list -->
    <em>
      <strong><a href="https://pengchongh.github.io/" target="_blank">Pengchong Hu</a></strong>, 
      <a href="https://h312h.github.io/" target="_blank">Zhizhong Han</a>
    </em><br>
    <i>NeurIPS, 2023</i><br>
    <a href="https://arxiv.org/abs/2310.11598">[Paper]</a>
    <a href="https://machineperceptionlab.github.io/Attentive_DF_Prior/" style="margin-left: 10px;">[Project]</a>
    <a href="https://github.com/MachinePerceptionLab/Attentive_DFPrior" style="margin-left: 10px;">[Code]</a>
</div>
</div>



# 💼 Experience
<div style="display: flex; align-items: center; flex-wrap: wrap; gap: 1.5em 3em; margin: 1em 0;">
  <div style="flex: 0 0 220px; text-align: center;">
    <img src="images/amazon.svg" alt="Amazon" style="width: 200px;">
  </div>
  <div style="flex: 1 1 260px; line-height: 1.9;">
    <strong>Amazon Science</strong><br>
    May 2026 - Aug 2026<br>
    Sunnyvale, CA<br>
    Applied Scientist Intern @ RBKS AI
  </div>
</div>


# 🎖 Honors and Awards 
- *2026.04*, Michael E. Conrad Award (Highest Honor at WSU CS Department), Wayne State University.
- *2026.03*, Graduate Student Professional Travel Award, Wayne State University.
- *2025.05*, Graduate Student Professional Travel Award, Wayne State University.
- *2023.09*, Graduate Student Professional Travel Award, Wayne State University. 
- *2022.08*, Thomas C. Rumble University Graduate Fellowship, Wayne State University.
- *2017.12*, Outstanding Student & First-Class Scholarship, Sichuan University.
- *2017.12*, Outstanding Graduating Student Leader, Sichuan University.


# 📖 Educations 
- *2022.08 - Present*, **Ph.D. Candidate**, Department of Computer Science, Wayne State University, Detroit, MI, USA  
- *2019.09 - 2022.06*, **M.S. in Computational Mathematics**, Tongji University, Shanghai, China
- *2014.09 - 2018.06*, **B.S. in Mathematics and Applied Mathematics**, Sichuan University, Chengdu, China  


# 📚 Teaching
**Graduate Teaching Assistant**, Wayne State University

- BE1600 Introduction to Programming and Computation: Python
- CSC4760 Introduction to Deep Learning
- CSC4860 Introduction to Computer Vision
- CSC5825 Introduction to Machine Learning and Applications
- CSC6580 Design and Analysis of Algorithms


# 💻 Academic Services 
- Reviewer for conferences: ICML, NeurIPS, ICLR, CVPR, ICCV, ECCV, IJCAI, AAAI, AISTATS

# 📄 CV 
- <a href="images/CV.pdf" target="_blank">CV</a>


