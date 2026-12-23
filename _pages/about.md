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

Hi! Welcome to the homepage of **Bairui (Barry) Zhang**. I am currently an MPhil student in Data Science and Analytics Trust at [The Hong Kong University of Science and Technology, Guangzhou](https://www.hkust-gz.edu.cn/) (GPA: 4.13/4.3), supervised by [Prof. Yongqi Zhang](https://yzhangee.github.io/) and [Prof. Sihong Xie](https://sihongxie.github.io/). Prior to this, I obtained a B.Eng. in Computer Science from [Northeastern University](http://www.neu.edu.cn/) (NEU), graduating in the **top 2.6%** of my major.

**Research Interests:** My research focuses on Agentic AI, Embodied Agent, and their practical applications in domains such as safety, finance, medical. I am actively seeking research collaboration opportunities in both academia and industry.

📧 Contact: [barryzbr12@gmail.com](mailto:barryzbr12@gmail.com) · [barry.zhang@connect.hkust-gz.edu.cn](mailto:barry.zhang@connect.hkust-gz.edu.cn)

📄 [Curriculum Vitae](./assets/CV_Bairui_Zhang.pdf) · [Transcript](./assets/Transcript_WES 4.0scale.pdf)

# 🔥 News
- *2026.12*: &nbsp;🎉 Thrilled to have **WFCLLM accepted to AAAI 2027** (13.2% acceptance rate)!
- *2026.10*: &nbsp;🇭🇺 Attended **EMNLP 2026 in Budapest** with **three Main Conference papers**, including two **Oral presentations**: my first-author paper **TokenCliff** and **From Global to Regional Coverage**.
- *2026.10*: &nbsp;📝 One first-author paper submitted to **NAACL**.
- *2026.09*: &nbsp;📝 One first-author paper submitted to **ICLR**.
- *2026.08*: &nbsp;🎉 Thrilled to have **three papers accepted to the EMNLP 2026 Main Conference**. See you in Budapest! 🇭🇺
- *2026.08*: &nbsp;🎉 Joined [Sangfor Technologies](https://www.sangfor.com/) as an **X-STAR Top Talent Program Intern**, guided by [Dr. Zichang Tan](https://scholar.google.com.hk/citations?hl=zh-CN&user=s29CDY8AAAAJ&view_op=list_works&sortby=pubdate).
- *2026.07*: &nbsp;📝 Two papers submitted to **AAAI**.
- *2026.05*: &nbsp;📝 Two first-author papers on Agentic Reasoning submitted to **EMNLP 2026**.
- *2026.04*: &nbsp;🎉 Happy to be admitted as **Data Scientist Intern** (Agent) at [Ericsson](https://www.ericsson.com/en)!
- *2025.12*: &nbsp;🎉 Selected for the fully funded **Singtel Exposure Program**. See you in Singapore!
- *2025.02*: &nbsp;📝 Paper submitted to ARR — *Are Medical LLMs Ready? A Critical Study Using Checklist*.
- *2024.12*: &nbsp;🏆 Received **RPG Studentship** from HKUST (¥120,000/year).
- *2024.07*: &nbsp;🎉 Paper accepted by **Sensors** (SCI JCR Q2) — *AI in Pancreatic Cancer Analysis: A Review*.


# 📝 Publications

## Published & Accepted

[Full publication list on Google Scholar](https://scholar.google.com/citations?hl=en&user=NVV0oCAAAAAJ)

1. **WFCLLM: Learning Where and How to Embed Semantic Watermarks in LLM-Generated Code**<br>
   Defan Xue, JiaBao Yang, **Bairui Zhang**, Guangyu Hu, Qixiang Yin, Song Xiao<br>
   *AAAI 2027 Main Technical Track.* **Accepted.**

2. [**TokenCliff: Benchmarking Output-Token Budget Sensitivity in Multi-Turn LLM Agents**](https://aclanthology.org/2026.emnlp-main.410/)<br>
   **Bairui Zhang**, Weixuan Liu, Defan Xue, Yongqi Zhang<br>
   *EMNLP 2026 Main Conference (Oral).* **First author.**

3. [**From Global to Regional Coverage: Hyperspherical Prototype Discovery for Storage-Efficient Multimodal Retrieval**](https://aclanthology.org/2026.emnlp-main.1541/)<br>
   Xing Mu, Xiaotian Lin, Zhangyang Peng, **Bairui Zhang**, Yuyu Luo<br>
   *EMNLP 2026 Main Conference (Oral).*

4. [**Beyond Survival: Evaluating LLMs in Social Deduction Games with Human-Aligned Strategies**](https://aclanthology.org/2026.emnlp-main.2208/)<br>
   Zirui Song, Yuan Huang, Junchang Liu, Haozhe Luo, Chenxi Wang, Lang Gao, Zixiang Xu, **Bairui Zhang**, Mingfei Han, Xiaojun Chang, Xiuying Chen<br>
   *EMNLP 2026 Main Conference.*

5. [**Artificial Intelligence in Pancreatic Image Analysis: A Review**](https://doi.org/10.3390/s24144749)<br>
   Weixuan Liu, **Bairui Zhang**, Tao Liu, Juntao Jiang, Yong Liu<br>
   *Sensors*, 24(14):4749, 2024.

# 🤖 Featured Project
{: #towergo-project }

<div class="paper-box">
<div class="paper-box-image">
<a href="/towergo.html" target="_self" style="position: relative; display: block">
<picture>
<source media="(prefers-reduced-motion: reduce)" srcset="assets/towergo/cover.jpg">
<source type="image/webp" srcset="assets/towergo/delivery-loop.webp">
<img src="assets/towergo/delivery-loop.gif" alt="TowerGo presses the elevator button, picks up lunch and places it on a desk" width="100%" loading="lazy">
</picture>
<span class="badge" style="left: 0; bottom: 1em">RBM 2026</span>
</a>
</div>
<div class="paper-box-text" markdown="1">

*2026* · **[TowerGo](./towergo.html){:target="_self"}** · HKUST(GZ)

**Humanoid Robot Delivery**

- We developed TowerGo to deliver lunch from a second-floor pickup point to a sixth-floor desk.
- We built a web interface and an embodied agent that turns spoken orders into actions the robot can follow.
- We won a poster award for **entrepreneurial potential**.

[View project details and demos →](./towergo.html){:target="_self"}

</div>
</div>

# 🎖 Honors and Awards
- *2025–2027* · **Postgraduate Studentship** (¥240,000), HKUST(GZ)
- *2024.02* · **Meritorious Winner** (Top 8% worldwide), Mathematical Contest in Modeling ([MCM/ICM](https://www.comap.com/)) · [Paper](./assets/SubmittedICM.pdf)
- *2023.11* · **First Prize** (Top 5% worldwide), Asia and Pacific Mathematical Contest in Modeling ([APMCM](http://www.apmcm.org/index?language=cn)) · [Paper](./assets/apmcm.pdf)
- *2025.04* · **Distinguished Undergraduate**, Northeastern University
- *2025.04* · **Innovation and Entrepreneurship Scholarship** (¥1,000), NEU
- *2024.10* · **First Prize Scholarship** (Rank 1/113), NEU
- *2021–2024* · **Merit Student** (Each Academic Year), NEU
- *2021–2023* · **University Scholarship** (Four Consecutive Semesters), NEU

# 📖 Educations
- *2025.09 – Present* · **M.Phil.**, The Hong Kong University of Science and Technology, Guangzhou — Data Science and Analytics (GPA: 4.13/4.3)
- *2024.07 – 2025.05* · **Visiting Student**, CUHK
- *2021.09 – 2025.06* · **B.Eng.**, Northeastern University — Computer Science (GPA: 3.99/4.0, Rank 3/116)

# 💬 TA and Workshop
- *2023.09 – 2023.12* · TA for *Software Architecture & Engineering Economics*, Northeastern University

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Summer Camp</div><img src='images/MIT.png' alt="MIT Summer Camp" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

🌞 *2023.07 – 2023.08* · **Summer Research Camp** advised by MIT Professor [Manolis Kellis](https://web.mit.edu/manoli/)

**Team Leader**
- Led a team developing models for sepsis mortality prediction and medication recommendation.
- Contributed to data extraction, feature processing, coding, and model implementation.
- Ranked **#1 out of 4** team members with a score of 98/100 (Grade A). See [Evaluation](./assets/Evaluation.pdf) from Prof. Kellis.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Future Science Prize Week 2024</div><img src='images/Future Science Prize Week.png' alt="Future Science Prize Week" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

🇭🇰 *2024.11.01 – 2024.11.03* · **Future Science Prize Week**

**Invited Participant**
- Attended keynote speeches from leading scientists including Euan Ashley (Stanford, Medical AI) and [Ma Yi](https://people.eecs.berkeley.edu/~yima/) (HKU, Nature of Intelligence).
- Symposium chaired by Prof. Ren Yonghua (HKU, CAS Academician) and Prof. Xie Yuan (HKUST), covering AI in medicine, energy-efficient AI systems, and understanding intelligence.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Colloquium</div><img src='images/Photo.jpg' alt="Richard Sutton Colloquium" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

🤩 *2024.12.26* · **Exploring the Importance of Sensorimotor Experience in AI**

**Colloquium Participant**
- Attended seminar by Professor [Richard S. Sutton](http://www.incompleteideas.net/) on the four-step developmental path of AI.
- Key topics: significance of sensorimotor experience, reward signals in RL, and future potential of experiential knowledge and predictive modeling.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Sandbox</div><img src='images/Singtel.jpg' alt="Singtel Program" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

🇸🇬 *2025.12.07 – 2025.12.14* · **[Singtel](https://www.singtel.com/) Cloud & AI Innovation Immersion**, Singapore

**Selected Participant**
- Intensive 8-day immersion at one of Asia's leading technology and communications groups.
- Hands-on exposure to cloud and AI infrastructure, combined with industrial and academic visits across Singapore.
- Explored industry–academia collaboration and the role of technology in shaping future industries.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EAIDC 2026</div><img src='images/EAIDC-2026.jpg' alt="EAIDC 2026 Embodied AI Developers Conference" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

🤖 *2026.03* · **[Embodied AI Developers Conference (EAIDC 2026)](https://cn.chinadaily.com.cn/a/202604/03/WS69cf7ebca310942cc49a6659.html)**, Shenzhen

**Finalist · Top 10**
- Selected as one of **20 finalist teams** (about 60 participants) from more than 100 teams nationwide, including teams from Tsinghua University, Peking University, Sun Yat-sen University, research institutes, and high-tech companies.
- Achieved a **Top 10 finish** in the offline final, completing real-world embodied AI tasks spanning data collection, model training, and physical-robot deployment.
- Media coverage: [China Daily](https://cn.chinadaily.com.cn/a/202604/03/WS69cf7ebca310942cc49a6659.html) · [Science and Technology Daily](https://www.stdaily.com/web/gdxw/2026-03/31/content_495739.html)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP 2026</div><a href="images/emnlp-2026-budapest-collage.jpg"><img src="images/emnlp-2026-budapest-collage.jpg" alt="EMNLP 2026 in Budapest: conference portrait, TokenCliff oral presentation, and exhibition hall" width="100%" loading="lazy"></a></div></div>
<div class='paper-box-text' markdown="1">

🇭🇺 *2026.10* · **EMNLP 2026**, Budapest, Hungary

**Conference Participant · Oral Presenter**

- Happy to attend EMNLP in Budapest with **three papers accepted to the Main Conference**.
- Presented my first-author paper **TokenCliff: Benchmarking Output-Token Budget Sensitivity in Multi-Turn LLM Agents** as an **Oral presentation**.
- **From Global to Regional Coverage: Hyperspherical Prototype Discovery for Storage-Efficient Multimodal Retrieval** was also selected for an **Oral presentation**.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Future Science Prize Week 2026</div><a href="images/future-science-prize-week-2026.jpg"><img src="images/future-science-prize-week-2026.jpg" alt="Future Science Prize Week 2026: a photo at the venue, Shunyu Yao's keynote, and the computer science panel" width="100%" loading="lazy"></a></div></div>
<div class='paper-box-text' markdown="1">

🇭🇰 *2026.11.07* · **[Future Science Prize Week 2026 — Science Symposium II](https://www.futureprize-hk.org/en/2026sciencesymposium-ii)**, Hong Kong Science Museum

**Attendee · Computer Science Session on Artificial Intelligence**

- Attended Shunyu Yao's keynote on the evolution of AI for science, from specialized tools to agents that build their own tools.
- Chaired by Ya-Qin Zhang, the session also featured Fan-Gang Zeng on brain–computer interfaces, Shaoqing Ren on physical AI, and Yanyan Lan on AI for drug discovery.
</div>
</div>

# 💻 Internships
- *2026.08 – Present* · **Research Intern**, [Sangfor Research Institute](https://www.sangfor.com/about-us/company-profile) (**X-STAR Top Talent Program**)
- *2026.04 – 2026.08* · **Data Scientist (Agent)**, [Ericsson](https://www.ericsson.com/en) · **Excellent Intern Award**


<!-- # 📝 Projects
- *2024.05 – 2024.06* · Cross-Attentive Adversarial Autoencoder Based on Transformer for Multi-Modal Emotion Recognition · [Report](./assets/DeepLearning.pdf) -->
