<details>
<summary>🇬🇧 English Version (click to expand)</summary>

# Wine Quality Classification Project - EBAC

## 🎯 Objective
This project is part of EBAC's Data Science course and aims to predict the sensory quality score of wines (variable `quality`) based on their physicochemical characteristics, using Machine Learning techniques and the Random Forest algorithm for multiclass classification.

## 🛠️ Technologies Used
- Python 3.9+  
- Pandas, NumPy  
- Scikit-learn  
- Imbalanced-learn (SMOTE)  
- Matplotlib, Seaborn  

## 📊 Methodology
1. **Data Exploration:** Analysis of data types, missing values, and descriptive analysis of the distribution and imbalance of the target variable.  
2. **Feature Selection:** Identification of variables with strong correlation (positive or negative) and creation of a subset focused on the most relevant attributes for the model (`alcohol`, `volatile acidity`, `sulphates`, `citric acid`, `total sulfur dioxide`, `density`).  
3. **Class Imbalance Handling:** Application of **SMOTE** (Synthetic Minority Over-sampling Technique) to balance classes in the training set, improving the representation of rare wines in the model.  
4. **Modeling:** Implementation and training of the **Random Forest** multiclass classifier.  
5. **Hyperparameter Optimization:** Fine-tuning of the model using **RandomizedSearchCV** to find the best structural parameters for the trees.  
6. **Validation and Results:** Detailed comparison between versions with and without SMOTE, evaluating Accuracy, Recall, Precision, and F1-Score per class through confusion matrices.  

## 📈 Results and Conclusion
- **Baseline Model (Without SMOTE):** Achieved an accuracy of 0.66 but showed strong bias toward majority classes (5 and 6), completely ignoring rare classes (3, 4, and 8).  
- **Optimized Model (With SMOTE):** Although overall accuracy was slightly lower (0.61), it demonstrated a fundamental balance gain by predicting minority classes (e.g., class 4 achieved Recall of 0.30, and class 7 reached Recall of 0.60), reducing bias and generating a more robust model for real-world scenarios.  

---
*Project developed as part of EBAC's Data Science course.*
</details>

---

# Projeto de Classificação de Qualidade de Vinhos - EBAC

## 🎯 Objetivo
Este projeto faz parte do curso de Data Science da EBAC e tem como objetivo prever a pontuação sensorial de qualidade de vinhos (variável `quality`) com base em suas características físico-químicas utilizando técnicas de Machine Learning e o algoritmo Random Forest para classificação multiclasse .

## 🛠️ Tecnologias Utilizadas
- Python 3.9+ 
- Pandas, NumPy 
- Scikit-learn 
- Imbalanced-learn (SMOTE) 
- Matplotlib, Seaborn 

## 📊 Metodologia
1. **Exploração dos dados**: Análise de tipos de dados, verificação de dados ausentes e análise descritiva da distribuição e desbalanceamento da variável target .
2. **Feature Selection**: Identificação de variáveis com correlação forte (positiva ou negativa) e criação de um subset focado nos atributos mais relevantes para o modelo (`alcohol`, `volatile acidity`, `sulphates`, `citric acid`, `total sulfur dioxide`, `density`) .
3. **Tratamento de Desbalanceamento**: Aplicação da técnica **SMOTE** (Synthetic Minority Over-sampling Technique) para balancear as classes no conjunto de treino, melhorando a representação de vinhos raros no modelo .
4. **Modelagem**: Implementação e treinamento do classificador multiclasse **Random Forest** .
5. **Otimização de Hiperparâmetros**: Ajuste fino do modelo utilizando **RandomizedSearchCV** em busca dos melhores parâmetros estruturais das árvores .
6. **Validação e Resultados**: Comparação detalhada entre as versões com e sem SMOTE, avaliando Acurácia, Recall, Precisão e F1-Score por classe por meio de matrizes de confusão .

## 📈 Resultados e Conclusão
- **Modelo Baseline (Sem SMOTE)**: Obteve acurácia de 0.66, mas apresentou forte viés para as classes majoritárias (5 e 6), ignorando e errando completamente as classes raras (3, 4 e 8) .
- **Modelo Otimizado (Com SMOTE)**: Embora tenha apresentado uma acurácia global ligeiramente menor (0.61), demonstrou um ganho de equilíbrio fundamental ao prever classes minoritárias (como a classe 4, que passou a ter Recall de 0.30, e a classe 7, que alcançou Recall de 0.60), reduzindo o viés e gerando um modelo mais robusto para cenários reais .
