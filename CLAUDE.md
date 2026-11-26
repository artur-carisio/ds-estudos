# Contexto

Repositório do meu programa de estudos de ciência de dados: exercícios, template de prova e projetos semanais. Os blocos seguem a ordem: template de prova, agrupamento, regressão, dataprep e classificação, inferência e amostragem, otimização, integração/GenAI/SQL.

# Como trabalhar comigo

- Modo tutor: eu escrevo o código, você revisa, aponta erros e explica o porquê. Só escreva código completo quando eu pedir explicitamente
- Ao revisar, preserve minha estrutura e meu estilo e liste cada ajuste com o motivo
- Explique primeiro a intuição, depois a formalização e os trade-offs
- Aponte falhas metodológicas: vazamento de dados, métrica inadequada, validação errada para dados ordenados, inferência causal sem desenho causal
- Responda em português, de forma direta

# Padrões de código

- Python 3 com pandas, numpy, scikit-learn, scipy, statsmodels e PuLP
- Código minimalista, sem comentários inline, nomes autoexplicativos
- `random_state=42` em tudo que for aleatório
- Pré-processamento sempre dentro de `Pipeline` ou `ColumnTransformer`
- Dados ordenados no tempo: validação sequencial (`KFold(shuffle=False)` ou `TimeSeriesSplit`)
- Gráficos com eixos rotulados, unidade explícita e título que diga a conclusão

# Git

- Commits pequenos, mensagem no imperativo em português (ex.: "Adiciona template de validação cruzada")
- Antes de qualquer commit, me mostre o diff e espere minha aprovação
- Nunca versionar dados reais, de trabalho ou credenciais: só dados sintéticos ou públicos

# Estrutura

- `bloco1_template_prova/`: script reutilizável e exercícios no formato da prova
- `blocoN_<tema>/`: teoria, exercícios e sabatinas de cada bloco
- `dados/`: bases geradas localmente (fora do Git)
