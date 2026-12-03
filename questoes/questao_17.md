# Questão 17 — Aula 17 · Redução de dimensionalidade: PCA e t-SNE

> **Referência no Notebook:** Células 17.1 a 17.4; Tabelas 17.1 a 17.5  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 17](../graficos/grafico_17.png)

![Gráfico Questão 17](../graficos/grafico_17.png)

---

### Enunciado & Contexto
Variância PCA: PC1 ($72,77\%$), PC2 ($23,03\%$, acumulada $95,80\%$), PC3 ($3,68\%$, acumulada $99,48\%$), PC4 ($0,52\%$). t-SNE trustworthiness: $0,981$ ($p=5$), $0,990$ ($p=20$), $0,987$ ($p=40$).

### Desenvolvimento e Respostas
* **a) Componentes para $\ge 99\%$ de variância e o que se perde ao resumir em 2D (2,0 pts):**
  * São necessários **3 componentes** (PC1 + PC2 + PC3 = **$99,48\% \ge 99\%$**).
  * Ao resumir em 2 componentes ($95,80\%$), perdem-se **$4,20\%$** da variância total — justamente a informação fina contida em PC3/PC4 que ajuda a desempatar *versicolor* e *virginica* (a acurácia da logística cai de $0,958$ para $0,917$).
* **b) Interpretação de PC1 e PC2 pelas cargas (loadings) (3,0 pts):**
  * **PC1 ($72,77\%$):** Representa o **tamanho geral da flor** (contraste porte pétala/comprimento vs largura da sépala), com fortes cargas positivas em `comp_petala` ($0,581$), `larg_petala` ($0,566$) e `comp_sepala` ($0,522$), e negativa em `larg_sepala` ($-0,263$).
  * **PC2 ($23,03\%$):** Representa a **robustez/largura da sépala**, dominado fortemente por `larg_sepala` ($0,926$) e `comp_sepala` ($0,372$), com peso quase nulo das pétalas.
* **c) Três cuidados ao usar t-SNE e se `perplexity=20` basta pela trustworthiness (2,0 pts):**
  * **Três cuidados:** (1) É não determinístico (exige `random_state` fixo); (2) Não preserva distâncias globais nem o tamanho real dos clusters (apenas vizinhanças locais); (3) Não permite projetar novos pontos facilmente (não tem `.transform()`).
  * Escolher `perplexity=20` apenas pela *trustworthiness* ($0,990$) **não é suficiente**: é preciso inspecionar visualmente diferentes perplexidades para garantir que os grupos não estejam fragmentados ou distorcidos.
* **d) Significado da queda da razão $(d_{\max} - d_{\min})/d_{\min}$ de 289,739 para 0,158 (3,0 pts):**
  * Ilustra a **maldição da dimensionalidade**: em 1.000 dimensões, a distância até o vizinho mais distante e até o mais próximo tornam-se praticamente iguais (diferença relativa de apenas $15,8\%$). Com todos os pontos equidistantes, métodos baseados em distância (como **k-NN e K-Means**) perdem a capacidade de distinguir vizinhos reais de pontos distantes.

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
