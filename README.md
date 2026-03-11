# 📈 A Benchmark for Evaluating Financial Investment Decisions in Large Language Models

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

This repository contains the code, datasets, and documentation for our paper:

> **"A Benchmark for Evaluating Financial Investment Decisions in Large Language Models"**  
> DeHeng Su, Chi-Fong Wong  
> Faculty of Data Science, City University of Macau

We present a standardized benchmark to evaluate the stock investment decision-making capabilities of large language models (LLMs) using real-world financial data.

## 🔍 Overview

Despite remarkable advances in natural language processing, LLMs still struggle with complex, high-stakes tasks like **short-term stock prediction**. To systematically assess their performance, we constructed:

- **5 datasets**, each with **500 binary investment questions**
- Based on **real historical stock prices** (2020–2024) of **20 S&P 500 companies**
- Four holding periods: **7, 15, 30, and 60 trading days**
- Evaluated **5 mainstream China-based LLMs**:  
  `DeepSeek-V3.2`, `Qwen3-Max`, `Moonshot-v1-128K`, `Kimi-K2-0905`, `Mimo-v2-Flash`

Our results show that **all models perform near random guessing (≈50% accuracy)**, highlighting the limitations of current LLMs in financial forecasting.
## 📚 Citation
If you use this benchmark or dataset in your research, please cite our work:
  @article{su2026benchmark,
  title={A Benchmark for Evaluating Financial Investment Decisions in Large Language Models},
  author={Su, DeHeng and Wong, Chi-Fong},
  journal={arXiv preprint arXiv:XXXX.XXXXX},
  year={2026}
}
## 🙏 Acknowledgements
- Stock price data sourced from public financial APIs (e.g., Yahoo Finance)
- Inspired by benchmarks: FinEval, FinDABench, CFinBench
- Special thanks to the open-source LLM community
> Disclaimer: This benchmark is for academic research only. Do not use model outputs for real-world investment decisions.
