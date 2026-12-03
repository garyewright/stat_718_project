# stat_718_project
This project looks at the DINA model in the class of cognitive diagnosis models and implements a discrete normalizing flow on the prior to assess profile accuracy as well as attribute dependency detection.

# Overview
Estimation methods in cognitive diagnosis models (CDMs) are critical to assessing individuals latent attributes given their item responses. In the context of variational inference, methods have been introduced that rely on distributional assumptions which open those methods up to model misspecification. This study attempts to introduce a method more robust to model misspecification by introducing discrete normalizing flows in parameter estimation. A simulation study is conducted which assesses models with three different prior constructions: a fixed prior, learned prior, and learned prior with discrete normalizing flow. These methods are analyzed on a synthetic dataset where a subset of the latent attributes follow a dependent structure. Profile accuracy and the empirical conditional probabilities are calculated during model evaluation. 

# Setup
This project contains Python code that should be runnable without any data imports. The only prerequisite would be ensuring that you have the proper packages installed in your active Python environment. The list of packages is at the very top of the code.

# Structure
There exists only one file of code, but this existed as cells in a Jupyter notebook. This is a description of those cells.

1) Import packages and set seeds. Set number of items, individuals, and attributes. Generate synthetic data according to the attribute dependency structure. Both the true individual profiles and their item responses are generated.

2) Create functions to assist with various calculations. This includes: calculating the DINA log-likelihood, prior on the latent classes (profiles), the exact posterior, calculation for the ELBO, and calculating the logits for the prior (used for the learned priors).

3) Train first model when the prior is fixed.

4) Train second model when the prior is learned via ADAM.

5) Create functions to assist with building the discrete flow. This includes: calculating the base probabilities using set logits, a function for the straight-through estimator, a function which sets the hard rule and pushes that forward into the flow, and finally a function to calculate the shift probabilities

6) Train third model when the prior is learned via ADAM and the discrete flow design is implemented.

7) The remaining all generates plots including: the shift probabilities for model 3, ELBO and profile accuracy for all 3 models, profile distribution for all 3 models, and marginal/conditional probability estimates for all 3 models.
