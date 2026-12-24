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

- [Chronos](https://github.com/amazon-science/chronos-forecasting) (★ 6.5k, Amazon): long-horizon forecast quantiles were biased downward by half a grid step ([#563](https://github.com/amazon-science/chronos-forecasting/pull/563)).
- [Darts](https://github.com/unit8co/darts) (★ 9.6k): ARIMA now exposes the stationarity and invertibility constraints of the underlying model ([#3439](https://github.com/unit8co/darts/pull/3439)).
- [CausalML](https://github.com/uber/causalml) (★ 6.1k, Uber): DR-learner ATE standard errors were too small; 95% CI coverage 81% → 93% ([#1110](https://github.com/uber/causalml/pull/1110)).
- [Ax](https://github.com/meta/Ax) (★ 2.9k, Meta): infeasible arm weighted 0.23, not 0; guardrail-regressing arm ranked best ([#5343](https://github.com/meta/Ax/commit/04ec24d9707f65ed4f980d230838031b97c62d1f), [#5344](https://github.com/meta/Ax/commit/3fc07ab62d6b61dfaa1e7078b306f60c550420ba)).
- [Nevergrad](https://github.com/facebookresearch/nevergrad) (★ 4.2k, Meta): hypervolumes that went wrong, even negative, for points outside the reference box ([#1746](https://github.com/facebookresearch/nevergrad/pull/1746)).
- [statsmodels](https://github.com/statsmodels/statsmodels) (★ 11.8k): R-validated tests (to 1e-6) for odds-ratio score intervals on sparse tables ([#11783](https://github.com/statsmodels/statsmodels/pull/11783)).
- [ms-swift](https://github.com/modelscope/ms-swift) (★ 16.3k): phantom ±0.7 GDPO advantages from float32 noise ([#10764](https://github.com/modelscope/ms-swift/pull/10764)).
- [timm](https://github.com/huggingface/pytorch-image-models) (★ 37.4k): NaFlex random crops ignored `max_ratio`, so a 96×96 image was upsampled 4× to 384×384 ([#2933](https://github.com/huggingface/pytorch-image-models/pull/2933)).
- [Recommenders](https://github.com/recommenders-team/recommenders) (★ 22.0k): SAR time-decay normalization on repeated events scored 0.75 instead of 1.0 ([#2497](https://github.com/recommenders-team/recommenders/pull/2497)).
- [tsfresh](https://github.com/blue-yonder/tsfresh) (★ 9.5k): sample entropy biased upward on short series; aligned with Richman–Moorman ([#1153](https://github.com/blue-yonder/tsfresh/pull/1153)).

<details>
<summary><b>32 more merged fixes</b></summary>

- [pytorch-grad-cam](https://github.com/jacobgil/pytorch-grad-cam) (★ 13.0k): ROAD scores that removed 100% of pixels instead of the requested fraction ([#625](https://github.com/jacobgil/pytorch-grad-cam/pull/625)).
- [KoboldCpp](https://github.com/LostRuins/koboldcpp) (★ 12.5k): Mirostat state never reset per generation; tail-free sampling dropped cutoff token ([#2723](https://github.com/LostRuins/koboldcpp/pull/2723), [#2724](https://github.com/LostRuins/koboldcpp/pull/2724)).
- [Tianshou](https://github.com/thu-ml/tianshou) (★ 11.1k): BDQ replay priorities summed signed TD errors, so opposite-sign errors cancelled ([#1361](https://github.com/thu-ml/tianshou/pull/1361)).
- [BayesianOptimization](https://github.com/bayesian-optimization/BayesianOptimization) (★ 8.7k): Constant Liar crashed on categorical parameters and reused stale integer lies ([#635](https://github.com/bayesian-optimization/BayesianOptimization/pull/635)).
- [CVXPY](https://github.com/cvxpy/cvxpy) (★ 6.4k): division gradients (zero for 1/x) that broke sequential convex programming ([#3737](https://github.com/cvxpy/cvxpy/pull/3737)).
- [NeuralForecast](https://github.com/Nixtla/neuralforecast) (★ 4.3k, Nixtla): N-HiTS/N-BEATS blocks stacked two Linear layers with no activation in between ([#1815](https://github.com/Nixtla/neuralforecast/pull/1815)).
- [utilsforecast](https://github.com/Nixtla/utilsforecast) (★ 110, Nixtla): 1.5× faster preprocessing for StatsForecast, MLForecast and NeuralForecast ([#384](https://github.com/Nixtla/utilsforecast/pull/384)).
- [LMMs-Eval](https://github.com/EvolvingLMMs-Lab/lmms-eval) (★ 4.5k): standard errors understated 100×; OCRBench v2 aligned with official scoring ([#1830](https://github.com/EvolvingLMMs-Lab/lmms-eval/pull/1830), [#1831](https://github.com/EvolvingLMMs-Lab/lmms-eval/pull/1831)).
- [EvalScope](https://github.com/modelscope/evalscope) (★ 3.8k): yes/no benchmark scoring reported recall 1.0, not 0.2, when replies gave no verdict ([#2397](https://github.com/modelscope/evalscope/pull/2397)).
- [Oumi](https://github.com/oumi-ai/oumi) (★ 9.4k): F1 and balanced accuracy reported a random bootstrap draw, not the sample value, with CIs on ([#2804](https://github.com/oumi-ai/oumi/pull/2804)).
- [NumPyro](https://github.com/pyro-ppl/numpyro) (★ 2.8k): MCMC effective sample sizes went negative (−69k) on antithetic chains; now follows Stan ([#2471](https://github.com/pyro-ppl/numpyro/pull/2471)).
- [datasketch](https://github.com/ekzhu/datasketch) (★ 3.0k): LSH Ensemble partitions with up to 11× the optimal expected false positives ([#357](https://github.com/ekzhu/datasketch/pull/357)).
- [Robotics Toolbox](https://github.com/petercorke/robotics-toolbox-python) (★ 3.6k): joint trajectories that ignored a non-zero start time and began off the start pose ([#1035](https://github.com/petercorke/robotics-toolbox-python/pull/1035)).
- [RF-DETR](https://github.com/roboflow/rf-detr) (★ 10.4k, Roboflow): GPU (Kornia) color jitter and affine shear diverged from the CPU backend ([#1861](https://github.com/roboflow/rf-detr/pull/1861), [#1875](https://github.com/roboflow/rf-detr/pull/1875)).
- [TransformerLens](https://github.com/TransformerLensOrg/TransformerLens) (★ 4.2k): biased bootstrap medians made activation-patching intervals depend on sign ([#2141](https://github.com/TransformerLensOrg/TransformerLens/pull/2141)).
- [Vega](https://github.com/vega/vega) (★ 12.1k): `cume_dist` gave a tied first row 0.25 instead of 0.5, which also shifted `ntile` ([#4467](https://github.com/vega/vega/pull/4467)).
- [MLX-VLM](https://github.com/Neywa-Labs/mlx-vlm) (★ 6.0k): OCRBench and MMMU scorers that gave a perfect model as little as 90% ([#2953](https://github.com/Neywa-Labs/mlx-vlm/pull/2953), [#2954](https://github.com/Neywa-Labs/mlx-vlm/pull/2954)).
- [category_encoders](https://github.com/scikit-learn-contrib/category_encoders) (★ 2.5k): James–Stein shrinkage double-counted sampling noise; about 3× lower MSE ([#603](https://github.com/scikit-learn-contrib/category_encoders/pull/603)).
- [contextualbandits](https://github.com/david-cortes/contextualbandits) (★ 846): LinTS posterior covariance (regret 8040 → 142) and ridge/intercept fixes ([#85](https://github.com/david-cortes/contextualbandits/pull/85), [#86](https://github.com/david-cortes/contextualbandits/pull/86), [#88](https://github.com/david-cortes/contextualbandits/pull/88)).
- [TorchRL](https://github.com/pytorch/rl) (★ 3.7k, PyTorch): the RLHF adaptive KL controller lowered its penalty when KL exceeded the target ([#4857](https://github.com/pytorch/rl/pull/4857)).
- [Sample Factory](https://github.com/alex-petrenko/sample-factory) (★ 1.0k): the learner ignored action masks, so PPO ratios fell to 0.22 at unchanged weights ([#342](https://github.com/alex-petrenko/sample-factory/pull/342)).
- [PyHealth](https://github.com/sunlabuiuc/PyHealth) (★ 1.7k): survival metrics that mishandled event–censoring ties ([#1859](https://github.com/sunlabuiuc/PyHealth/pull/1859), [#1860](https://github.com/sunlabuiuc/PyHealth/pull/1860)).
- [PyCM](https://github.com/sepandhaghighi/pycm) (★ 1.5k): weighted Krippendorff's alpha used the wrong chance agreement; now matches irrCAC ([#695](https://github.com/sepandhaghighi/pycm/pull/695)).
- [Pyserini](https://github.com/castorini/pyserini) (★ 2.3k): classifier reranking whose new order was lost in written runs and rank fusion ([#2878](https://github.com/castorini/pyserini/pull/2878)).
- [FlashRAG](https://github.com/RUC-NLPIR/FlashRAG) (★ 3.6k): REPLUG averaged logits instead of probabilities across retrieved documents ([#291](https://github.com/RUC-NLPIR/FlashRAG/pull/291)).
- [PyPOTS](https://github.com/WenjieDu/PyPOTS) (★ 2.1k): anomaly scores dominated by zero-filled missing entries instead of the observed values ([#1017](https://github.com/WenjieDu/PyPOTS/pull/1017)).
- [OpenUnlearning](https://github.com/locuslab/open-unlearning) (★ 633): extraction strength that scored unextracted answers up to 1.0 instead of 0 ([#218](https://github.com/locuslab/open-unlearning/pull/218)).
- [GraKeL](https://github.com/ysig/GraKeL) (★ 646): random-walk graph kernels that crashed for exponential and p-step weights ([#140](https://github.com/ysig/GraKeL/pull/140)).
- [NetworKit](https://github.com/networkit/networkit) (★ 0.9k): link-prediction ROC AUC that shifted by up to 0.1 when nodes were relabeled ([#1720](https://github.com/networkit/networkit/pull/1720)).
- [scoringrules](https://github.com/frazane/scoringrules) (★ 112, MeteoSwiss): hypergeometric CRPS summed over only part of the support and returned 0 ([#189](https://github.com/frazane/scoringrules/pull/189)).
- [PsychoPy](https://github.com/psychopy/psychopy) (★ 2.1k): monitor gamma calibration that inferred the luminance offset with 1/γ instead of γ ([#7969](https://github.com/psychopy/psychopy/pull/7969)).
- [CodeCarbon](https://github.com/mlco2/codecarbon) (★ 2.0k): Raspberry Pi CPU and RAM power reported as 0 W ([#1505](https://github.com/mlco2/codecarbon/pull/1505)).

</details>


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



