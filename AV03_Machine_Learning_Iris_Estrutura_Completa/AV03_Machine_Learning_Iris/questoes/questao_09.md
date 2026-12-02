# Questão 09 — Aula 9 · Random Forest

> **Referência no Notebook:** Células 9.1 a 9.3; Tabelas 9.1 a 9.6  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 09](../graficos/grafico_09.png)

![Gráfico Questão 09](../graficos/grafico_09.png)

---

### Enunciado & Contexto
Floresta com 200 árvores e `min_samples_leaf=8` (OOB $0,978$; validação $0,933$). 100 árvores bootstrap tiveram média $0,911$ (pior $0,767$, melhor $0,967$). Regressão: RF $R^2 = 0,983$ vs Linear $0,982$.

### Desenvolvimento e Respostas
* **a) Como a floresta é construída e por que é mais estável? (3,0 pts):**
  * Combina **duas fontes de aleatoriedade**: (1) **Bagging / Bootstrap** (cada árvore treina em uma amostra sorteada com reposição) e (2) **Subespaço aleatório de features** (em cada nó, apenas um subconjunto aleatório das variáveis compete pelo corte), descorrelacionando as árvores.
  * **Estabilidade:** Árvores individuais oscilam fortemente conforme a amostra (variando de $0,767$ a $0,967$, com média $0,911$). Ao combinar 200 árvores por votação, os erros individuais se cancelam, elevando a estabilidade e superando a média ($0,933$ na validação e $0,978$ no OOB).
* **b) O que é acurácia OOB, por que é útil e qual fração fica fora do bootstrap? (3,0 pts):**
  * **Out-of-Bag (OOB):** Cada árvore é avaliada apenas nas flores que *não* entraram no seu sorteio bootstrap. É útil porque funciona como uma **validação interna gratuita**, sem precisar separar um conjunto extra.
  * **Fração fora do bootstrap:** Cerca de **$1/e \approx 36,8\%$** (aproximadamente um terço) das amostras ficam de fora em cada sorteio.
* **c) Escolha na regressão (RF 0,983 vs Linear 0,982) e limitação da RF de regressão (2,0 pts):**
  * **Escolha:** **Regressão Linear**, pois o ganho de $0,001$ no $R^2$ é irrelevante frente à simplicidade, rapidez, transparência dos coeficientes e interpretabilidade do modelo linear (princípio da parcimônia).
  * **Limitação mencionada:** A Random Forest de regressão **não extrapola** fora da faixa de valores observados no treino (suas previsões são médias das folhas de treino, ficando limitadas ao mínimo e máximo vistos).
* **d) O que indica o desvio alto ($0,356$) na importância de `larg_petala` ($0,440$)? (2,0 pts):**
  * Indica **colinearidade (redundância)** entre `larg_petala` e `comp_petala` ($r = 0,96$): quando uma árvore sorteia `comp_petala` primeiro no nó raiz, ela absorve quase toda a importância e deixa pouco ganho para `larg_petala` (e vice-versa), gerando alta variância nas importâncias individuais entre árvores.

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
