# Projeto de Classificação de Qualidade de Vinhos - EBAC

## 🎯 Objetivo
Este projeto faz parte do curso de Data Science da EBAC e tem como objetivo prever a pontuação sensorial de qualidade de vinhos (variável `quality`, variando de 3 a 8) com base em suas características físico-químicas utilizando técnicas de Machine Learning e o algoritmo Random Forest para classificação multiclasse .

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
