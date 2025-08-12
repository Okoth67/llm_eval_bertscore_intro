# Intro to LLM Evaluation – BERTScore Practice

This repository contains my practice notebook for learning **LLM evaluation metrics**, specifically **BERTScore**, based on the paper:

> **BERTScore: Evaluating Text Generation with BERT**  
> Tianyi Zhang, Varsha Kishore, Felix Wu, Kilian Q. Weinberger, Yoav Artzi  
> [https://arxiv.org/abs/1904.09675](https://arxiv.org/abs/1904.09675)

## About This Work
This is **not a project**, but part of my personal learning journey into **LLM evaluation methods**.  
In this notebook, I:
- Load a locally fine-tuned LLM.
- Generate answers to a small set of reference questions.
- Evaluate the model outputs using **BERTScore** to measure semantic similarity between predictions and references.

## Why BERTScore?
Unlike traditional metrics like BLEU or ROUGE that focus on n-gram overlap, **BERTScore** uses contextual embeddings from a pre-trained BERT model to better capture semantic similarity, making it more suitable for evaluating natural language generation.

