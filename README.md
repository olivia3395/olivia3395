<h1 align="center">
  <a href="https://olivia3395.github.io/">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=26&duration=3500&pause=800&color=6366F1&center=true&vCenter=true&width=650&lines=Hello%2C+curious+soul+%F0%9F%A6%8B;Welcome+to+my+research+diary+%E2%98%95" alt="Typing SVG" />
  </a>
</h1>

<p align="center">
  <a href="https://scholar.google.com/citations?user=5Yg0zmsAAAAJ&hl=zh-CN"><img src="https://img.shields.io/badge/Google_Scholar-4285F4?style=flat-square&logo=googlescholar&logoColor=white" alt="Scholar"/></a>
  <a href="https://olivia3395.github.io/"><img src="https://img.shields.io/badge/Homepage-0EA5E9?style=flat-square&logo=githubpages&logoColor=white" alt="Homepage"/></a>
  <a href="https://huggingface.co/yuyaow"><img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"/></a>
  <a href="mailto:yuyaow@bu.edu"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

<p align="center"><b>Transfer learning · Optimal transport · LLMs for time-series forecasting</b><br/>ICML 2026 Oral · NeurIPS 2025 · NeurIPS 2026 </p>



### About Me
<p align="center">
  <img src="https://www.diydoutu.com/bqb/7431.gif" width="120" />
</p>

Howdy! I'm a **Ph.D. candidate in Statistics at Boston University**, working at the intersection of **statistics and machine learning**. My research develops **theoretically grounded transfer-learning and representation-learning** methods, spanning **optimal transport, graph mining, and multimodal learning**.

I earned an M.A. in Statistics at **Columbia** and a B.S. in Mathematics at **Shandong University** (with joint training at the Academy of Mathematics and Systems Science, Chinese Academy of Sciences). I have been fortunate to collaborate with [Nabarun Deb](https://nabarund.github.io/), [Jun S. Liu](https://statistics.fas.harvard.edu/people/jun-s-liu), [Chengqi Zhang](https://www.polyu.edu.hk/dsai/people/academic-staff/zhang-chengqi/), [Haoliang Sun](https://haolsun.github.io/), [Jinliang Deng](https://scholar.google.com/citations?user=4lqwlQ0AAAAJ&hl=en) and [Yongshun Gong](https://faculty.sdu.edu.cn/gongyongshun/en/).



### Papers & Code

- **Start Where the Data Are: Statistical Priors for One-Step Generation on Manifolds**  
  *Preprint 2026* · First author · [Paper](https://arxiv.org/abs/2611.31856) · [Code](https://github.com/olivia3395/statprior-onestep)
  
- **From Text to Forecasts: Bridging Modality Gap with Temporal Evolution Semantic Space**  
  *ICML 2026 (Oral)* · Co-first author · [Paper](https://arxiv.org/abs/2603.12664) · [Code](https://github.com/olivia3395/TESS)

- **SCOT: Soft Correspondence via Optimal Transport for Multi-Source Cross-City Transfer**  
  *NeurIPS 2026* · First author · [Paper](https://arxiv.org/abs/2604.07383) · [Code](https://github.com/olivia3395/SCOT-Multi-Source-Cross-City-Transfer)

- **Transfer Learning on Edge Connecting Probability Estimation under Graphon Model**  
  *NeurIPS 2025* · First author · [Paper](https://openreview.net/pdf?id=i3sWs5614Y) · [Code](https://github.com/olivia3395/GTRANS)

- **Phase Transition in Nonparametric Minimax Rates for Covariate Shifts on Approximate Manifolds**  
  *Under review at JMLR* · First author · [Paper](https://arxiv.org/abs/2507.00889) · [Code](https://github.com/olivia3395/Covariate-Shifts-on-Approximate-Manifolds)


### Selected Merged Open-Source Contributions

Fixes merged into widely used libraries, mostly statistical correctness issues found by checking implementations against their reference definitions.

- [Chronos](https://github.com/amazon-science/chronos-forecasting/pull/563) (★ 6.5k, Amazon): long-horizon forecast quantiles were biased downward by half a grid step.
- [CausalML](https://github.com/uber/causalml/pull/1110) (★ 6.1k, Uber): DR-learner ATE standard errors were too small; 95% CI coverage goes from 81% to 93%.
- [Ax](https://github.com/meta/Ax/commit/3fc07ab62d6b61dfaa1e7078b306f60c550420ba) (★ 2.9k, Meta): EB-ashr ranking could return a guardrail-regressing arm as the best arm; top-k Thompson sampling gave a certainly infeasible arm weight 0.23 instead of 0 ([#5343](https://github.com/meta/Ax/commit/04ec24d9707f65ed4f980d230838031b97c62d1f)).
- [statsmodels](https://github.com/statsmodels/statsmodels/pull/11783) (★ 11.8k): R-validated tests (to 1e-6) for odds-ratio score intervals on sparse tables.
- [ms-swift](https://github.com/modelscope/ms-swift/pull/10764) (★ 16.3k): phantom ±0.7 GDPO advantages from float32 noise.
- [LMMs-Eval](https://github.com/EvolvingLMMs-Lab/lmms-eval/pull/1830) (★ 4.5k): standard errors understated 100×; OCRBench v2 aligned with official scoring ([#1831](https://github.com/EvolvingLMMs-Lab/lmms-eval/pull/1831)).
- [MLX-VLM](https://github.com/Neywa-Labs/mlx-vlm/pull/2954) (★ 6.0k): OCRBench and MMMU scorers that gave a perfect model as little as 90% ([#2953](https://github.com/Neywa-Labs/mlx-vlm/pull/2953)).
- [Tianshou](https://github.com/thu-ml/tianshou/pull/1361) (★ 11.1k): BDQ replay priorities summed signed TD errors, so opposite-sign branch errors cancelled.
- [timm](https://github.com/huggingface/pytorch-image-models/pull/2933) (★ 37.4k): NaFlex crops that ignored `max_ratio`.
- [PyHealth](https://github.com/sunlabuiuc/PyHealth/pull/1859) (★ 1.7k): survival metrics that mishandled event–censoring ties ([#1860](https://github.com/sunlabuiuc/PyHealth/pull/1860)).
- [category_encoders](https://github.com/scikit-learn-contrib/category_encoders/pull/603) (★ 2.5k): James–Stein shrinkage double-counted sampling noise; the fix gives about 3× lower MSE.
- [CVXPY](https://github.com/cvxpy/cvxpy/pull/3737) (★ 6.4k): division gradients (zero for 1/x) that broke linearization in sequential convex programming.
- [contextualbandits](https://github.com/david-cortes/contextualbandits/pull/85) (★ 846): LinTS posterior covariance (regret 8040 → 142), and weighted ridge updates ([#86](https://github.com/david-cortes/contextualbandits/pull/86)).
- [pytorch-grad-cam](https://github.com/jacobgil/pytorch-grad-cam/pull/625) (★ 13.0k): ROAD scores that removed 100% of pixels instead of the requested fraction.
- [datasketch](https://github.com/ekzhu/datasketch/pull/357) (★ 3.0k): LSH Ensemble partitions with up to 11× the optimal expected false positives.
- [Pyserini](https://github.com/castorini/pyserini/pull/2878) (★ 2.3k): classifier reranking whose new order was lost in written runs and rank fusion.
- [OpenUnlearning](https://github.com/locuslab/open-unlearning/pull/218) (★ 633): extraction strength that scored unextracted answers up to 1.0 instead of 0.
- [GraKeL](https://github.com/ysig/GraKeL/pull/140) (★ 646): random-walk graph kernels that crashed for exponential and p-step weights.
- [CodeCarbon](https://github.com/mlco2/codecarbon/pull/1505) (★ 2.0k): Raspberry Pi CPU and RAM power reported as 0 W.


### Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white" alt="R"/>
  <img src="https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="HF"/>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain"/>
  <img src="https://img.shields.io/badge/AWS_SageMaker-FF9900?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS"/>
  <img src="https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white" alt="LaTeX"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"/>
</p>



