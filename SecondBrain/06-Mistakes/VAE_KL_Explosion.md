---
tags: [mistake, ai]
---
# Mistake: KL Divergence Explosion

### Goal
Train a VAE with a balanced reconstruction and regularization loss.

### Problem
The KL divergence term dominated the loss function early in training, causing collapse.

### Fix
Implemented KL annealing, gradually increasing the beta weight during the first 10 epochs.

Links: [[VAE_Posterior_Collapse]], [[Dashboard]]
