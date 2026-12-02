# Questão 01 — Aula 1 · Programação tradicional × aprendizado de máquina

> **Referência no Notebook:** Células 1.2 e 1.3; Tabelas 1.4 e 1.5  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 01](../graficos/grafico_01.png)

![Gráfico Questão 01](../graficos/grafico_01.png)

---

### Enunciado & Contexto
Comparação entre regra manual e árvore de decisão (profundidade 2) treinada na metade A e avaliada na metade B.

### Desenvolvimento e Respostas
* **a) Classificação das perguntas do projeto (3,0 pts):**
  * **(i) Qual é a espécie desta flor?** → **Classificação (supervisionado)**, pois o alvo é uma categoria discreta entre 3 espécies (*setosa*, *versicolor*, *virginica*).
  * **(ii) Qual é o comprimento da pétala?** → **Regressão (supervisionado)**, pois o alvo é um valor numérico contínuo em centímetros.
  * **(iii) Existem grupos naturais de flores?** → **Agrupamento / Clustering (não supervisionado)**, pois não há rótulo conhecido previamente.
  * **(iv) Como resumir 4 medidas em 2 para desenhar um gráfico?** → **Redução de dimensionalidade (não supervisionado)**, comprimindo variáveis sem variável-alvo.
* **b) Por que não concluir que a regra manual (0,960) é melhor que a árvore (0,907)? (3,0 pts):**
  * Porque houve um **vazamento sutil de dados** na regra manual: a pessoa definiu os limites olhando os gráficos da base inteira (incluindo a metade B de conferência), tornando sua acurácia otimista. Já a árvore aprendeu apenas com a metade A, tendo uma avaliação honesta na metade B.
* **c) Previsão da árvore para `comp_petala` igual a 1,8; 4,6 e 5,3 cm (2,0 pts):**
  * `1,8 cm` $\le 2,70$ → **setosa**
  * `4,6 cm` ($2,70 < 4,6 \le 4,95$) → **versicolor**
  * `5,3 cm` $> 4,95$ → **virginica**
* **d) Por que medir o desempenho em dados não usados para criar a regra? (2,0 pts):**
  * Porque avaliar nos mesmos dados de criação gera uma nota artificialmente otimista (risco de memorização/overfitting), e apenas dados inéditos comprovam a capacidade real de generalização do modelo.

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
