# Classificação de Cursos de Graduação segundo a Quantidade de Concluintes

**Projeto 4 – Ciência de Dados | Aprendizado de Máquina Supervisionado**

## 1. Sobre o projeto

Este projeto tem como objetivo desenvolver modelos de aprendizado de máquina capazes de classificar cursos de graduação de acordo com sua quantidade de concluintes, identificando aqueles que pertencem ao grupo dos 25% com maior número de concluintes.

A investigação utiliza dados do **Censo da Educação Superior**, abrangendo o período de 2009 a 2024, e busca compreender quais características acadêmicas, institucionais, demográficas e geográficas contribuem para a identificação desses cursos.

A principal questão investigada é:

> É possível identificar, com base nas características de um curso de graduação, se ele pertence ao grupo dos cursos com maior quantidade de concluintes?

## 2. Definição do problema

O problema foi formulado como uma tarefa de **classificação binária supervisionada**.

A variável-alvo `CLASSE` foi construída a partir da variável `QT_CONC`, que representa a quantidade de concluintes do curso. Utilizou-se o percentil 75 como referência para a definição das categorias:

- **Classe 0:** cursos que não pertencem ao grupo dos 25% com maior quantidade de concluintes.
- **Classe 1:** cursos pertencentes ao grupo dos 25% com maior quantidade de concluintes.

Essa transformação permite investigar o problema sob a perspectiva da identificação de cursos com elevada quantidade absoluta de concluintes.

## 3. Base de dados e preparação

Foram utilizados microdados do Censo da Educação Superior, considerando informações referentes aos anos de 2009 a 2024.

A preparação dos dados envolveu:

- Seleção das variáveis relevantes para o problema;
- Amostragem dos registros por ano;
- Tratamento de valores ausentes;
- Engenharia de atributos;
- Codificação de variáveis categóricas por One-Hot Encoding;
- Padronização de variáveis numéricas com `StandardScaler`;
- Identificação e tratamento experimental de valores extremos;
- Balanceamento das classes por Random Oversampling.

Também foram construídos atributos derivados, entre eles:

| Atributo | Descrição |
|---|---|
| `PORTE_CURSO` | Transformação logarítmica da quantidade de matrículas, calculada por `log1p(QT_MAT)`. |
| `PERC_MAT_FEM` | Proporção de matrículas femininas em relação ao total de matrículas. |
| `OCUPACAO_VAGAS` | Relação entre ingressantes e vagas ofertadas. |
| `DEMANDA_POR_VAGA` | Relação entre inscritos e vagas ofertadas. |

As variáveis `OCUPACAO_VAGAS` e `DEMANDA_POR_VAGA` foram posteriormente descartadas devido à elevada proporção de valores ausentes.

## 4. Modelos de aprendizado de máquina

Foram implementados quatro algoritmos de classificação, em suas versões originais e otimizadas:

1. **Regressão Logística:** modelo de referência para classificação binária.
2. **Random Forest:** método de aprendizado baseado em conjuntos de árvores de decisão.
3. **Gradient Boosting:** algoritmo de boosting que constrói modelos sequenciais para melhorar o desempenho preditivo.
4. **XGBoost:** implementação otimizada de gradient boosting, baseada em árvores de decisão.

A otimização dos hiperparâmetros foi realizada por meio de procedimentos de busca, incluindo `GridSearchCV` e `RandomizedSearchCV`, com validação cruzada estratificada.

O balanceamento foi realizado com `RandomOverSampler`, aplicado aos conjuntos de treinamento, enquanto os conjuntos de teste preservaram sua distribuição original.

## 5. Avaliação dos modelos

O desempenho dos classificadores foi avaliado por meio das seguintes métricas:

- **Precision:** proporção de previsões positivas que foram classificadas corretamente.
- **Recall:** proporção de observações positivas reais identificadas pelo modelo.
- **F1-score:** média harmônica entre precisão e recall.
- **Matriz de confusão:** permite analisar os acertos e os erros de classificação.

O F1-score foi utilizado como critério central de comparação, considerando a necessidade de equilibrar precisão e recall na identificação dos cursos pertencentes à classe positiva.

## 6. Comparação entre dados com e sem outliers

Um dos experimentos centrais consistiu em comparar o desempenho dos classificadores em duas versões da base de dados:

- Base contendo os valores extremos identificados pelo critério do intervalo interquartil (IQR);
- Base após a remoção dos valores extremos identificados nas variáveis numéricas.

Os resultados demonstraram desempenho superior dos modelos treinados com a base contendo outliers.

A tabela apresenta os resultados dos modelos otimizados:

| Modelo | F1-score com outliers | F1-score sem outliers |
|---|---:|---:|
| Regressão Logística | 73,29% | 56,28% |
| Random Forest | 76,16% | 54,66% |
| Gradient Boosting | 77,20% | 58,65% |
| XGBoost | **78,33%** | 59,51% |

Os resultados sugerem que a remoção indiscriminada dos valores extremos prejudicou a capacidade preditiva dos classificadores. Uma possível explicação é que cursos de grande porte, com quantidades elevadas de matrículas e concluintes, representam observações legítimas e potencialmente informativas para a identificação da classe positiva.

Esse experimento reforça a importância de considerar a natureza dos dados antes de aplicar procedimentos de remoção de valores extremos.

## 7. Seleção do modelo final

O **XGBoost otimizado, treinado com dados contendo outliers**, foi selecionado como o modelo de melhor desempenho entre os classificadores avaliados.

Seus resultados no conjunto de teste foram:

| Métrica | Resultado |
|---|---:|
| Precision | 74,82% |
| Recall | 82,18% |
| F1-score | **78,33%** |

O modelo apresentou os melhores resultados nas três métricas consideradas, demonstrando equilíbrio entre a identificação dos cursos pertencentes à classe positiva e a redução de classificações positivas incorretas.

O recall de 82,18% indica que o classificador identificou aproximadamente 82% dos cursos que realmente pertencem ao grupo dos 25% com maior quantidade de concluintes.

## 8. Interpretabilidade do modelo com SHAP

Para investigar o comportamento do modelo selecionado, foi utilizado o método **SHAP (SHapley Additive exPlanations)**, uma abordagem de Inteligência Artificial Explicável (XAI) fundamentada na teoria dos valores de Shapley.

A análise permitiu investigar a importância global das variáveis e a direção de suas contribuições para as previsões.

Entre as variáveis que mais se destacaram estão:

- `QT_MAT`: quantidade de matrículas;
- `QT_ING`: quantidade de ingressantes;
- `PORTE_CURSO`: indicador do porte do curso;
- `TP_GRAU_ACADEMICO`: grau acadêmico;
- `TP_ORGANIZACAO_ACADEMICA`: organização acadêmica;
- `NU_ANO_CENSO`: ano do Censo.

Os resultados indicam que características relacionadas ao porte dos cursos e ao ingresso de estudantes apresentam papel relevante nas decisões do classificador.

É importante destacar que as contribuições identificadas pelo SHAP representam associações aprendidas pelo modelo e não relações causais.

## 9. Tecnologias e bibliotecas utilizadas

O desenvolvimento foi realizado em Python, utilizando principalmente:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Imbalanced-learn
- SHAP
- Joblib
- Jupyter Notebook

## 10. Estrutura dos notebooks

O projeto está organizado em três notebooks:

| Notebook | Conteúdo |
|---|---|
| `Projeto_4_Parte_1.ipynb` | Carregamento dos dados, análise exploratória, engenharia de atributos, pré-processamento e construção das bases com e sem outliers. |
| `Projeto_4_Parte_2.ipynb` | Treinamento, otimização e avaliação dos modelos utilizando dados com outliers. |
| `Projeto_4_Parte_3.ipynb` | Treinamento, otimização e avaliação dos modelos utilizando dados sem outliers e comparação dos experimentos. |

## 11. Considerações finais

O projeto permitiu investigar diferentes algoritmos de classificação supervisionada aplicados aos microdados da educação superior, além de avaliar experimentalmente a influência do tratamento de valores extremos sobre o desempenho preditivo.

Os resultados apontaram o XGBoost otimizado, treinado com a base contendo outliers, como o modelo de melhor desempenho, alcançando F1-score de 78,33%.

Além da construção e avaliação dos classificadores, a utilização do SHAP possibilitou investigar quais características dos cursos mais influenciam as previsões, ampliando a interpretabilidade dos resultados.

Como continuidade, pretende-se aperfeiçoar o processo de validação, investigar estratégias de generalização temporal, consolidar o pré-processamento e desenvolver uma aplicação para disponibilizar as previsões do modelo selecionado.

---

**Projeto desenvolvido como parte da formação em Ciência de Dados.**

**Autor:** Mauricio Vinhote

**Área:** Ciência de Dados | Machine Learning | Educação Superior
