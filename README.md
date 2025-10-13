# Extending NGU to Multi-Agent RL: A Preliminary Study

This repository contains the implementations, experiments, and analyses used in the paper about extending the **Never Give Up (NGU)** algorithm to multi-agent environments.

---

## Repository Structure

- **BasicDQN/**  
  DQN implementation on which all subsequent experiments were built.

- **Analisis/**  
  Scripts and notebooks that verify the correctness of the DQN implementation.

- **Experiments/**  
  Preliminary research with **MultiDQN** in different environments prior to extending NGU.

- **NGU/**  
  Full implementation of **Never Give Up (NGU)** for single-agent environments.

- **NGUMultiAgent/**  
  Extension of NGU to multiple agents.  
  - `NGUMulti.py`: main implementation of Multi-NGU.  
  - `save_runs_simple_tag_multi_dqn_shared_buffer.ipynb`: baseline experiments with Multi-DQN using a shared buffer.  
  - `save_runs_simple_tag_multi_dqn.ipynb`: baseline experiments with Multi-DQN without a shared buffer.  
  - `save_runs_simple_tag_shared_buffer.ipynb`: Multi-NGU experiments with a shared buffer (can be disabled in the respective cell).  
  - `save_runs_simple_tag_shared_buffer_heterogenous_beta.ipynb`: experiments with the **heterogeneous β** variant.

- **NGUMultiNovelty/**  
  Extension of NGU with **novelty sharing**.  
  - `NGUMulti.py`: main implementation of Multi-NGU with shared novelty.  
  - `contrastive.py`: module for training state embeddings via contrastive learning.  
  - `cosine_registry.py`: utilities for computing and logging cosine-based similarities.  
  - `save_runs_simple_tag_shared_buffer.ipynb`: shared-novelty experiments with a shared buffer (can be disabled in the respective cell).

- **Paper Results/**  
  Contains experimental results in `.csv` format and the script used to generate the figures presented in the paper.