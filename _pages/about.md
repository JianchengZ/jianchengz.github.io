---
permalink: /
title: "Jiancheng Zhang - Homepage"
excerpt: "Jiancheng Zhang"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
.pub-title {
  font-size: 1.10rem !important;
  font-weight: 550 !important;
  line-height: 1.35;
}

.venue-full {
  font-style: italic;
  color: #777777;
  font-weight: 400;
}
.venue-short {
  display: inline-block;
  padding: 1.2px 6px;
  margin-right: 5px;

  font-size: 0.9rem;
  font-weight: 600;
  line-height: 1.2;

  border-radius: 6px;
}


.venue-underreivew {
  color: #ffffff;
  background-color: #d3ab8b;
}


.venue-icml {
  color: #3f5f96;
  background-color: #e8eef8;
}

.venue-iclr {
  color: #8a5660;
  background-color: #f3e8eb;
}

.venue-tmlr {
  color: #4f7467;
  background-color: #e7f0ec;
}

.venue-plos {
  color: #735c87;
  background-color: #eee9f3;
}


.venue-iccse {
  color: #5f6f45;
  background-color: #edf1e5;
}

.venue-neurips {
  color: #287f86;
  background-color: #e4f2f2;
}

.news-row {
  display: flex;
  align-items: baseline;
  width: 100%;

  padding: 6px 0;
  border-bottom: 1px dashed #d0d0d0;
}

/* .news-date {
  flex: 0 0 72px;
  font-weight: 600;
  color: #555555;
} */

.news-date {
  flex: 0 0 100px;
  font-weight: 600;
  color: #555555;
}

.news-text {
  flex: 1;
  color: #222222;
}

/* Collaboration post */
.collab-board {
  position: relative;

  background: #79685c;

  border-radius: 8px;
  padding: 10px 12px;

  max-width: 820px;
  margin: 22px auto 26px auto;

  box-shadow: 0 3px 8px rgba(0, 0, 0, 0.12);
  box-sizing: border-box;
}
.collab-note {
  position: relative;
  background: #fff8dc;
  color: #2b2b2b;
  padding: 18px 22px;
  border-radius: 3px;
  transform: rotate(-0.7deg);
  box-shadow: 3px 4px 8px rgba(0, 0, 0, 0.25);

  font-size: 1rem;

  line-height: 1.6;
}


/* push pin */
.collab-note::before {
  content: "";
  position: absolute;
  top: -8px;
  left: 50%;
  width: 15px;
  height: 15px;
  background: #b85c5c;
  border-radius: 50%;
  box-shadow: 0 2px 3px rgba(0, 0, 0, 0.35);
  transform: translateX(-50%);
}

.collab-title {
  font-size: 1.08rem;
  font-weight: 700;
  margin-bottom: 6px;
}

.collab-note:hover {
  transform: rotate(0deg) translateY(-2px);
  transition: 0.2s ease;
}

</style>


{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am a Ph.D. student in the Department of Electrical and Computer Engineering at the University of California, Riverside, where I am fortunate to be advised by <a href="https://yinglunz.com/" target="_blue">Prof. Yinglun Zhu</a>. Prior to that, I received my bachelor’s degree in Software Engineering from Shandong University. <a href="/_pages/CV.pdf" target="_blank">Download my Curriculum Vitae</a>. 

My research focuses on <b>efficient and adaptive machine learning</b>, with a particular interest in <b>foundation models</b>. I'm especially interested in delving into the following research areas:

- Active Learning (AL)
- Test-Time Training (TTT)
- Large Language Models (LLMs)
- Multimodal Models



<div class="collab-board">
  <div class="collab-note">
    <div class="collab-title">📌 Open to Collaborate!</div>
    I am always open to research collaborations and am currently seeking research internship opportunities. Please feel free to reach out if our research interests align.
  </div>
</div>


<span class='anchor' id='-News'></span>

<!-- # News -->
# 🔥 News

<div markdown="1" style="
    max-height: 325px;
    overflow-y: scroll;
    padding-right: 0.5rem;
    /* font-size: 0.95rem; */
    line-height: 1.6;
">

 <div class="news-row">
    <span class="news-date">2026.10</span>
      <span class="news-text"> I was awarded Top Reviewer for  <span class="venue-short venue-neurips"> NeurIPS 2026</span>.</span>
  </div>

 <div class="news-row">
    <span class="news-date">2026.10</span>
    <span class="news-text">I serve as a reviewer for ICLR 2027.</span>
  </div>

  <div class="news-row">
    <span class="news-date">2026.04</span>
    <span class="news-text"> <a href="https://icml.cc/virtual/2026/poster/60881"
        style="color:#224b8d; font-weight:700; text-decoration:none;">PriorAL </a>  is accepted at <span class="venue-short venue-icml">ICML 2026</span>.</span>
  </div>

  <div class="news-row">
    <span class="news-date">2026.04</span>
    <span class="news-text">I will serve as a reviewer for NeurIPS 2026.</span>
  </div>

  <div class="news-row">
    <span class="news-date">2026.03</span>
    <span class="news-text">  <a href="https://openreview.net/forum?id=xMLajoct78"
        style="color:#224b8d; font-weight:700; text-decoration:none;">Multimodal AL </a>  is accepted at <span class="venue-short venue-tmlr">TMLR 2026</span>.</span>
  </div>

  <div class="news-row">
    <span class="news-date">2026.02</span>
    <span class="news-text">  <a href="https://openreview.net/forum?id=NVpS2g9KRo"
        style="color:#224b8d; font-weight:700; text-decoration:none;">Mixtraining </a>  is accepted at <span class="venue-short venue-tmlr">TMLR 2026</span>.</span>
  </div>

  <div class="news-row">
    <span class="news-date">2026.01</span>
    <span class="news-text"> <a href="https://openreview.net/attachment?id=wWxdT6LB2D&name=pdf"
        style="color:#224b8d; font-weight:700; text-decoration:none;">
        Test-Time Matching
      </a>  is accepted at <span class="venue-short venue-iclr">ICLR 2026</span>.</span>
  </div>

  <div class="news-row">
    <span class="news-date">2025.09</span>
    <span class="news-text">I serve as a reviewer for ICLR 2026.</span>
  </div>

  <div class="news-row">
    <span class="news-date">2025.08</span>
    <span class="news-text">
      <a href="https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1013462"
        style="color:#224b8d; font-weight:700; text-decoration:none;">
        END-nSDE
      </a>
      is accepted at PLOS Computational Biology.
    </span>
  </div>

  <div class="news-row">
    <span class="news-date">2025.03</span>
    <span class="news-text">I serve as a reviewer for ICML 2025.</span>
  </div>

  <div class="news-row">
    <span class="news-date">2024.09</span>
    <span class="news-text">I serve as a reviewer for ICLR 2025.</span>
  </div>

  <div class="news-row">
    <span class="news-date">2024.09</span>
    <span class="news-text">I join UC Riverside and the Zhu Lab.</span>
  </div>


<!-- ### 2026

- 09/2026: I serve as a reviewer for ICLR 2027.
- 04/2026: One paper is accepted by ICML 2026.
- 04/2026: I will be the reviewer for NeurIPS 2026.
- 03/2026: Another paper is also accepted by TMLR 2026.
- 02/2026: One paper is accepted by TMLR 2026.
- 01/2026: One paper is accepted by ICLR 2026.

### 2025

- 09/2025: I will serve as a reviewer for ICLR 2026.
- 08/2025: One paper has been accepted by PLOS Computational Biology.
- 03/2025: I serve as a reviewer for ICML 2025.

### 2024
- 09/2024: I would serve as a reviewer for ICLR 2025.
- 05/2024: I accepted the offer from UCR and joined the Zhu Lab. -->

</div>


<span class='anchor' id='-Publications'></span>

# 📝 Publications [<a href="https://scholar.google.com/citations?hl=en&user=tIKc8voAAAAJ&view_op=list_works&gmla=A[…]ho3HWBaDojBo8vRM3HCL1dK1AEj4PG4QjDQjqeEDXf3Z-VQYmncjW_rAbJs">Google Scholar</a>] 

(* Corresponding authors; # Equal contribution)


- <span class="pub-title">Machine Unlearning via Weight Space Programming </span><br>
  Zeli Liu#, **Jiancheng Zhang**#, Yingdan Shi, Bowen Zuo, Cong Liu, Yinglun Zhu\*<br>
  <span class="venue-short venue-underreivew">Under review</span> 

- <span class="pub-title"> Towards Multimodal Generative Active Learning: Efficient Learning via Uncertainty Dynamics </span><br>
  **Jiancheng Zhang**, Zeli Liu, Bowen Zuo, Cong Liu, Yinglun Zhu\*<br>
  <span class="venue-short venue-underreivew">Under review</span> 

- <span class="pub-title"> Balancing Quality and Coverage in Diffusion Language Models with Adaptive Risk Portfolios </span><br>
  Bowen Zuo, Yue Yu, **Jiancheng Zhang**, Zeli Liu, Lei Zhao, Bohao Qu, Cong Liu, David J. Crandall, Yinglun Zhu\*<br>
  <span class="venue-short venue-underreivew">Under review</span> 


- <span class="pub-title"> Active Testing of Large Language Models via Approximate Neyman Allocation </span> <br>
  Zeli Liu, **Jiancheng Zhang**, Cong Liu, Yinglun Zhu\*<br>
  <span class="venue-short venue-underreivew">Under review</span> [<a href="https://arxiv.org/pdf/2605.10075v1">arXiv</a>]


- <span class="pub-title"> Active Learning with Foundation Model Priors: Efficient Learning under Class Imbalance </span><br>
  **Jiancheng Zhang**, Meiqing Li, Qi Zhang, Yinglun Zhu\*<br>
    <span class="venue-short venue-icml">ICML 2026</span> <span class="venue-full">International Conference on Machine Learning</span> [<a href="https://icml.cc/virtual/2026/poster/60881">Paper</a>]

- <span class="pub-title"> Mixtraining: A Better Trade-Off Between Compute and Performance </span><br>
Zexin Li#, **Jiancheng Zhang**#, Yufei Li, Yinglun Zhu\*, Cong Liu<br>
<span class="venue-short venue-tmlr">TMLR 2026</span> <span class="venue-full">Transactions on Machine Learning Research</span> [<a href="https://openreview.net/forum?id=NVpS2g9KRo">Paper</a>]

- <span class="pub-title"> Towards Multimodal Active Learning: Efficient Learning with Limited Paired Data </span><br>
**Jiancheng Zhang**, Yinglun Zhu\*<br>
<span class="venue-short venue-tmlr">TMLR 2026</span> <span class="venue-full">Transactions on Machine Learning Research</span> [<a href="https://openreview.net/forum?id=xMLajoct78">Paper</a>]

- <span class="pub-title"> Test-Time Matching: Unlocking Compositional Reasoning in Multimodal Models </span><br>
Yinglun Zhu\*, **Jiancheng Zhang**, Fuzhi Tang<br>
<span class="venue-short venue-iclr">ICLR 2026</span> <span class="venue-full">International Conference on Learning Representations</span> [<a href="https://openreview.net/attachment?id=wWxdT6LB2D&name=pdf">Paper</a>]

- <span class="pub-title"> Reconstructing Noisy Gene Regulation Dynamics Using Extrinsic-Noise-Driven Neural Stochastic Differential Equations </span><br>
**Jiancheng Zhang**#, Xiangting Li#, Xiaolu Guo#, Zhaoyi You, Lucas Böttcher, Alex Mogilner, Alexander Hoffmann, Tom Chou\*, Mingtao Xia\*<br>
<span class="venue-short venue-plos">PLOS CB 2025</span> <span class="venue-full">PLOS Computational Biology</span> [<a href="https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1013462">Paper</a>]

- <span class="pub-title"> Knowledge Distillation In Medical Data Mining: A Survey </span><br>
Hefeng Meng, Zhiqiang Lin, Fan Yang, **Jiancheng Zhang**, Wei He, Yonghui Xu\*, Lizhen Cui\* <br>
<span class="venue-short venue-iccse">ICCSE 2021</span> <span class="venue-full">In 5th International Conference on Crowd Science and Engineering</span> [<a href="https://dl.acm.org/doi/abs/10.1145/3503181.3503211">Paper</a>]

- <span class="pub-title"> A Survey on Knowledge Enhanced EHR Data Mining </span><br>
**Jiancheng Zhang**, Xiao Yang, Hefeng Meng, Zhiqiang Lin, Yonghui Xu\*, Lizhen Cui\* <br>
<span class="venue-short venue-iccse">ICCSE 2021</span> <span class="venue-full">In 5th International Conference on Crowd Science and Engineering</span> [<a href="https://dl.acm.org/doi/abs/10.1145/3503181.3503202">Paper</a>]


<span class='anchor' id='-Services'></span>

# 🧑‍🏫 Services
### Conference Reviewer

- International Conference on Learning Representations (ICLR), 2027
- Neural Information Processing Systems (NeurIPS), 2026 
- Conference on Language Modeling (COLM), 2026
- International Conference on Learning Representations (ICLR), 2026
- International Conference on Machine Learning (ICML), 2025
- International Conference on Learning Representations (ICLR), 2025
- Conference on Language Modeling (COLM), 2025

### Journal Reviewer

- Transactions on Pattern Analysis and Machine Intelligence (TPAMI), 2026
- Transactions on Machine Learning Research (TMLR), 2026

<!-- <span class='anchor' id='-Talks'></span> -->

<!-- # Talks

- . -->


<span class='anchor' id='-Awards'></span>


# 🎖️ Awards
- Top Reviewer, NeurIPS 2026
- UCR Dean's Distinguished Fellowship, 2024
- 2022 SDU School of Software Scholarship, 2022
- 2022 SDU School of Software Specialty Scholarship, 2022
- 2021 SDU School of Software Scholarship, 2021
- First Prize of Shandong, National Mathematical Modeling Contest, 2021
  
<span class='anchor' id='-Teaching'></span>

# 📚 Teaching
### Teaching Assistant (TA) at UCR:
- EE114: Probability, Random Variables, and Random Processes in Electrical Engineering, Fall’2025
- EE114: Probability, Random Variables, and Random Processes in Electrical Engineering, Winter’2025




<span class='anchor' id='-Education'></span>

# 🎓 Education
- 2024.09 - Now, PhD Student, <a href="https://www.ucr.edu/">University of California, Riverside</a> 
- 2020.09 - 2024.06, Undergraduate, <a href="https://www.sdu.edu.cn/">Shandong University</a> 
 





<span class='anchor' id='-Experience'></span>

# 💼 Experience
### Intern Experience

- New York University<br>
  Research Intern<br>
  Work with: <a href="https://sites.google.com/nyu.edu/mingtao-xia/home" target="_blue">Dr. Mingtao Xia</a>

