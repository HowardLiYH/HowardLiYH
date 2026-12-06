# Yuhao (Howard) Li

**Applied Mathematics · Machine Learning · Sequential Decision-Making**

<picture>
  <source media="(max-width: 600px)" srcset="assets/research-direction-mobile.svg">
  <img src="assets/research-direction.svg" width="100%" alt="Research direction: adaptive world models for efficient and reliable decision-making. Three complementary studies: Learning Allocation in adaptive learning; Financial Risk and Control in decision-aware modeling; and InformationEfficientControl in planning and control.">
</picture>

I am a master's student in **Applied Mathematics and Computational Science at the University of Pennsylvania**, with an undergraduate background in **Mathematics and Economics at Bowdoin College**.

My research direction is **adaptive world models for efficient and reliable decision-making**. I am interested in the information that learned representations and dynamics must preserve to support planning and control under uncertainty and limited computation.

**What should intelligent systems learn, preserve and compute to make reliable decisions over long horizons?**

The three studies below address complementary parts of this question. They provide empirical foundations for my future work on control-oriented world models.

## Selected research

### 01 · [Learning Allocation](https://github.com/HowardLiYH/learning-allocation)

**When does available model capacity become useful, retained capability?**

A completed empirical study of resource-constrained modular continual learning, examining sparse activation, learning allocation, shared computation, reuse and retention.

**Key insight:** stored capacity and actual learning can diverge. In the CLEAR recurrence study, all 48 fine-grained C trajectories updated only two of four modules. The broader investigation found useful effects in some settings, without establishing a reliably superior algorithm.

*MoE · Continual learning · Learning allocation · Retention*

[Project page](https://howardliyh.github.io/learning-allocation/) · [Technical report](https://github.com/HowardLiYH/learning-allocation/blob/main/paper/learning-allocation/output/pdf/learning-allocation-paper.pdf) · [Full tutorial](https://howardliyh.github.io/learning-allocation/tutorial/)

### 02 · [Financial Risk and Control](https://github.com/HowardLiYH/financial-risk-control)

**When does a better prediction lead to a better decision?**

A completed empirical study connecting shared risk forecasts, specialist corrections and contextual routing to portfolio covariance, constrained risk sizing and simulated execution.

**Key insight:** forecast and decision rankings can differ. Learned routing had the lowest marginal forecast point loss in the final comparison, while pooled HAR had the lowest basket forecast and risk-target losses. The incremental decision benefit of learned routing remained statistically inconclusive.

*Financial machine learning · Time series · Constrained optimization · Decision evaluation*

[Project page](https://howardliyh.github.io/financial-risk-control/) · [Technical report](https://github.com/HowardLiYH/financial-risk-control/blob/main/docs/v2/paper_completion/paper.pdf) · [Full tutorial](https://howardliyh.github.io/financial-risk-control/tutorial/)

### 03 · [InformationEfficientControl](https://github.com/HowardLiYH/InformationEfficientControl)

**Does a short-horizon plan preserve the ability to complete the task?**

A focused empirical investigation of latent world models and model-based planning for physical tasks. It examines how candidate selection and executed actions affect task completion under repeated replanning and a specified continuation controller.

**Connection to my research direction:** this project makes the control question explicit—what must a learned model preserve so that predicted progress supports useful future actions? The focused study is complete; the proposed continuation selector's average benefit remains inconclusive.

*World models · Latent dynamics · Model-based planning · Long-horizon control*

[Research package](https://github.com/HowardLiYH/InformationEfficientControl/tree/main/research/FinalStudy) · [Technical report](https://github.com/HowardLiYH/InformationEfficientControl/blob/main/research/FinalStudy/paper.pdf) · [Study guide](https://github.com/HowardLiYH/InformationEfficientControl/blob/main/research/FinalStudy/INTERVIEW_STUDY_GUIDE.md)

## Toward control-oriented world models

Building on these studies, I aim to investigate:

- **Control-relevant representations:** preserve information needed to distinguish useful actions and future task completion.
- **Action-conditioned dynamics:** combine learned models with physical consistency and stable long-horizon prediction.
- **Adaptive computation:** allocate learning, memory and planning effort under explicit resource budgets.
- **Reliable closed-loop decisions:** connect uncertainty estimates to planning, robustness and feedback control.

These are prospective research aims. Potential connections include physical AI, autonomous agents, foundation models and quantitative finance.

I value mathematical clarity, strong baselines, reproducible evidence, and transparent reporting of positive, negative and inconclusive results. The linked reports describe completed investigations; they are not presented here as peer-reviewed publications or deployment-ready systems.

[LinkedIn](https://www.linkedin.com/in/howard-l-a5359b140/) · [X / Twitter](https://twitter.com/howarrd_li)
