# Sequential Sentence Classification in Medical Abstracts

## Project Overview  
This project focuses on **classifying sentences in medical research abstracts** into functional roles such as **Objective, Methodology, Results, and Conclusions**.  
The goal is to enhance **researcher readability** by automatically segmenting abstracts into structured components.  

The task is framed as a **supervised multi-class text classification problem**, leveraging different embedding techniques and deep learning models.  

---

## Dataset  
- Research paper abstracts with sentence-level labels.  
- Each sentence is categorized into one of the functional roles:  
  - **BACKGROUND**  
  - **OBJECTIVE**  
  - **METHODS**  
  - **RESULTS**  
  - **CONCLUSIONS**  

---

## Techniques & Models  

The project explores multiple embedding strategies for sentence classification:

1. **Baseline Model** – TF-IDF + Multinomial Naive Bayes  
2. **Conv1D Model** – Token Embedding + CNN  
3. **Hybrid Embedding Model** – Token Embedding + Character Embedding  
4. **Positional Embedding Model** – Token Embedding + Character Embedding + Positional Embedding  
5. **Universal Sentence Encoder (USE) Model** – Token Embedding via USE + Character Embedding + Positional Embedding  
6. **Final Model (Best Performance)** – Token Embedding (via USE) + Character Embedding + Positional Embedding + Line Relation Features  

---

## Results  

| Model | Accuracy | F1 Score |
|-------|----------|----------|
| Baseline (TF-IDF + NB) | 72% | 0.69 |
| Final Model (USE + Char + Positional + Line Relation) | **89%** | **0.88** |

✅ The final hybrid embedding model outperformed the baseline significantly.  

---

## Tech Stack  

- **Languages:** Python  
- **Libraries:** TensorFlow/Keras, Scikit-learn, NumPy, Pandas, Matplotlib, Seaborn  
- **Embedding Techniques:** Token, Character, Positional, Universal Sentence Encoder (USE)  

---

## How to Run  

1. Clone the repository:  
   ```bash
   git clone https://github.com/ramukumar7827/NLP_project.git
   cd NLP_project
