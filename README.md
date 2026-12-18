# Statistical-Inference-for-Cell-Type-Deconvolution# Statistical Inference for Cell-Type Deconvolution

**Status: Work in Progress**

## Overview

This project investigates the use of statistical inference to recover cell-type proportions from mixed gene expression data, with a particular focus on rare malignant cell populations.

The long-term motivation is to explore the potential of computational deconvolution for cancer detection and residual disease monitoring.

## Dataset

- **GSE176078:** Single-cell RNA sequencing data from human breast tumors.
- 100,064 individual cells from 26 tumor samples.
- Nine major annotated cell types.

## Planned Methodology

- Gene expression preprocessing and exploratory data analysis.
- Reference matrix construction and synthetic bulk expression mixture generation.
- Ordinary least squares (OLS) and constrained least squares.
- Ridge regression and regularization.
- Bootstrap-based uncertainty estimation.
- Bayesian inference and Markov Chain Monte Carlo (MCMC).
- Comparative analysis of estimation accuracy, robustness, and detection limits.

## Research Objective

Evaluate the ability of frequentist and Bayesian statistical methods to recover cellular composition under varying noise levels and malignant cell proportions.

## Current Progress

Currently conducting exploratory data analysis, literature review, and methodological development.

## Tools

Python, NumPy, Pandas, SciPy, Scikit-learn, Matplotlib, PyMC and ArviZ.
