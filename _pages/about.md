---
layout: academic
permalink: /
title: Home
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<section aria-labelledby="about">
  <h1 id="about">About Me</h1>
  <p>I am a Ph.D. student in Computer Science and Technology at <a href="https://www.zju.edu.cn/english/">Zhejiang University</a>, advised by Prof. Dahua Lin and Prof. Guofeng Zhang. I received my B.Eng. in Software Engineering from <a href="https://en.tongji.edu.cn/">Tongji University</a>.</p>
  <p>I am currently an intern on the Qwen team, focusing on enhancing the 3D modeling capabilities of agents—specifically their proficiency in professional-grade modeling within Blender. My current research interests include visual agents on 3D Complex Scene Construction, Editing and Evaluation.</p>
  <p><a href="{{ site.author.googlescholar | escape }}">Google Scholar</a> ({{ site.data.scholar.date }}): {{ site.data.scholar.citations }} citations, h-index {{ site.data.scholar.h_index }}, i10-index {{ site.data.scholar.i10_index }}.</p>
</section>

<section aria-labelledby="experience">
  <h2 id="experience">Experiences</h2>
  <ul class="experience-list">
    <li>Research Intern. <a href="https://qwen.ai/">Qwen Team, Tongyi Lab, Alibaba Group</a>. Feb. 2026 – Present. Research on multimodal post-training and evaluation.</li>
    <li>Research Intern. <a href="https://opencompass.org.cn/">OpenCompass Team, Shanghai AI Laboratory</a>. Dec. 2023 – Jan. 2026. Research on multimodal model evaluation and benchmark design.</li>
    <li>Algorithm Engineer Intern. <a href="https://music.163.com/">NetEase Cloud Music</a>. Aug. 2023 – Dec. 2023. Worked on multimodal classification and conversational modeling.</li>
  </ul>
</section>

<section aria-labelledby="news">
  <h2 id="news">News</h2>
  <div class="news-box" tabindex="0" aria-label="Recent news">
    <ul>
      <li><time datetime="2026-10">[Oct. 2026]</time> <a href="https://arxiv.org/abs/2610.23986">BlenderWorld</a> is available on arXiv.</li>
      <li><time datetime="2026">[2026]</time> <a href="https://aclanthology.org/2026.emnlp-main.1587/">Beyond the Current Observation</a> appeared at EMNLP 2026.</li>
      <li><time datetime="2026">[2026]</time> <a href="https://github.com/InternLM/Visual-ERM">Visual-ERM</a> was accepted to NeurIPS 2026.</li>
      <li><time datetime="2026">[2026]</time> <a href="https://github.com/InternLM/ARM-Thinker">ARM-Thinker</a> was accepted to CVPR 2026.</li>
      <li><time datetime="2025">[2025]</time> Creation-MMBench appeared at ICCV 2025.</li>
      <li><time datetime="2024">[2024]</time> MMBench-Video appeared at NeurIPS Datasets and Benchmarks 2024.</li>
      <li><time datetime="2024">[2024]</time> VLMEvalKit was accepted to the ACM MM Open Source Software Competition Track.</li>
    </ul>
  </div>
</section>

<section aria-labelledby="selected">
  <h2 id="selected">Selected Publications</h2>
  <p>(Full list of publications can be found on <a href="{{ site.author.googlescholar | escape }}">Google Scholar</a> and on the <a href="{{ '/publications/' | relative_url }}">Publications page</a>.)</p>

  <article class="featured-paper">
    <div class="paper-figure">
      <img src="{{ '/images/academic-previsworld.webp' | relative_url }}" alt="PrevisWorld overview figure" width="640" height="360" loading="lazy">
      <span class="venue-label">arXiv’26</span>
    </div>
    <div>
      <h3><a href="https://arxiv.org/abs/2612.02018">PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization</a></h3>
      <p>Chenxing Jiang, Zihao Yang, Zhaohai Li, <strong class="author-self">Xinyu Fang</strong>, Shifeng Liu, Songtao Jiang, Shuming Liu, Xin Zhou, Zongchuang Zhao, Zichao Nie, Sibo Song, Sirui Zhao, Bang Zhang, Yawen Zeng, Shaofeng Zhang, Dayiheng Liu, Fei Huang, Yu Cheng, Bo Zheng, Xiaoyong Zhu, Houwen Peng, Zhibo Yang</p>
      <p class="paper-venue">arXiv preprint, 2026.</p>
      <ul class="paper-links" aria-label="PrevisWorld links">
        <li><a href="https://arxiv.org/pdf/2612.02018">PDF</a></li>
        <li><a href="https://github.com/PrevisWorld/PrevisWorld">Code</a></li>
        <li><a href="https://previsworld.github.io/">Project</a></li>
      </ul>
    </div>
  </article>

  <article class="featured-paper">
    <div class="paper-figure">
      <img src="{{ '/images/academic-wildclawbench.webp' | relative_url }}" alt="WildClawBench overview figure" width="640" height="360" loading="lazy">
      <span class="venue-label">arXiv’26</span>
    </div>
    <div>
      <h3><a href="https://arxiv.org/abs/2605.10912">WildClawBench: A Benchmark for Real-World, Long-Horizon Agent Evaluation</a></h3>
      <p>Shuangrui Ding, Xuanlang Dai, Long Xing, Shengyuan Ding, Ziyu Liu, Yang JingYi, Penghui Yang, Zhixiong Zhang, Xilin Wei, <strong class="author-self">Xinyu Fang</strong>, Yubo Ma, Haodong Duan, Jing Shao, Jiaqi Wang, Dahua Lin, Kai Chen, Yuhang Zang</p>
      <p class="paper-venue">arXiv preprint, 2026.</p>
      <ul class="paper-links" aria-label="WildClawBench links">
        <li><a href="https://arxiv.org/pdf/2605.10912">PDF</a></li>
        <li><a href="https://github.com/InternLM/WildClawBench">Code</a></li>
        <li><a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=zh-CN&amp;user=QZk6nZ8AAAAJ&amp;citation_for_view=QZk6nZ8AAAAJ:YOwf2qJgpHMC">Scholar</a></li>
      </ul>
    </div>
  </article>

  <article class="featured-paper">
    <div class="paper-figure">
      <img src="{{ '/images/academic-vlmevalkit.webp' | relative_url }}" alt="VLMEvalKit overview figure" width="640" height="360" loading="lazy">
      <span class="venue-label">ACM MM’24</span>
    </div>
    <div>
      <h3><a href="https://arxiv.org/abs/2407.11691">VLMEvalKit: An Open-Source Toolkit for Evaluating Large Multi-Modality Models</a></h3>
      <p>Haodong Duan, <strong class="author-self">Xinyu Fang</strong>, Junming Yang, Xiangyu Zhao, Yuxuan Qiao, Mo Li, Amit Agarwal, Zhe Chen, et al.</p>
      <p class="paper-venue">ACM Multimedia Open Source Software Competition Track, 2024.</p>
      <ul class="paper-links" aria-label="VLMEvalKit links">
        <li><a href="https://arxiv.org/pdf/2407.11691">PDF</a></li>
        <li><a href="https://github.com/open-compass/VLMEvalKit">Code</a></li>
      </ul>
    </div>
  </article>

  <article class="featured-paper">
    <div class="paper-figure">
      <img src="{{ '/images/academic-prism.webp' | relative_url }}" alt="Prism overview figure" width="640" height="360" loading="lazy">
      <span class="venue-label">NeurIPS’24</span>
    </div>
    <div>
      <h3><a href="https://arxiv.org/abs/2406.14544">Prism: A Framework for Decoupling and Assessing the Capabilities of VLMs</a></h3>
      <p>Yuxuan Qiao, Haodong Duan, <strong class="author-self">Xinyu Fang</strong>, Junming Yang, Lin Chen, Songyang Zhang, Jiaqi Wang, Dahua Lin, Kai Chen</p>
      <p class="paper-venue">NeurIPS, 2024.</p>
      <ul class="paper-links" aria-label="Prism links">
        <li><a href="https://arxiv.org/pdf/2406.14544">PDF</a></li>
        <li><a href="https://github.com/SparksJoe/Prism">Code</a></li>
      </ul>
    </div>
  </article>

  <article class="featured-paper">
    <div class="paper-figure">
      <img src="{{ '/images/academic-omnialign-v.webp' | relative_url }}" alt="OmniAlign-V overview figure" width="640" height="360" loading="lazy">
      <span class="venue-label">ACL’25</span>
    </div>
    <div>
      <h3><a href="https://arxiv.org/abs/2502.18411">OmniAlign-V: Towards Enhanced Alignment of MLLMs with Human Preference</a></h3>
      <p>Xiangyu Zhao, Shengyuan Ding, Zicheng Zhang, Haian Huang, Maosong Cao, Weiyun Wang, Jiaqi Wang, <strong class="author-self">Xinyu Fang</strong>, Wenhai Wang, Guangtao Zhai, Haodong Duan, Hua Yang, Kai Chen</p>
      <p class="paper-venue">Annual Meeting of the Association for Computational Linguistics (ACL), 2025.</p>
      <ul class="paper-links" aria-label="OmniAlign-V links">
        <li><a href="https://arxiv.org/pdf/2502.18411">PDF</a></li>
        <li><a href="https://github.com/PhoenixZ810/OmniAlign-V">Code</a></li>
      </ul>
    </div>
  </article>

  <article class="featured-paper">
    <div class="paper-figure">
      <img src="{{ '/images/academic-arm-thinker.webp' | relative_url }}" alt="ARM-Thinker overview figure" width="640" height="360" loading="lazy">
      <span class="venue-label">CVPR’26</span>
    </div>
    <div>
      <h3><a href="https://arxiv.org/abs/2512.05111">ARM-Thinker: Reinforcing Multimodal Generative Reward Models with Agentic Tool Use and Visual Reasoning</a></h3>
      <p>Shengyuan Ding, <strong class="author-self">Xinyu Fang</strong>, Ziyu Liu, Yuhang Zang, Yuhang Cao, Xiangyu Zhao, Haodong Duan, Xiaoyi Dong, Jianze Liang, Bin Wang, Conghui He, Dahua Lin, Jiaqi Wang</p>
      <p class="paper-venue">IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2026.</p>
      <ul class="paper-links" aria-label="ARM-Thinker links">
        <li><a href="https://arxiv.org/pdf/2512.05111">PDF</a></li>
        <li><a href="https://github.com/InternLM/ARM-Thinker">Code</a></li>
      </ul>
    </div>
  </article>

  <article class="featured-paper">
    <div class="paper-figure">
      <img src="{{ '/images/academic-blenderworld.webp' | relative_url }}" alt="BlenderWorld benchmark overview" width="640" height="360" loading="lazy">
      <span class="venue-label">arXiv’26</span>
    </div>
    <div>
      <h3><a href="https://arxiv.org/abs/2610.23986">BlenderWorld: Benchmarking Visual Agents for 3D Creation from Real-World References</a></h3>
      <p><strong class="author-self">Xinyu Fang</strong>, Yuchi Wang, Weihao Yu, Rongyao Fang, Zhaohai Li, Zhixun Li, Tiancheng Gu, Xilin Wei, Yuhang Zang, Hongsheng Li, Dahua Lin, Guofeng Zhang, Shuai Bai, Zhibo Yang, Dayiheng Liu</p>
      <p class="paper-venue">arXiv preprint, 2026.</p>
      <ul class="paper-links" aria-label="BlenderWorld links">
        <li><a href="https://arxiv.org/pdf/2610.23986">PDF</a></li>
        <li><a href="https://github.com/QwenLM/BlenderWorld">Code</a></li>
        <li><a href="https://blenderworld.github.io/">Project</a></li>
      </ul>
    </div>
  </article>

  <article class="featured-paper">
    <div class="paper-figure">
      <img src="{{ '/images/academic-creation-mmbench.webp' | relative_url }}" alt="Overview of the Creation-MMBench benchmark" width="640" height="360" loading="lazy">
      <span class="venue-label">ICCV’25</span>
    </div>
    <div>
      <h3><a href="https://openaccess.thecvf.com/content/ICCV2025/html/Fang_Creation-MMBench_Assessing_Context-Aware_Creative_Intelligence_in_MLLMs_ICCV_2025_paper.html">Creation-MMBench: Assessing Context-Aware Creative Intelligence in MLLMs</a></h3>
      <p><strong class="author-self">Xinyu Fang</strong>, Zhijian Chen, Kai Lan, Lixin Ma, Shengyuan Ding, Yingji Liang, Xiangyu Zhao, Farong Wen, Zicheng Zhang, Guofeng Zhang, Haodong Duan, Kai Chen, Dahua Lin</p>
      <p class="paper-venue">IEEE/CVF International Conference on Computer Vision (ICCV), 2025.</p>
      <ul class="paper-links" aria-label="Creation-MMBench links">
        <li><a href="https://openaccess.thecvf.com/content/ICCV2025/papers/Fang_Creation-MMBench_Assessing_Context-Aware_Creative_Intelligence_in_MLLMs_ICCV_2025_paper.pdf">PDF</a></li>
        <li><a href="https://github.com/open-compass/Creation-MMBench">Code</a></li>
      </ul>
    </div>
  </article>

  <article class="featured-paper">
    <div class="paper-figure">
      <img src="{{ '/images/academic-mmbench-video.webp' | relative_url }}" alt="MMBench-Video ability taxonomy" width="640" height="360" loading="lazy">
      <span class="venue-label">NeurIPS’24</span>
    </div>
    <div>
      <h3><a href="https://arxiv.org/abs/2406.14515">MMBench-Video: A Long-Form Multi-Shot Benchmark for Holistic Video Understanding</a></h3>
      <p><strong class="author-self">Xinyu Fang</strong>, Kangrui Mao, Haodong Duan, Xiangyu Zhao, Yining Li, Dahua Lin, Kai Chen</p>
      <p class="paper-venue">NeurIPS Datasets and Benchmarks Track, 2024.</p>
      <ul class="paper-links" aria-label="MMBench-Video links">
        <li><a href="https://arxiv.org/pdf/2406.14515">PDF</a></li>
        <li><a href="https://mmbench-video.github.io/">Project</a></li>
        <li><a href="https://huggingface.co/datasets/opencompass/MMBench-Video">Dataset</a></li>
      </ul>
    </div>
  </article>
</section>
