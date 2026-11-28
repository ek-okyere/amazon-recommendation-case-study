# Amazon Product Recommendation System

An academic machine learning case study exploring product recommendations from historical customer ratings in an e-commerce setting.

## Business objective

Online retailers need to help customers discover relevant products within large catalogues. This project explored how historical product ratings could support product discovery and personalised recommendations.

## Analytical approach

I explored three recommendation approaches using Python:

| Approach | Purpose |
| --- | --- |
| Popularity-based recommendations | Rank products using historical average ratings and rating frequency. |
| User-user collaborative filtering | Estimate preferences using ratings from users with similar behaviour. |
| Matrix factorisation (SVD) | Estimate ratings using latent user and product factors. |

The analysis involved exploratory data analysis, assessment of rating distributions and interaction frequency, user and product filtering, and the development of baseline and tuned recommendation models. I also explored rating prediction and top-k recommendation generation.

```mermaid
flowchart TD
    A[Historical product ratings] --> B[Exploratory data analysis]
    B --> C[Data preparation]
    C --> D[Popularity-based ranking]
    C --> E[User-user collaborative filtering]
    C --> F[SVD matrix factorisation]
    E --> G[Hyperparameter tuning]
    F --> G
    G --> H[Rating and ranking evaluation]
    D --> I[Business interpretation]
    H --> I
```

## Evaluation approach

The coursework explored root mean squared error (RMSE) for rating prediction and precision, recall, and F1-score at k for recommendation relevance. These metrics address different aspects of model performance: rating prediction error and the relevance of recommended products.

## Business considerations and limitations

Popularity-based ranking provides a useful starting point when individual preferences are unavailable. Collaborative filtering and matrix factorisation can support personalisation when sufficient historical interactions exist.

Sparse interactions and new users or products can limit recommendation quality. A reliable evaluation requires an adequately sized dataset, training-only hyperparameter tuning, and a separate test set. The original evaluation requires further validation before quantitative findings can be reported. Item-item collaborative filtering is a possible extension, not a completed result of this case study.

## Tools and techniques

- Python and Jupyter Notebook
- pandas and NumPy
- Matplotlib and seaborn
- Surprise (KNNBasic and SVD)
- Exploratory data analysis
- Collaborative filtering and matrix factorisation
- Grid search and recommendation evaluation

## Academic acknowledgement and scope

This project was undertaken as part of the Data Science and Machine Learning: Making Data-Driven Decisions programme by MIT IDSS, in collaboration with Great Learning. It is an academic case study, not a commercial engagement with Amazon or a deployed recommendation service.

This repository contains an independently written summary of the analytical approach. Original course materials, datasets, notebooks, source code, identifiers, assessment content, and dataset-derived results are not included.

[View my Great Learning e-portfolio](https://eportfolio.mygreatlearning.com/emmanuel-kwame-okyere)
