# Awesome Diffusion Models in Finance Papers

A curated list of papers on learned generative diffusion, flow, and closely related stochastic-interpolant models for finance.

## Citation

This list accompanies our survey [*Generative Diffusion Models in Finance: A Survey*](https://doi.org/10.1145/3863959.3873501) (ACM SAC 2027). If you find it useful, please cite:

```bibtex
@inproceedings{wang2027generative,
  title     = {Generative Diffusion Models in Finance: A Survey},
  author    = {Wang, Zhuohan and Ventre, Carmine},
  booktitle = {Proceedings of the 42nd ACM/SIGAPP Symposium on Applied Computing (SAC '27)},
  year      = {2027},
  publisher = {ACM},
  address   = {Gwangju, Republic of Korea},
  doi       = {10.1145/3863959.3873501}
}
```

## Scope

Included papers should use a learned diffusion/flow generator, or make a finance-specific contribution that directly evaluates such models. Classical financial "diffusion" in the SDE/PDE sense is not included unless the paper also contains a learned generative diffusion or flow model. Related time-series, tabular, decision-making, and non-diffusion finance generators are listed separately as background or baselines. Within each category, papers are ordered by year and then alphabetically by first author name.

![taxonomy](images/taxonomy.png)

Finance-facing entries use compact domain tags in the format `Region / Asset / Data`:

- `Region`: the market or dataset region, such as `US`, `CN`, `HK`, `JP`, or `Multi`.
- `Asset`: the traded asset, financial instrument, or record type, such as `Stock`, `Option`, `Future`, `ETF`, `Credit`, or `Payment`.
- `Data`: the financial data representation used by the diffusion model, such as `Price series`, `Return series`, `Orderflow`, `Correlation matrix`, `IV surface`, or `Yield curve`.

Use `Global` for general methods, `Synthetic` for simulated-only data, and `Unknown` when the paper does not specify the market region, asset, or data representation clearly.

## Contents

- [Related Surveys and Resources](#related-surveys-and-resources)
- [Financial Time Series Data](#financial-time-series-data)
  - [Unconditional Generation](#unconditional-generation)
  - [Conditional Generation](#conditional-generation)
  - [Prediction and Trading](#prediction-and-trading)
- [Limit Order Book Data](#limit-order-book-data)
  - [Orderflow Generation](#orderflow-generation)
  - [Orderbook Generation](#orderbook-generation)
- [Tabular Data](#tabular-data)
  - [Synthesis and Augmentation](#synthesis-and-augmentation)
  - [Privacy and Trustworthiness](#privacy-and-trustworthiness)
- [Structured Financial Objects](#structured-financial-objects)
- [Related Finance Generators](#related-finance-generators)
- [Related Foundations and Backbones](#related-foundations-and-backbones)
- [Contributing](#contributing)

## Related Surveys and Resources

- Large Language Models in Finance: A Survey, ICAIF 2023. [paper](https://arxiv.org/abs/2311.10723)
- Diffusion Models for Reinforcement Learning: A Survey, arXiv 2023. [paper](https://arxiv.org/abs/2311.01223) [list](https://github.com/apexrl/diff4rlsurvey)
- Synthetic Data Applications in Finance, arXiv 2024. [paper](https://arxiv.org/abs/2401.00081)
- Limit Order Book Simulations: A Review, arXiv 2024. [paper](https://arxiv.org/abs/2402.17359)
- Diffusion and Flow Matching Models for Tabular Data: A Survey, arXiv 2025. [paper](https://arxiv.org/abs/2502.17119) [list](https://github.com/Diffusion-Model-Leiden/awesome-diffusion-models-for-tabular-data)
- Large Language Model Agents for Investment Management: Foundations, Benchmarks, and Research Frontiers, ICAIF 2025. [paper](https://doi.org/10.1145/3768292.3770387)
- A Survey of Diffusion-Based Generative Models for Electronic Order Book Simulation, SSRN 2026. [paper](https://doi.org/10.2139/ssrn.6364758)
- A Survey on Diffusion Models for Time Series and Spatio-Temporal Data, ACM Computing Surveys 2026. [paper](https://arxiv.org/abs/2404.18886) [journal](https://doi.org/10.1145/3783986) [list](https://github.com/yyysjz1997/Awesome-TimeSeries-SpatioTemporal-Diffusion-Model)

## Financial Time Series Data

### Unconditional Generation

- Generative Models for Financial Time Series Data: Enhancing Signal-to-Noise Ratio and Addressing Data Scarcity in A-Share Market, arXiv 2024. CN / Stock / Price series. [paper](https://arxiv.org/abs/2501.00063)
- Generative Learning for Financial Time Series with Irregular and Scale-Invariant Patterns, ICLR 2024. US / Multi-asset / Price series. [paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/f90fc76b199fe6b0ec2a51aaf72c3277-Abstract-Conference.html)
- Comparative Study of Two Generative AI Models for Long Time-Series Generation, Journal of Financial Data Science 2024. US / Stock / Price series. [paper](https://doi.org/10.3905/jfds.2024.1.179)
- Beyond Monte Carlo: Harnessing Diffusion Models to Simulate Financial Market Dynamics, arXiv 2024. US / Stock / Return vectors. [paper](https://arxiv.org/abs/2412.00036)
- Synthetic Asset Price Paths Generation Using Denoising Diffusion Probabilistic Model, SCML 2024. Synthetic / Stock, Option / Price series. [paper](https://scml.jp/2024/paper/8/CameraReady/scml2024.pdf)
- DFCH: Diffusion Based Conditional Heteroskedasticity for Generating Long-Term and High-Frequency Financial Time-Series Data, ICEBE 2024. US / Stock / Return series. [paper](https://doi.org/10.1109/ICEBE62490.2024.00035)
- Diffusion Factor Models: Generating High-Dimensional Returns with Factor Structure, arXiv 2025. US / Stock / Return series. [paper](https://arxiv.org/abs/2504.06566) [code](https://github.com/xymmmm00/diffusion_factor_model)
- A diffusion-based generative model for financial time series via geometric Brownian motion, arXiv 2025. US / Stock / Price series. [paper](https://arxiv.org/abs/2507.19003)
- TSTR for Financial Fraud: Learning to Detect Manipulation Without Real Data, ICAIF 2025. Global / Crypto / Price series. [paper](https://doi.org/10.1145/3768292.3770393)
- Modeling Asset Price Process: An Approach for Imaging Price Chart with Generative Diffusion Models, Computational Economics 2025. US / Index / Price chart images. [paper](https://doi.org/10.1007/s10614-024-10668-4)
- Generation of Synthetic Financial Time Series by Diffusion Models, Quantitative Finance 2025. US / Stock / Return & Volume series. [paper](https://arxiv.org/abs/2410.18897)
- Tail-Diffusion: Simulation Scenarios in Finance with Denoising Diffusion Models and Tail Risk Analysis, CCIS 2025. US / Stock, ETF / Return series. [paper](https://doi.org/10.1007/978-3-031-98167-8_13)
- SBBTS: A Unified Schrödinger-Bass Framework for Synthetic Financial Time Series, arXiv 2026. US / Stock / Return series. [paper](https://arxiv.org/abs/2604.07159) [code](https://github.com/alexouadi/SBBTS)
- Diffusion Models for Adaptive Sequential Data Generation, arXiv 2026. US / Stock / Return series. [paper](https://arxiv.org/abs/2606.06007) [code](https://github.com/yinbinhan/adapted_diffusion_model)
- Generating Synthetic Stock Return Distributions with Diffusion Models, CIFEr 2026. Multi / Index / Return series. [paper](https://doi.org/10.1109/CIFEr67845.2026.11692395)
- Nonparametric generative modeling for time series via Schrödinger bridge, JMLR 2026. US / Stock / Price series. [paper](https://arxiv.org/abs/2304.05093) [code](https://github.com/hamdouchm/SBTimeSeries)
- QuantDiffusion: Deep Generation of Multivariate Financial Scenarios for Portfolio Risk Assessment, ICAIF 2026. Multi / Multi-asset / Return series. [paper](https://doi.org/10.1145/3858063.3858781) [code](https://github.com/finxlab/QuantDiffusion)
- Schrödinger bridges with jumps for time series generation, arXiv 2026. Global / Stock / Price series. [paper](https://arxiv.org/abs/2602.20011)
- High-Quality Synthetic Financial Time-Series using a GAN-Diffusion Framework, arXiv 2026. US / Stock / Price series & Volume. [paper](https://arxiv.org/abs/2605.27113)
- Denoising Subordinated Probabilistic Models: Diffusion with a Tempered-Stable Volatility Clock, and What the Noise Mechanism Actually Controls, arXiv 2026. Synthetic / Finance / Return series. [paper](https://arxiv.org/abs/2607.19218)
- When Synthetic Markets Look Real but Aren't: Cross-asset tail dependence as a realism diagnostic for financial data generators, ICAIF 2026. US / Stock / Return series. [paper](https://doi.org/10.1145/3858063.3858873)
- Improving Machine Learning Performance with Synthetic Augmentation, arXiv 2026. US / Stock / Return series. [paper](https://arxiv.org/abs/2604.14498)
- Generating Multivariate Financial Time Series with MSSTD-Diff: Multiscale Spatial–Temporal Dynamics Diffusion Model, Journal of Financial Data Science 2026. Unknown / Index / Return series. [paper](https://doi.org/10.3905/jfds.2026.004)
- Diachronic Sample Integration: Robust Tail-Risk Estimation with Generative Models, arXiv 2026. US / Stock / Return series. [paper](https://arxiv.org/abs/2607.10810) [code](https://github.com/ShuningZhao/DSI)

### Conditional Generation

- On the Constrained Time-Series Generation Problem, NeurIPS 2023. US / Stock / Price series. [paper](https://arxiv.org/abs/2307.01717)
- Multi-Agent Regime-Conditioned Diffusion (MARCD) for CVaR-Constrained Portfolio Decisions, arXiv 2025. US / ETF / Return series. [paper](https://arxiv.org/abs/2510.10807)
- Financial Wind Tunnel: A Retrieval-Augmented Market Simulator, arXiv 2025. CN / Stock / Price series. [paper](https://arxiv.org/abs/2503.17909) [code](https://anonymous.4open.science/r/fwt_-E852)
- Diffusion-Augmented Reinforcement Learning for Robust Portfolio Optimization under Stress Scenarios, NeurIPS 2025 Workshop on Generative AI in Finance. US / Stock / Return series. [paper](https://arxiv.org/abs/2510.07099)
- Diffusion Generative Models Meet Compressed Sensing, with Applications to Imaging and Finance, arXiv 2025. US / Stock, Macro / Price series. [paper](https://arxiv.org/abs/2509.03898) [code](https://github.com/ZhengyiGuo2002/CSDM-code)
- Norm-Salvaged Embedding: Improving Condition Alignment of Synthetic Time Series Generation in Finance, ICAIF 2025. JP / Stock / Return series. [paper](https://doi.org/10.1145/3768292.3770342)
- InterDiff: Synthesizing Financial Time Series with Inter-Stock Correlations via Classifier-Free Guided Diffusion, ECML-PKDD 2025. CN / Stock / Price series. [paper](https://link.springer.com/chapter/10.1007/978-3-032-06118-8_13)
- CoFinDiff: Controllable Financial Diffusion Model for Time Series Generation, IJCAI 2025. JP / Stock / Price series. [paper](https://arxiv.org/abs/2503.04164)
- Conditional Diffusion Model with Volatility Estimation for Financial Time-Series Generation, IIAI-AAI 2025. Synthetic / Finance / Price series. [paper](https://doi.org/10.1109/IIAI-AAI67470.2025.00143)
- Diffusion-Based Scenario Tree Generation for Multivariate Time Series Prediction and Multistage Stochastic Optimization, arXiv 2025. US / Energy / Price series. [paper](https://arxiv.org/abs/2509.14832)
- Deep Learning-Based Privacy Preserving Diffusion-Driven Synthetic Finance for Robust Stress Testing, IEEE Access 2026. US / Multi-asset / Return series. [paper](https://doi.org/10.1109/ACCESS.2026.3675929)
- Relational Factor Diffusion for Controllable Market Simulation, ICAIF 2026. CN / Stock / Return series. [paper](https://doi.org/10.1145/3858063.3858771)
- LFTD: Transformer-Enhanced Diffusion Model for Realistic Financial Time-Series Data Generation, AI 2026. KR / Finance / Financial statement series. [paper](https://doi.org/10.3390/ai7020060)
- Measuring the Causal Validity of Macro-Conditioned Market Simulators, ICAIF 2026. Synthetic / Macro / Return series. [paper](https://doi.org/10.1145/3858063.3858831)
- TAPES: Terminal Adjoint-Propagated Error Scheduling for Financial Diffusion Samplers, ICAIF 2026. US / Stock / Return series. [paper](https://arxiv.org/abs/2611.16484)
- Probabilistic Signature Inversion: Learning Conditional Distributions from Truncated Signatures, NeurIPS 2026. Global / Index / Price paths. [paper](https://arxiv.org/abs/2606.15332) [code](https://github.com/Junoh-Kang/ProbSigInv)
- Scenario Augmentation for Rare Financial Events via Multimodal Latent Diffusion, NeurIPS 2026 Workshop. US / Stock / Return series. [paper](https://arxiv.org/abs/2611.07282)
- Domain-adversarial conditional autoencoders for cross-market factor pricing and CVaR tail-risk allocation: an exploratory study of the NIFTY-50 and S&P 500, Int. J. Networked and Distributed Computing 2026. Multi / Stock / Return series. [paper](https://doi.org/10.1007/s44227-026-00140-0)
- Conditional Flow Matching for Macroeconomic Dynamics: A Schrödinger Bridge Approach to Modeling Cross-Country GDP and Inflation, Computational Economics 2026. Multi / Macro / Macro series. [paper](https://doi.org/10.1007/s10614-026-11480-y)
- Decision-Weighted Flow Matching for Contextual Stochastic Optimization, arXiv 2026. US / Stock / Return series. [paper](https://arxiv.org/abs/2606.16790)
- Time Series Generative AI for Asset Investment, ECTI-CON 2026. Multi / Multi-asset / Price paths. [paper](https://doi.org/10.1109/ecti-con68836.2026.11608893)
- PHINN: Persistent Homology Inspired Neural Network for Rare-Event Time Series Generation, arXiv 2026. Multi / Multi / Price series. [paper](https://arxiv.org/abs/2606.15452)
- Exploring Semantics-Frequency Alignment in Diffusion Transformers for Financial Time Series Generation, CIKM 2026. CN / Future / Price series. [paper](https://doi.org/10.1145/3799682.3841011)

### Prediction and Trading

- Diffusion Variational Autoencoder for Tackling Stochasticity in Multi-Step Regression Stock Price Prediction, CIKM 2023. US / Stock / Price series. [paper](https://dl.acm.org/doi/10.1145/3583780.3614915) [code](https://github.com/kentang2017/diffusion-vae)
- Graph Denoising Networks: A Deep Learning Framework for Equity Portfolio Construction, ICAIF 2023. US / Stock / Return series. [paper](https://doi.org/10.1145/3604237.3626903)
- DiffSTOCK: Probabilistic Relational Stock Market Predictions using Diffusion Models, ICASSP 2024. US / Stock / Price series. [paper](https://arxiv.org/abs/2403.14063)
- A Spatio-Temporal Diffusion Model for Missing and Real-Time Financial Data Inference, CIKM 2024. US / Stock / Firm-characteristic panel. [paper](https://doi.org/10.1145/3627673.3679806)
- DiffsFormer: A Diffusion Transformer on Stock Factor Augmentation, arXiv 2024. CN / Stock / Price series. [paper](https://arxiv.org/abs/2402.06656)
- A Financial Time Series Denoiser Based on Diffusion Models, ICAIF 2024. US / Stock / Price series. [paper](https://doi.org/10.1145/3677052.3698649) [arXiv](https://arxiv.org/abs/2409.02138)
- Solving Dynamic Portfolio Selection Problems via Score-Based Diffusion Models, arXiv 2025. US / Stock / Return series. [paper](https://arxiv.org/abs/2507.09916)
- DHMoE: Diffusion Generated Hierarchical Multi-Granular Expertise for Stock Prediction, AAAI 2025. US, CN, HK / Stock / Price series. [paper](https://ojs.aaai.org/index.php/AAAI/article/view/33250)
- Generative AI-Based Stochastic Forecasting Models for Predictive Analysis in High-Volatility, Multi-Asset Financial Markets, ICCR 2025. Multi / Multi-asset / Price series. [paper](https://doi.org/10.1109/iccr67387.2025.11292008)
- Factor-Based Conditional Diffusion Model for Contextual Portfolio Optimization, arXiv 2025. CN / Stock / Return series. [paper](https://arxiv.org/abs/2509.22088)
- Exploring Diffusion Models for Generative Forecasting of Financial Charts, arXiv 2025. Global / Bitcoin Future / Price series. [paper](https://arxiv.org/abs/2509.02308)
- FlowHFT: Imitation Learning via Flow Matching Policy for Optimal High-Frequency Trading under Diverse Market Conditions, arXiv 2025. Synthetic / Stock / Synthetic data. [paper](https://arxiv.org/abs/2505.05784)
- FlowOE: Imitation Learning with Flow Policy from Ensemble RL Experts for Optimal Execution under Heston Volatility and Concave Market Impacts, arXiv 2025. Synthetic / Stock / Trading actions. [paper](https://arxiv.org/abs/2506.05755)
- Graph-Based Features and Refined Diffusion Models for Stock Price Prediction, LNNS 2025. US / Stock / Price series. [paper](https://doi.org/10.1007/978-3-031-90606-0_22)
- Diffusion model based on stochastic differential equation with transformer for stock price prediction, Applied Soft Computing 2025. Multi / Index / Price series. [paper](https://doi.org/10.1016/j.asoc.2025.113763)
- Uncertainty-Guided Diffusion Policies for Deep Reinforcement Learning in Cryptocurrency Trading, CCSB 2025. Global / Crypto / Trading actions. [paper](https://doi.org/10.1109/ccsb66722.2025.11154150)
- Diffusion-Based Forecasting for Uncertainty-Aware Model Predictive Control, EUSIPCO 2025. US / Electricity / Price series. [paper](https://arxiv.org/abs/2503.15095)
- Factor Dimensionality and the Bias-Variance Tradeoff in Diffusion Portfolio Models, ICLR 2026 TSALM Workshop. US / Stock / Return series. [paper](https://arxiv.org/abs/2603.10385)
- A Multi-Axis Heterogeneous Deep Ensemble for Stock Price Forecasting, WEBIST 2026. US / Stock / Price series. [paper](https://doi.org/10.5220/0015362200004983)
- Beyond Gaussian Forecasts: OFI-Conditioned Predictive Distributions for High-Frequency Returns and Volatility, ICAIF 2026. US / Stock / Return series. [paper](https://doi.org/10.1145/3858063.3858895)
- Diffolio: A Diffusion Model for Multivariate Probabilistic Financial Time-Series Forecasting and Portfolio Construction, Information Fusion 2026. US / Stock / Return series. [paper](https://arxiv.org/abs/2511.07014)
- FiDiM: Financial Diffusion Mamba for Multivariate Financial Time Series Generation and Prediction, CCIS 2026. US / ETF / Return series. [paper](https://doi.org/10.1007/978-981-92-8137-4_26)
- Probabilistic Multivariate Time Series Forecasting with Diffusion Copulas, ICLR 2026 Workshop. Global / Crypto / Return series. [paper](https://arxiv.org/abs/2605.19685)
- Variational Diffusion Models for Generative Financial Forecasting under Regime-Switching Dynamics, ICETICS 2026. Synthetic / Finance / Price series. [paper](https://doi.org/10.1109/ICETICS69505.2026.11651283)
- Retrieval-Augmented Diffusion Modeling for Stochastic Discount Factor Portfolios, NeurIPS 2026. US / Stock / Portfolio weights. [paper](https://arxiv.org/abs/2609.35086) [code](https://github.com/xinyangli5579-star/RADAR)
- Speak Before You Trade: Language-Grounded Flow Matching for Interpretable and Smooth Quantitative Trading, IEEE Access 2026. Multi / Stock, Crypto / Trading actions. [paper](https://doi.org/10.1109/access.2026.3702886)
- Deep Diffusion Reinforcement Learning for Options Hedging, Computational Economics 2026. US / Option / Hedging actions. [paper](https://doi.org/10.1007/s10614-026-11415-7)
- VARDiff: Vision-augmented retrieval-guided diffusion for stock forecasting, Information Sciences 2026. US / Stock / Price series. [paper](https://doi.org/10.1016/j.ins.2026.123113)
- STABLE: Shift-Tolerant Allocation via Black-Litterman Using Conditional Diffusion Estimates, ICLR 2026. Multi / Stock / Return series. [paper](https://openreview.net/forum?id=VltZQpfarw)
- MARS-Diff: Guarded Residual Diffusion for Leakage-Disciplined Probabilistic Portfolio-Loss Forecasting, Journal of Forecasting 2026. US / ETF, Stock / Return series. [paper](https://doi.org/10.1002/for.70219)
- Graph Signal Generative Diffusion Models, ICASSP 2026. US / Stock / Price series. [paper](https://arxiv.org/abs/2509.17250)
- Flowz: When Does Learning Forecast Errors Add Value? Conditional Flow Matching for Financial Price Forecasts, arXiv 2026. US / Stock / Price series. [paper](https://arxiv.org/abs/2610.29991) [code](https://CRAN.R-project.org/package=flowz)
- AllocFlow: End-to-End Portfolio Trading Action Generation from Raw Market Data, arXiv 2026. Global / Crypto Future / Portfolio weights. [paper](https://arxiv.org/abs/2611.19937)
- SHADE: Shrinkage via Halted Alpha-stable Denoising for Heavy-Tailed Probabilistic Time Series Forecasting, arXiv 2026. Global / Crypto / Price series. [paper](https://arxiv.org/abs/2610.26358)
- Causal-DFM: Diffusion-Based Causal-Invariant Dynamic Factor Model for Stock Return Prediction, KDD 2026. CN, US / Stock / Factor series. [paper](https://doi.org/10.1145/3770855.3818050) [code](https://github.com/bjtu-yzh/Causal-DFM)
- KiT: A Foundation Model for Financial Time-Series Forecasting using DiffusionTransformers, arXiv 2026. Multi / Stock / Price series. [paper](https://arxiv.org/abs/2609.34507) [code](https://github.com/Luciferbobo/KiT)

## Limit Order Book Data

### Orderflow Generation

- Neural stochastic agent-based limit order book simulation with neural point process and diffusion probabilistic model, Intelligent Systems in Accounting, Finance and Management 2024. US / Stock / LOB orderflow. [paper](https://doi.org/10.1002/isaf.1553)
- TRADES: Generating Realistic Market Simulations with Diffusion Models, ECAI 2025. US / Stock / LOB orderflow. [paper](https://arxiv.org/abs/2502.07071) [code](https://github.com/LeonardoBerti00/DeepMarket)
- Controllable Financial Market Generation with Diffusion Guided Meta Agent, AAAI 2026. CN / Stock / LOB orderflow. [paper](https://arxiv.org/abs/2408.12991) [code](https://github.com/microsoft/TimeCraft)
- OrderFlowDiT: Transport-Regularized Diffusion Transformer for Probabilistic Limit-Order Supply Forecasting, arXiv 2026. US / Stock / LOB orderflow. [paper](https://arxiv.org/abs/2610.22727)
- Limit Order Book Event Stream Prediction with Diffusion Model, Data Science and Engineering 2026. US, CN / Stock / LOB orderflow. [paper](https://arxiv.org/abs/2412.09631) [code](https://github.com/zhengzetao/LOBDIF)

### Orderbook Generation

- Painting the Market: Generative Diffusion Models for Financial Limit Order Book Simulation and Forecasting, arXiv 2025. US / Stock / LOB snapshots. [paper](https://arxiv.org/abs/2509.05107)
- DiffVolume: Diffusion Models for Volume Generation in Limit Order Books, ICAIF 2025. US / Stock / LOB volume. [paper](https://arxiv.org/abs/2508.08698)
- Probabilistic Limit Order Book Forecasting with Conditional Diffusion Models, ICAIF 2026. Multi / Stock, Bitcoin / LOB snapshots. [paper](https://arxiv.org/abs/2610.25495) [code](https://github.com/junyuchen-econ/LOBGrad)
- BookDiT: Reducing Autoregressive Rollout Drift in Limit Order Book World Models, ICAIF 2026. US / Stock / LOB snapshots. [paper](https://doi.org/10.1145/3858063.3858899)
- DiffLOB: Diffusion Models for Counterfactual Generation in Limit Order Books, IJCAI-ECAI 2026. US / Stock / LOB snapshots. [paper](https://arxiv.org/abs/2602.03776) [code](https://github.com/ZhuoHan1998/DiffLOB)
- FlowLOB: Efficient and Controllable Limit Order Book Generation with Flow Matching, ICAIF 2026. HK / Stock / LOB trajectories. [paper](https://arxiv.org/abs/2608.13096)
- LegalLOB: Generating Structurally Valid Level-2 Limit Order Book Trajectories with Diffusion Models, ICAIF 2026. US / Stock / LOB trajectories. [paper](https://doi.org/10.1145/3858063.3858881) [code](https://github.com/moderncavemann/LegalLOB)

## Tabular Data

### Synthesis and Augmentation

- FinDiff: Diffusion Models for Financial Tabular Data Generation, ICAIF 2023. Multi / Credit, Payment, Fund / Tabular. [paper](https://arxiv.org/abs/2309.01472) [code](https://github.com/sattarov/FinDiff)
- Generative AI for Banks: Benchmarks and Algorithms for Synthetic Financial Transaction Data, WITS 2024. Unknown / Payment / Tabular. [paper](https://arxiv.org/abs/2412.14730)
- Entity-based Financial Tabular Data Synthesis with Diffusion Models, ICAIF 2024. Multi / Finance / Tabular. [paper](https://doi.org/10.1145/3677052.3698625)
- Mitigating Data Imbalance in Credit Prediction using the Diffusion Model, Smart Media Journal 2024. US / Credit / Tabular. [paper](https://doi.org/10.30693/smj.2024.13.02.9)
- Synthetic Data Generation for Fraud Detection Using Diffusion Models, Information and Security 2024. Multi / Fraud / Tabular. [paper](https://www.isij.eu/article/synthetic-data-generation-fraud-detection-using-diffusion-models)
- FraudDiffuse: Diffusion-aided Synthetic Fraud Augmentation for Improved Fraud Detection, ICAIF 2024. Multi / Fraud / Tabular. [paper](https://doi.org/10.1145/3677052.3698658)
- Imb-FinDiff: Conditional Diffusion Models for Class Imbalance Synthesis of Financial Tabular Data, ICAIF 2024. Multi / Finance / Tabular. [paper](https://doi.org/10.1145/3677052.3698659)
- Generative hybrid models for fraud detection in auto insurance with a comparative analysis of VAE, GAN, and diffusion approaches, Discover Artificial Intelligence 2025. Unknown / Insurance / Tabular. [paper](https://doi.org/10.1007/s44163-025-00574-5)
- A Data Augmentation Method for Financial Datasets Using Diffusion Models with Self-Attention Mechanism, ISCAIT 2025. TW / Credit / Tabular. [paper](https://doi.org/10.1109/iscait64916.2025.11010379)
- Unsupervised Anomaly Detection Using Flow Matching on Tabular Data, arXiv 2026. Multi / Finance / Tabular. [paper](https://arxiv.org/abs/2608.19801)
- EmDT: Embedding Diffusion Transformer for Tabular Data Generation in Fraud Detection, arXiv 2026. Multi / Fraud / Tabular. [paper](https://arxiv.org/abs/2603.13566)
- FraudGraph-Diff: Graph-Enhanced and Diffusion-Aided Fraud Detection for QR/PromptPay in Thailand, KST 2026. TH / Payment / Tabular. [paper](https://doi.org/10.1109/kst67832.2026.11431668)
- Usefulness of Quantile-Aware Diffusion Modeling for Highly Imbalanced Tabular Data, arXiv 2026. EU / Fraud / Tabular. [paper](https://arxiv.org/abs/2610.05825) [code](https://github.com/abutalha-maths/quantile-tabddpm)
- Robust Credit Risk Prediction via Feature Rebalancing and Rectified Flow Augmentation, CCIS 2026. Multi / Credit / Tabular. [paper](https://doi.org/10.1007/978-981-92-8119-0_32)

### Privacy and Trustworthiness

- Federated Diffusion Modeling with Differential Privacy for Tabular Data Synthesis, arXiv 2024. Global / Finance / Tabular. [paper](https://arxiv.org/abs/2412.16083)
- FedTabDiff: Federated Learning of Diffusion Probabilistic Models for Synthetic Mixed-Type Tabular Data Generation, arXiv 2024. US / Payment / Tabular. [paper](https://arxiv.org/abs/2401.06263) [code](https://github.com/sattarov/FedTabDiff)
- Constrained Tabular Diffusion for Finance, ICAIF 2025 / arXiv 2026. Multi / Finance / Tabular. [paper](https://arxiv.org/abs/2606.28674)
- Synthetic Data Generation and Federated Learning as Innovative Solutions for Data Privacy in Finance, FEMIB 2025. TW / Credit / Tabular. [paper](https://doi.org/10.5220/0013440900003956)
- Privacy Preserving Diffusion Models for Mixed-Type Tabular Data Generation, arXiv 2025. Multi / Finance / Tabular. [paper](https://arxiv.org/abs/2512.00638) [code](https://github.com/sattarov/DP-FinDiff)
- Collaborative Synthetic Data for Privacy-Preserving Financial Fraud Detection Across Organizational Silos, ICIS 2026. Multi / Fraud / Tabular. [paper](https://arxiv.org/abs/2609.33754) [code](https://github.com/SimeonAllmendinger/collafuse-for-fraud-detection)
- Designing Policy-Compliant Counterfactual Explanations for Fair and Transparent Credit Risk Assessment, ICSSIT 2026. Unknown / Credit / Tabular. [paper](https://doi.org/10.1109/ICSSIT69151.2026.11656417)
- Tabular diffusion counterfactual explanations, Frontiers in Artificial Intelligence 2026. Global / Credit / Tabular. [paper](https://doi.org/10.3389/frai.2026.1743495)
- Measuring Privacy Risks and Tradeoffs in Financial Synthetic Data Generation, arXiv 2026. Multi / Finance / Tabular. [paper](https://arxiv.org/abs/2602.09288)

## Structured Financial Objects

Correlation matrices, volatility surfaces, yield curves, and derivative paths:

- Deep Generative Modeling for Financial Time Series with Application in VaR: A Comparative Review, arXiv 2024. US / Interest rate / Yield curve. [paper](https://arxiv.org/abs/2401.10370)
- Denoising Diffusion Probabilistic Model for Realistic Financial Correlation Matrices, ICAIF 2024. US / Stock / Correlation matrix. [paper](https://doi.org/10.1145/3677052.3698640) [code](https://github.com/szymkubiak/DDPM-for-Correlation-Matrices)
- Generating Solution Paths of Markovian Stochastic Differential Equations using Diffusion Models, arXiv 2025. US / Stock / Price series. [paper](https://arxiv.org/abs/2509.08731)
- Forecasting Implied Volatility Surface with Generative Diffusion Models, arXiv 2025. US / Option / IV surface. [paper](https://arxiv.org/abs/2511.07571) [code](https://github.com/Austinjinc/diffusion-paper-code)
- A Novel Monte Carlo Option Pricing Method Based on Diffusion Models, CCIS 2025. CN, US / Option / Price paths. [paper](https://doi.org/10.1007/978-981-96-9949-0_42)
- Proof-Carrying No-Arbitrage Surfaces: Constructive PCA-Smolyak Meets Chain-Consistent Diffusion with c-EMOT Certificates, arXiv 2025. Synthetic / Option / IV surface. [paper](https://arxiv.org/abs/2511.09175)
- Latent Flow Matching for Arbitrage-Aware Implied Volatility Surface Generation, ICAIF 2026. US / Option / IV surface. [paper](https://arxiv.org/abs/2608.00616) [code](https://github.com/DusBaja/ivs-generative-benchmark)
- Arbitrage-Aware Probabilistic Multi-Step Forecasting of Implied Volatility Surfaces: Joint Generation of Surface-Return Trajectories Using Latent Diffusion, ICAIF 2026. US / Option / IV surface. [paper](https://arxiv.org/abs/2608.22478) [code](https://github.com/DomBBB/implied-volatility-trajectories)
- Generating the Term Structure of Interest Rates with Diffusion Models, Expert Systems with Applications 2026. JP / Interest rate / Yield curve. [paper](https://doi.org/10.1016/j.eswa.2026.132895)
- Diffusion models for dynamic volatility surface generation and data-driven hedging, ICAIF 2026. US / Option / IV surface. [paper](https://arxiv.org/abs/2609.13402) [code](https://github.com/yinbinhan/volatility-surface-simulation)
- Decoupled Probabilistic Forecasting and Arbitrage-Aware Refinement of Implied Volatility Surfaces, arXiv 2026. CN / Option / IV surface. [paper](https://arxiv.org/abs/2607.29220)
- CorrFlow: Exact and Permutation-Equivariant Flow Matching on the Correlation Elliptope, NeurIPS 2026 Workshop. Multi / Stock / Correlation matrix. [paper](https://arxiv.org/abs/2610.13606) [code](https://github.com/gautiermarti/CorrFlow)
- ART-Diff: Arbitrage-Consistent, Regime-Aware and Tail-Calibrated Diffusion for Implied Volatility Surfaces, CCIS 2026. Multi / Option / IV surface. [paper](https://doi.org/10.1007/978-981-92-7298-3_30)
- Generative Diffusion Model for Risk-Neutral Derivative Pricing, arXiv 2026. Global / Stock / Return series. [paper](https://arxiv.org/abs/2603.20582)
- Observation-Anchored Arbitrage Repair for Sparse Implied Volatility Surface Completion, IEEE CIFEr 2026. US / Option / IV surface. [paper](https://doi.org/10.1109/CIFEr67845.2026.11692406)
- Universal Diffusion Models for Implied Volatility Surfaces: Learning Shared Dynamics Across Stocks, arXiv 2026. US / Option / IV surface. [paper](https://arxiv.org/abs/2609.22893) [code](https://github.com/mzyang-code/Universal-Diffusion-for-IVS)
- TF-CoDiT: Conditional Time Series Synthesis with Diffusion Transformers for Treasury Futures, arXiv 2026. CN / Treasury Future / Price series. [paper](https://arxiv.org/abs/2601.11880)
- Conditional Deep Lévy Models for Exotic Derivatives: History-Aware Path Generation and P-Q Payoff Diagnostics, ICAIF 2026. CN, US / Index / Price paths. [paper](https://arxiv.org/abs/2509.13374)
- Conditional Deep Lévy Models for Exotic Derivatives: History-Aware Path Generation and P-Q Payoff Diagnostics, ICAIF 2026. Multi / Index / Price paths. [paper](https://arxiv.org/abs/2509.13374)

## Related Finance Generators

Related finance papers using non-diffusion generators or general-purpose methods:

- Fiaingen: A Financial Time Series Generative Method Matching Real-World Data Quality, arXiv 2025. Multi / Stock / Price series. [paper](https://arxiv.org/abs/2510.01169)
- ByteGen: A Tokenizer-Free Generative Model for Orderbook Events in Byte Space, arXiv 2025. US / Bitcoin Future / LOB orderflow. [paper](https://arxiv.org/abs/2508.02247)
- Boosting Predictive Performance on Tabular Data through Data Augmentation with Latent-Space Flow-Based Diffusion, arXiv 2025. Multi / Credit, Customer / Tabular. [paper](https://arxiv.org/abs/2511.16571)

## Related Foundations and Backbones

Diffusion and score-based modeling:

- Deep Unsupervised Learning using Nonequilibrium Thermodynamics, ICML 2015. [paper](https://arxiv.org/abs/1503.03585) [code](https://github.com/Sohl-Dickstein/Diffusion-Probabilistic-Models)
- Generative Modeling by Estimating Gradients of the Data Distribution, NeurIPS 2019. [paper](https://arxiv.org/abs/1907.05600) [code](https://github.com/ermongroup/ncsn)
- Denoising Diffusion Probabilistic Models, NeurIPS 2020. [paper](https://arxiv.org/abs/2006.11239) [code](https://github.com/hojonathanho/diffusion)
- Diffusion Models Beat GANs on Image Synthesis, NeurIPS 2021. [paper](https://arxiv.org/abs/2105.05233) [code](https://github.com/openai/guided-diffusion)
- Classifier-Free Diffusion Guidance, NeurIPS 2021 Workshop on Deep Generative Models and Downstream Applications. [paper](https://arxiv.org/abs/2207.12598)
- Improved Denoising Diffusion Probabilistic Models, ICML 2021. [paper](https://arxiv.org/abs/2102.09672) [code](https://github.com/openai/improved-diffusion)
- Denoising Diffusion Implicit Models, ICLR 2021. [paper](https://arxiv.org/abs/2010.02502) [code](https://github.com/ermongroup/ddim)
- Score-Based Generative Modeling through Stochastic Differential Equations, ICLR 2021. [paper](https://arxiv.org/abs/2011.13456) [code](https://github.com/yang-song/score_sde)
- Elucidating the Design Space of Diffusion-Based Generative Models, NeurIPS 2022. [paper](https://arxiv.org/abs/2206.00364) [code](https://github.com/NVlabs/edm)
- Consistency Models, ICML 2023. [paper](https://arxiv.org/abs/2303.01469) [code](https://github.com/openai/consistency_models)

Flow matching, rectified flow, and stochastic interpolants:

- Flow Straight and Fast: Learning to Generate and Transfer Data with Rectified Flow, ICLR 2023. [paper](https://arxiv.org/abs/2209.03003) [code](https://github.com/gnobitab/RectifiedFlow)
- Probabilistic Forecasting with Stochastic Interpolants and Follmer Processes, ICML 2024. [paper](https://arxiv.org/abs/2403.13724) [code](https://github.com/interpolants/forecasting)
- Recurrent Interpolants for Probabilistic Time Series Prediction, NeurIPS 2024 Workshop on Table Representation Learning. [paper](https://arxiv.org/abs/2409.11684)
- FlowTS: Time Series Generation via Rectified Flow, arXiv 2024. [paper](https://arxiv.org/abs/2411.07506) [code](https://github.com/UNITES-Lab/FlowTS)
- Stochastic Interpolants: A Unifying Framework for Flows and Diffusions, JMLR 2025. [paper](https://arxiv.org/abs/2303.08797) [journal](https://jmlr.org/beta/papers/v26/23-1605.html) [code](https://github.com/malbergo/stochastic-interpolants)
- RecTable: Fast Modeling Tabular Data with Rectified Flow, arXiv 2025. [paper](https://arxiv.org/abs/2503.20731) [code](https://github.com/fmp453/rectable)
- TimeFlow: Towards Stochastic-Aware and Efficient Time Series Generation via Flow Matching Modeling, arXiv 2025. [paper](https://arxiv.org/abs/2511.07968) [code](https://github.com/PanJingHe/TimeFlow)

Time-series and tabular backbones:

- Autoregressive Denoising Diffusion Models for Multivariate Probabilistic Time Series Forecasting, ICML 2021. [paper](https://arxiv.org/abs/2101.12072) [code](https://github.com/zalandoresearch/pytorch-ts)
- CSDI: Conditional Score-based Diffusion Models for Probabilistic Time Series Imputation, NeurIPS 2021. [paper](https://arxiv.org/abs/2107.03502) [code](https://github.com/ermongroup/CSDI)
- Diffusion-based Time Series Imputation and Forecasting with Structured State Space Models, TMLR 2022. [paper](https://arxiv.org/abs/2208.09399) [code](https://github.com/AI4HealthUOL/SSSD)
- Predict, Refine, Synthesize: Self-Guiding Diffusion Models for Probabilistic Time Series Forecasting, NeurIPS 2023. [paper](https://arxiv.org/abs/2307.11494) [code](https://github.com/amazon-science/unconditional-time-series-diffusion)
- TabDDPM: Modelling Tabular Data with Diffusion Models, ICML 2023. [paper](https://arxiv.org/abs/2209.15421) [code](https://github.com/yandex-research/tab-ddpm)
- Diffusion-TS: Interpretable Diffusion for General Time Series Generation, ICLR 2024. [paper](https://arxiv.org/abs/2403.01742) [code](https://github.com/Y-debug-sys/Diffusion-TS)
- Mixed-Type Tabular Data Synthesis with Score-based Diffusion in Latent Space, ICLR 2024. [paper](https://arxiv.org/abs/2310.09656) [code](https://github.com/amazon-science/tabsyn)
- DS-Diffusion: Data Style-Guided Diffusion Model for Time-Series Generation, arXiv 2025. [paper](https://arxiv.org/abs/2509.18584)

Decision-making and control:

- Planning with Diffusion for Flexible Behavior Synthesis, ICML 2022. [paper](https://arxiv.org/abs/2205.09991) [code](https://github.com/jannerm/diffuser)
- Is Conditional Generative Modeling all you need for Decision-Making?, ICLR 2023. [paper](https://arxiv.org/abs/2211.15657) [code](https://github.com/anuragajay/decision-diffuser/tree/main/code)
- Diffusion Models for Reinforcement Learning: A Survey, arXiv 2023. [paper](https://arxiv.org/abs/2311.01223) [code](https://github.com/apexrl/Diff4RLSurvey)
- An Optimal Control Perspective on Diffusion-Based Generative Modeling, TMLR 2024. [paper](https://arxiv.org/abs/2211.01364) [code](https://github.com/juliusberner/sde_sampler)


## Contributing

Please open an issue or pull request if a paper is missing, miscategorized, or no longer current.

Preferred entry format:

```markdown
- Paper Title, Venue Year. Region / Asset / Data. [paper](https://...) [code](https://...) - optional short note.
```
