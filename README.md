# Ticket Classification using GRU and LSTM

This project applies Natural Language Processing (NLP) and deep learning
techniques to automatically classify IT helpdesk tickets using Long Short-Term
Memory (LSTM) and Gated Recurrent Unit (GRU) models.

This work is part of my research presented at WCAIAA2025 and published in
Springer's Lecture Notes in Networks and Systems.

## Publication

**Title:** Enhanced Ticket Classification using NLP and Deep Learning for IT Helpdesk Support Systems

- **Published in:** Springer, Lecture Notes in Networks and Systems
- **Conference:** The 6th World Conference on Artificial Intelligence: Advances and Applications (WCAIAA 2025)
- **Date:** 17–18 May 2025
- **Advisor:** Dr. Saranya Selvarangan
- **DOI:** https://doi.org/10.1007/978-3-032-13806-4_14

## Models

- Long Short-Term Memory (LSTM)
- Gated Recurrent Unit (GRU)

## Dataset

The project uses the Automatic Ticket Classification dataset from Kaggle.

## Methodology

The ticket descriptions are preprocessed and transformed into a format
suitable for deep learning classification. LSTM and GRU models are then
trained and evaluated to compare their classification performance.

**Research workflow:**

Data Loading → Data Preparation → Modelling → Model Evaluation

## Results

The models are evaluated using ROC-AUC, accuracy, precision, recall, and
F1-score.
### Published Results
The original experiment reported the following test accuracy:
|                 Model            | Test Accuracy |
|----------------------------------|---------------|
| **LSTM (Tuned Hyperparameters)** | **93.27%**    |
| LSTM                             |     92.77%    |
| GRU (Tuned Hyperparameters)      |     92.90%    |
| GRU                              |     93.02%    |

The tuned LSTM model achieved the highest test accuracy of **93.27%**.
These results correspond to the experimental environment used at the time of publication.


## Technologies

* Python 3.12.7
* Jupyter Notebook
* TensorFlow 2.18.0
* Keras 3.9.0
* SciKeras 0.13.0
* scikit-learn 1.5.1
* NumPy 1.26.4
* Pandas
* Natural Language Processing (NLP)
* Deep Learning
* LSTM (Long Short-Term Memory)
* GRU (Gated Recurrent Unit)
* GridSearchCV for Hyperparameter Tuning

## Author
Orapin Pakkarapanit and Dr.Saranya Selvarangan

