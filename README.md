# LLM re-ranking for fair recommendation

Code sample from my master's thesis, *LLM-Driven Fairness-Aware Recommender System* (Tampere University, 2026): https://urn.fi/URN:NBN:fi:tuni-202606057010

A base recommender (VAECF) gives 50 candidate items per user. A local language model then picks ten of them under one of eight fairness settings: no fairness goal (N), consumer (C), item (I), provider (P), and the combinations CI, CP, IP and CIP.

## Files

- `llm_reranking.ipynb`: prepares the inputs, builds the prompts and runs the eight settings. This is the version for Gemma, one of the two models in the thesis. The other is Qwen 3.5 9B. Run outputs are removed.
- `results_gemma.csv`: the evaluation results for Gemma that the thesis reports.

## What is mine and what is not

The thesis extends CIPFRS by Shafiloo et al. (https://doi.org/10.1016/j.is.2025.102643), whose code is based on CPFair by Naghiaei, Rahmani and Deldjoo. This repository has only the part I added. The baseline code and the evaluation script, which uses their metric functions, are not included, so the notebook does not run on its own. The item and provider fairness scores follow the definitions in CIPFRS.

I designed the experiments and used Claude, an AI assistant, to help write the code.

## A known limitation

In the consumer setting (C), the prompt gives each user a group label and also a different strategy for each group. The thesis results therefore cannot show which of the two widened the accuracy gap between the groups.

Md Abdulla Al Masum
