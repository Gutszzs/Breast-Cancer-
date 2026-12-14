# Diagnóstico de câncer de mama por votação majoritária de classificadores

Código do Trabalho de Conclusão de Curso de **Gustavo Carvalho Cruz** (Ciência da Computação, Universidade Tiradentes), orientado pelo prof. Yuri Faro Dantas de Sant Anna.

## O que o trabalho faz

1. Usa a base **Wisconsin Diagnostic Breast Cancer (WDBC)**: 569 exames, 30 medidas das células e o diagnóstico (benigno ou maligno).
2. Separa 85% dos exames para treino e ajuste e 15% (86 exames) para o teste final, de forma estratificada.
3. Ajusta cinco algoritmos (SVM, KNN, Naive Bayes Gaussiano, MLP e XGBoost) com *grid-search* em validação cruzada aninhada, usando o F1-score como critério.
4. Combina os algoritmos nas 16 votações majoritárias possíveis de 3, 4 e 5 membros. Nos empates de 2 a 2, vale o voto do membro com maior F1 na validação cruzada.
5. Avalia cada algoritmo e cada votação na base de teste e compara com cinco trabalhos da literatura.

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| `Breast_Cancer_Wisconsin_TCC.ipynb` | Notebook com todo o experimento |
| `Breast_Cancer_Wisconsin.csv` | Base WDBC usada no trabalho |

## Como executar

Abra o notebook no Google Colab e execute todas as células. O notebook baixa o CSV deste repositório automaticamente; se não conseguir, pede o envio manual do arquivo.

A semente aleatória é fixa (`random_state = 42`), então os resultados se repetem a cada execução.

## Fonte dos dados

Wolberg, W. H., Street, W. N. e Mangasarian, O. L. *Breast Cancer Wisconsin (Diagnostic)*. UCI Machine Learning Repository, 1995.
