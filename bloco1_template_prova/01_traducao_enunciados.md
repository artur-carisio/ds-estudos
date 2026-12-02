# Sessão 1 - Do enunciado ao sklearn

**Bloco 1 - Template de prova | 1h**

| Tempo | Atividade |
|---|---|
| 20 min | Ler este material |
| 25 min | Fazer `01_exercicio.md` sem consultar |
| 15 min | Corrigir com `01_gabarito.md`, anotar erros na planilha e fazer o commit |

## Regra de ouro

A questão prática não mede se você sabe modelar bem. Ela mede se você **reproduz exatamente** o que foi pedido. Por isso:

- Faça só o que o enunciado manda: sem scaler, sem embaralhar e sem ajuste de hiperparâmetro, a menos que ele peça
- Tudo que o enunciado não fixa fica no padrão do sklearn
- Quando houver duas leituras possíveis, rode as duas: as alternativas dizem qual é a certa

## Tabela de tradução

### Modelos e hiperparâmetros

| O enunciado diz | No sklearn | Atenção |
|---|---|---|
| Regressão Logística, regularização L2 | `LogisticRegression(l1_ratio=0)` | Desde a versão 1.8, `penalty` está obsoleto. `l1_ratio=0` é L2, e `l1_ratio=1` é L1 (precisa de `solver="saga"` ou `"liblinear"`) |
| Logística sem regularização | `LogisticRegression(C=np.inf)` | |
| Fator de regularização em Logística ou SVM | `C` | **C é o inverso da força da regularização**: C pequeno regulariza muito |
| Fator de regularização em Ridge, Lasso ou Elastic Net | `alpha` | Aqui é direto: alpha grande regulariza muito |
| Parâmetro de mistura (Elastic Net) | `l1_ratio` | 1 é Lasso puro, 0 é Ridge puro |
| SVM para regressão, kernel linear | `SVR(kernel="linear", C=...)` | `LinearSVR` usa outra função de perda e dá números diferentes |
| SVM para classificação, kernel RBF | `SVC(kernel="rbf", C=..., gamma=...)` | |
| Função de custo entropia ou Gini (árvore) | `criterion="entropy"` ou `"gini"` | |
| Altura ou profundidade da árvore | `max_depth` | |
| Número de árvores | `n_estimators` | |
| Taxa de aprendizado (boosting) | `learning_rate` | |
| k vizinhos | `n_neighbors` | Ponderado pela distância: `weights="distance"` |
| Hierárquico Average, Complete, Single ou Ward | `AgglomerativeClustering(linkage="average")` | Ward só aceita distância euclidiana |
| Distância Euclidiana ou Manhattan | `metric="euclidean"` ou `"manhattan"` | O antigo `affinity` não existe mais |

### Validação

| O enunciado diz | No sklearn |
|---|---|
| Holdout 80/20, não embaralhe | `train_test_split(X, y, test_size=0.2, shuffle=False)` |
| Validação cruzada sequencial com k folds | `KFold(n_splits=k, shuffle=False)` |
| Validação cruzada estratificada | `StratifiedKFold(n_splits=k, shuffle=True, random_state=...)` |
| Métrica nas partições de treino e validação | `cross_validate(..., return_train_score=True)` |
| Média nas partições | `.mean()` dos scores dos folds |

### Métricas

| O enunciado diz | `scoring=` | Atenção |
|---|---|---|
| AUC | `"roc_auc"` | |
| Log Loss | `"neg_log_loss"` | Sai negativo: inverta o sinal |
| MSE | `"neg_mean_squared_error"` | Sai negativo |
| RMSE | `"neg_root_mean_squared_error"` | Sai negativo |
| MAE | `"neg_mean_absolute_error"` | Sai negativo |
| R² | `"r2"` | |
| F1 | `"f1"` | |
| Silhueta | `silhouette_score(X, rotulos)` | Fica fora do `cross_validate` |

## As quatro ambiguidades que mais derrubam

**1. "Fator de regularização" em Logística ou SVM: é C ou é 1/C?**
O enunciado fala em força (λ), mas o sklearn recebe C, que é o inverso. Teste as duas leituras. Numa base sintética, a mesma logística deu AUC de validação 0,73 com C=1e-5 e 0,70 com C=1e5, e os dois números estariam entre as alternativas.

**2. "Sequencial" é KFold sem embaralhar, não TimeSeriesSplit**
"Validação cruzada sequencial com k folds" quer dizer k blocos consecutivos, cada um servindo uma vez de validação. O `TimeSeriesSplit` é uma janela que cresce: os números não batem.

**3. "Soma dos quadrados dos erros" não é MSE**
SSE é a soma, e MSE é a média por linha. Com 5 folds, o treino tem 4 vezes mais linhas que a validação, então:
- No **MSE**, treino e validação ficam parecidos: 8.010 e 8.165 na base de teste
- Na **SSE**, o treino fica cerca de 4 vezes maior: 6,41 milhões e 1,63 milhão (razão de 3,9)

Se a razão entre os dois números de uma alternativa é próxima de k-1, você está olhando uma soma. Para calcular a SSE:

```python
sse = make_scorer(lambda y_true, y_pred: ((y_true - y_pred) ** 2).sum(), greater_is_better=False)
```

**4. Em R, os nomes se invertem**
No `glmnet` do R, `alpha` é a mistura e `lambda` é a força. No sklearn, `alpha` é a força e `l1_ratio` é a mistura. Se você fizer a prova em Python, traduza pelo **papel** do parâmetro, nunca pelo nome.

## Checklist antes de marcar a alternativa

- [ ] Embaralhar: o enunciado mandou? Se não, `shuffle=False`
- [ ] Força da regularização: é `C` (inverso) ou `alpha` (direto)?
- [ ] Sinal: métricas `neg_` saem negativas
- [ ] Ordem: a alternativa pede treino e validação nessa ordem?
- [ ] Escala: é média ou soma? Arredondado em quantas casas?
- [ ] Alvo: qual coluna é o `y`? Confira com `df.columns` antes de separar

## Onde cada parâmetro entra

```python
import numpy as np
import pandas as pd
from sklearn.model_selection import KFold, cross_validate

df = pd.read_csv("arquivo.csv")
X = df.drop(columns="alvo")
y = df["alvo"]

modelo = ...
cv = KFold(n_splits=5, shuffle=False)
resultado = cross_validate(modelo, X, y, cv=cv, scoring="neg_mean_squared_error", return_train_score=True)
print(-resultado["train_score"].mean(), -resultado["test_score"].mean())
```

Na sessão de 01/12 isso vira um script reutilizável.
