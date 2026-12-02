# Sessão 1 - Exercício

Para cada enunciado, escreva **sem consultar** o material:

1. O estimador, com os parâmetros
2. O esquema de validação
3. O `scoring`, ou a métrica, e se precisa inverter o sinal
4. A ambiguidade, se houver, e como você resolveria

Escreva as respostas embaixo de cada item e só depois abra `01_gabarito.md`.

---

**E1.** Treine uma Regressão Lasso (fator de regularização 0,5) com validação cruzada sequencial de 4 folds. Qual é o RMSE médio nas partições de treino e validação?

**E2.** Treine uma Regressão Logística sem regularização e utilize holdout 70/30 sem embaralhar. Qual é o F1 na amostra de validação?

**E3.** Treine uma Random Forest (200 árvores, critério Gini, profundidade máxima 5, semente 42) com validação cruzada estratificada de 5 folds, embaralhando com semente 42. Qual é a AUC média de validação?

**E4.** Treine um KNN para regressão (7 vizinhos, ponderados pela distância) com validação cruzada sequencial de 5 folds. Qual é o MAE médio nas partições de treino e validação?

**E5.** Treine uma SVM para classificação (kernel RBF, fator de regularização 10, gamma 0,1) com holdout 80/20 sem embaralhar. Qual é a AUC na validação?

**E6.** Execute o agrupamento hierárquico com ligação completa e distância Manhattan. Qual é o número de grupos, entre 2 e 8, de acordo com o coeficiente Silhueta?

**E7.** Treine uma Regressão Ridge (fator de regularização 2) com validação cruzada sequencial de 5 folds. Qual é a média da soma dos quadrados dos erros nas partições de treino e validação?

**E8.** Treine um Elastic Net (fator de regularização 0,1 e parâmetro de mistura 0,7). Quanto da penalidade é L1 e quanto é L2? Como você escreveria isso em R, com `glmnet`?
