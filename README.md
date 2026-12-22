# LLM-Based-Entity-Matching
Entity Resolution using Large Language Models on the Abt-Buy dataset.

## Project Overview

This project focuses on **Product Entity Resolution** using Large Language Models (LLMs).

The goal is to identify products that refer to the same real-world item in two different datasets: Abt and Buy.

The project follows the COMEM approach and is divided into three main steps: Blocking, Comparing, and Selecting.

## Dataset

The project uses the Abt-Buy dataset.

| Dataset | Number of Records |
|---|---:|
| Abt | 1,081 |
| Buy | 1,092 |
| Ground Truth Matching Pairs | 1,097 |

## Methodology

The matching process consists of three main steps.

### 1. Blocking

Blocking reduces the number of possible matches.

Instead of comparing every product from Abt with every product from Buy, the system identifies a smaller set of potential matches.

**Tool:** Sparkly

**Results:**
- Recall@10: 97.17%
- Candidate pairs: 10,920
- Processing time: 1.0674 seconds

### 2. Comparing

In this step, the system compares each Buy product with its potential matches from Abt.

The candidates are ranked, and the five best candidates are kept for the next step.

### 3. Selecting

This step uses a Large Language Model to make the final selection.

The model receives:
- One product from Buy.
- Five potential matching products from Abt.

It then selects the candidate that best matches the original product.

**Model:** Qwen2-7B-Instruct  
**Quantization:** 4-bit

## Evaluation Results

The Selecting step was evaluated using the Ground Truth.

| Metric | Score |
|---|---:|
| Precision | 90.67% |
| Recall | 82.78% |
| F1-score | 86.55% |

These results show the model's ability to identify matching products.

## Technologies Used

- Python
- Pandas
- Sparkly
- Qwen2-7B-Instruct
- Google Colab
- Jupyter Notebook

## Limitations

The current implementation selects only one candidate for each Buy product.

Some products have more than one valid match in the Ground Truth. A prediction is considered correct if it identifies at least one valid match.

## Future Improvements

- Test other Large Language Models.
- Improve candidate ranking.
- Reduce position bias during candidate selection.
- Explore support for multiple matches.

## Reference

This project is based on the following research paper:

**Match, Compare, or Select? An Investigation of Large Language Models for Entity Matching**

**Authors:** Tianshu Wang, Xiaoyang Chen, Hongyu Lin, Xuanang Chen, Xianpei Han, Hao Wang, Zhenyu Zeng, and Le Sun.

The paper investigates how Large Language Models can be used for entity matching through different strategies.

### Dataset Source

This project uses the Abt-Buy dataset, a publicly available benchmark dataset for product entity matching.

Source: [University of Leipzig – Benchmark Datasets for Entity Resolution](https://dbs.uni-leipzig.de/research/projects/benchmark-datasets-for-entity-resolution).

**Language Model:**

Qwen Team. (2024). *Qwen2-7B-Instruct*. Hugging Face.

https://huggingface.co/Qwen/Qwen2-7B-Instruct

@article{qwen2,
  title={Qwen2 Technical Report},
  year={2024}
}

