# Sessão 1 - Gabarito

**E1**
- `Lasso(alpha=0.5)`
- `KFold(n_splits=4, shuffle=False)`
- `scoring="neg_root_mean_squared_error"`, `return_train_score=True`, invertendo o sinal
- Sem ambiguidade: em Lasso, o fator de regularização é o `alpha`, direto

**E2**
- `LogisticRegression(C=np.inf)`
- `train_test_split(X, y, test_size=0.3, shuffle=False)`
- `f1_score(y_val, modelo.predict(X_val))`
- Armadilha: no sklearn, `LogisticRegression()` sem argumentos **regulariza** (C=1, L2). "Sem regularização" exige `C=np.inf`

**E3**
- `RandomForestClassifier(n_estimators=200, criterion="gini", max_depth=5, random_state=42)`
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`
- `scoring="roc_auc"`
- Duas sementes diferentes: a do modelo e a da divisão. Faltando qualquer uma, o resultado muda a cada execução

**E4**
- `KNeighborsRegressor(n_neighbors=7, weights="distance")`
- `KFold(n_splits=5, shuffle=False)`
- `scoring="neg_mean_absolute_error"`, `return_train_score=True`, invertendo o sinal
- Pegadinha conceitual: com `weights="distance"`, o MAE de treino sai **zero** (se não houver linhas repetidas), porque cada ponto de treino é o seu próprio vizinho, com distância zero e peso infinito. Isso não é um bug

**E5**
- `SVC(kernel="rbf", C=10, gamma=0.1)`
- `train_test_split(X, y, test_size=0.2, shuffle=False)`
- `roc_auc_score(y_val, modelo.decision_function(X_val))`
- Ambiguidade: "fator de regularização 10" pode ser C=10 ou C=1/10. Se nenhuma alternativa bater, teste C=0.1. Para a AUC, use `decision_function`, porque o `SVC` só tem `predict_proba` com `probability=True`

**E6**
- `AgglomerativeClustering(n_clusters=k, linkage="complete", metric="manhattan")` para k de 2 a 8
- Sem validação: o ajuste é na base inteira
- `silhouette_score(X, rotulos, metric="manhattan")`, escolhendo o k de maior valor
- Ambiguidade: com qual distância calcular a silhueta? O enunciado não diz. A leitura mais coerente é usar a mesma do agrupamento, mas o padrão da função é euclidiana. Se não bater, teste a outra

**E7**
- `Ridge(alpha=2)`
- `KFold(n_splits=5, shuffle=False)`
- Scorer próprio de SSE com `make_scorer(..., greater_is_better=False)`, `return_train_score=True`, invertendo o sinal
- Confirmação: o número de treino tem que sair cerca de 4 vezes o de validação. Se os dois saírem parecidos, você calculou MSE

**E8**
- `ElasticNet(alpha=0.1, l1_ratio=0.7)`: 70% da penalidade é L1 e 30% é L2
- Em R: `glmnet(x, y, alpha = 0.7, lambda = 0.1)`. Os nomes se invertem: no `glmnet`, `alpha` é a mistura e `lambda` é a força
- Detalhe que só importa para quem compara números entre as duas linguagens: as funções objetivo do sklearn e do `glmnet` não são escritas do mesmo jeito. Com dados padronizados ficam muito parecidas, mas não precisam bater na última casa

---

## Depois de corrigir

1. Na aba **Rastreamento** da planilha, anote na linha "Template de prova" os erros que tiveram a mesma causa, por exemplo "C x alpha" ou "esqueci shuffle=False"
2. Marque a sessão de 26/11 como feita na aba **Cronograma**
3. Faça o commit:

```bash
git add bloco1_template_prova
git commit -m "Adiciona sessão 1: tradução de enunciados para sklearn"
git push
```
