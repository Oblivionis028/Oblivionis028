<p align="right">
  <strong>简体中文</strong> · <a href="./README.EN.md">English</a>
</p>

<p align="center">
  <strong>生物技术与生命科学 · 生物信息学 · 深度学习</strong>
</p>

<p align="center">
  <a href="https://github.com/Oblivionis028">@Oblivionis028</a> ·
  <a href="https://orcid.org/0009-0005-3544-1492">ORCID: 0009-0005-3544-1492</a>
</p>

<p align="center">
  <a href="https://github.com/biopython/biopython/pull/5382"><img src="https://img.shields.io/badge/Biopython-Contributor-2E8B57?style=flat-square" alt="Biopython 贡献者" /></a>
</p>

<div align="center" style="letter-spacing: 2px; margin: 20px 0;">

  <img src="https://img.shields.io/badge/-Biotechnology-2E8B57?style=flat-square&logo=leaflet&logoColor=white" />
  <img src="https://img.shields.io/badge/-Bioinformatics-4B8BBE?style=flat-square&logo=databricks&logoColor=white" />
  <img src="https://img.shields.io/badge/-Deep%20Learning-6A5ACD?style=flat-square&logo=pytorch&logoColor=white" />
  <br/>
  <img src="https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/-R-276DC3?style=flat-square&logo=r&logoColor=white" />
  <img src="https://img.shields.io/badge/-MATLAB-FF8000?style=flat-square&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/-YOLO-00FFFF?style=flat-square&logo=yolo&logoColor=black" />
  <img src="https://img.shields.io/badge/-Ultralytics-111F68?style=flat-square&logo=ultralytics&logoColor=white" />
  <img src="https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/-GitHub-181717?style=flat-square&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white" />
  <br/>
  <img src="https://img.shields.io/badge/-Computer%20Vision-FF6F00?style=flat-square&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/-Scientific%20Research-8A2BE2?style=flat-square&logo=googlescholar&logoColor=white" />

</div>
</p>
主要关注深度学习与生物信息学在生命科学研究中的应用。结合林分初始状态与环境时间序列预测不同气候情景下的森林生长，利用目标检测与多目标跟踪定量分析实验视频中的动物行为。同时开发用于序列处理、基因组共线性分析与 Ka/Ks 估算的工具和流程。注重数据质量控制、模型评估与结果验证，重视计算流程的可复现性与代码的可维护性。

## 开源贡献

### [Biopython](https://github.com/biopython/biopython)

修复 `import Bio` 时的源码目录误报警告，移除不可靠的目录检测逻辑，并保留现有警告类，供其他模块继续使用。

**[PR #5382](https://github.com/biopython/biopython/pull/5382) · 已合并至 `master` · 2026 年 10 月**

[贡献者名单](https://github.com/biopython/biopython/blob/f68b896031088a8ad11ae49f5e903d49228fd61f/CONTRIB.rst#L389) · [项目致谢](https://github.com/biopython/biopython/blob/f68b896031088a8ad11ae49f5e903d49228fd61f/NEWS.rst#L31) · [合并后 CI：通过](https://github.com/biopython/biopython/actions/runs/39313448320)

## 竞赛经历

### [2026 IEEE Big Data Cup AI Emulation Challenge](https://www.kaggle.com/competitions/ieee-bigdata-cup-2026-ai-emulation-challenge)

基于 CarbonGlobe 数据集，结合 LightGBM、GRU 与 Transformer 等模型，预测两种气候情景下第 40 年的森林冠层高度与地上生物量（AGB）。

**Aether 团队 · 二等奖 · 2026 年 12 月**

## 精选项目

| 项目 | 技术栈 | 项目简介 |
| --- | --- | --- |
| [CarbonGlobe 2026 森林生长预测](https://github.com/Oblivionis028/CarbonGlobe2026) | Python + PyTorch + LightGBM + GRU + Transformer | 基于 CarbonGlobe 模拟数据的森林生长预测项目，涵盖环境时间序列建模、多模型融合与林龄插值，提供实验记录和复现最终预测结果的脚本。 |
| [基于YOLO视觉模型的鱼类跟踪项目](https://github.com/Oblivionis028/ocellaris-fish-tracking-yolo-bytetrack) | Python + YOLO26L + Ultralytics + SU-T | 面向实验视频的鱼类目标检测与多目标跟踪计算机视觉项目，涵盖数据集构建、CVAT标注、YOLO模型训练与验证、跟踪结果分析等模块。 |
| [共线性与Ka/Ks分析流程](https://github.com/Oblivionis028/bioinfo-collinearity-kaks-pipeline) | Python + Bash + DIAMOND + MCScanX + TBtools + gffread | $\color{#ffd700}{\small\text{【正在开发新功能 ! 】}}$适用于种内、种间共线性分析与Ka/Ks估算的生物信息学工作流模板，涵盖MCScanX输入文件制备、蛋白质全对全比对、目标基因共线性区块筛选、CDS序列提取及Ka/Ks结果解析。 |

## GitHub 活动

<p align="center">
  <img src="https://raw.githubusercontent.com/Oblivionis028/Oblivionis028/main/metrics.plugin.isocalendar.svg" alt="Yuxuan Luo 的 GitHub 等距提交日历" />
</p>
