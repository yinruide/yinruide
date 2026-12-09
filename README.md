# Hi, I'm Ruide 👋

NYU Courant · CDS '27 — B.A. in Data Science and Mathematics, Minor in Media, Culture, and Communication

I'm interested in making learned decision-making more reliable by explicitly modeling the structure decisions depend on: the scene layout of a road work zone, the future risk of candidate trajectories, and how trustworthy a verifier's feedback is. My research spans reinforcement-learning motion planning for autonomous driving and verifier feedback in LLM self-correction.

## Research

**When Do Explicit Verifier Verdicts Help LLM Agents? Evidence Quality and Repair in Self-Correction**  
*First author · Independent research, advised by Prof. Chen Wang · Manuscript in preparation*  
[Paper](https://github.com/yinruide/explicit-verifier-verdicts/blob/main/paper/explicit_verifier_verdicts.pdf) · [Code](https://github.com/yinruide/explicit-verifier-verdicts) · [Data](https://github.com/yinruide/explicit-verifier-verdicts/releases/tag/v1.0)  
A controlled study of how the presentation of verifier feedback changes LLM agents' accept/rewrite decisions when the evidence is imperfect. In mathematical reasoning, explicit verdicts reduced false accepts by 6.7 points without increasing false rejects; in text detoxification, verifier feedback cut terminal failure from 70% to 47%.

**WZ-Plan: A Roadway Work-Zone Testbed for Autonomous Vehicle Motion Planning via Reinforcement Learning**  
*Co-first author · BiLab at NYU's C2SMART Center · Manuscript in preparation*  
[Project page](https://shuo9898-zs.github.io/wz-plan/)  
A CARLA–SUMO co-simulation testbed for closed-loop RL motion planning across six work-zone scenarios. Co-designed the work-zone-aware structured scene representation and built a modality-specific scene encoder with masked cross-attention; a single PPO policy reaches 96.67% / 93.33% test success in normal / high-traffic work zones.

**Risk in the Loop: Learning Risk Fields for Iterative Trajectory Planning for Autonomous Driving**  
*Co-author · BiLab at NYU's C2SMART Center · Under review at IEEE IV 2027*  
Reproduced PlanTF and PLUTO as nuPlan planning baselines and identified mode selection as a key bottleneck in PlanTF: selected trajectories had over three times the FDE of the best candidates.

## Professional Experience

- **Data Scientist Intern @ ByteDance** · Beijing · Summer 2026  
  AI-feature analytics for merchant products: LightGBM + SHAP on LLM-derived title features, counterfactual analysis of VLM-extracted image factors, and a KOL brand-selection classifier (+21% F1 over baseline).
- **Business Intelligence Intern @ Shopee** · Guangzhou · Summer 2025  
  Lead-time forecasting with survival analysis (CoxPH, DeepHit), 32% MAE reduction; production ETL pipeline cutting data latency from ~2.5 h to ~20 min.

## Skills & Tools

**Languages:** Python, SQL, Java  
**ML & RL:** PyTorch, scikit-learn, Hugging Face, Stable-Baselines3, Gymnasium, LangGraph  
**Methods:** Reinforcement Learning (PPO), Imitation Learning, LoRA Fine-tuning, Survival Analysis, Causal Inference, SHAP, A/B Testing  
**Data & Tools:** NumPy, pandas, Hive, nuPlan, Git, LaTeX, Streamlit, Power BI, Tableau

## Projects

| Project | Description |
|---------|-------------|
| [DetoxiGuard](https://github.com/yinruide/DetoxiGuard) | Agentic LLM guardrail (LangGraph) that detects toxic content and iteratively rewrites flagged outputs<br>Fine-tuned BERT & LLaMA (LoRA, multi-GPU DDP) on 159K samples; recall-optimized ensemble with per-label F2 thresholds, +42% macro-F1 over TF-IDF + LR |
| [Click-Through Rate Prediction](https://github.com/yinruide/Click-Through-Rate-Prediction) | CTR prediction on the 4M-row Avazu dataset, 8.7% LogLoss reduction<br>LightGBM, XGBoost, DeepFM (PyTorch), weighted ensemble, SHAP analysis & calibration (ECE = 0.003) |
| [Credit Card Fraud Detection](https://github.com/yinruide/Credit-Card-Fraud-Detection) | End-to-end fraud detection on 284K imbalanced transactions (~10% AUPRC improvement)<br>Compared LR, RF, XGBoost, LightGBM across resampling strategies; benchmarked Isolation Forest & Autoencoder |
| [Insurance Cost Predictor](https://github.com/yinruide/Insurance-Cost-Predictor) | Streamlit app predicting medical insurance costs with a two-stage routing pipeline<br>MLP, Mixture Density Network from scratch, quantile regression |

## Connect

📫 ry2406@nyu.edu · ruideyin147@gmail.com

🔗 [linkedin.com/in/ruideyin](https://www.linkedin.com/in/ruideyin)
