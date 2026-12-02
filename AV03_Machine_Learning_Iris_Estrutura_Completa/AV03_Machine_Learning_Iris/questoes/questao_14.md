# Questão 14 — Aula 14 · K-Means por dentro

> **Referência no Notebook:** Células 14.1 a 14.3; Tabelas 14.1 a 14.4  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 14](../graficos/grafico_14.png)

![Gráfico Questão 14](../graficos/grafico_14.png)

---

### Enunciado & Contexto
4 medidas padronizadas sem a coluna `especie`. Inicialização `k-means++` (inércia $140,966$ a $142,111$) vs `random` (inércia $140,966$ a $192,037$).

### Desenvolvimento e Respostas
* **a) Passos do algoritmo K-Means implementado no notebook (3,0 pts):**
  1. Escolher $k$ centróides iniciais.
  2. **Atribuição:** Calcular a distância euclidiana de cada flor aos centróides e associá-la ao mais próximo.
  3. **Atualização:** Recalcular cada centróide como a média (centro de massa) das flores atribuídas ao seu grupo.
  4. Repetir os passos 2 e 3 até que os centróides não mudem mais (convergência) ou atinjam o limite de iterações.
* **b) O que é inércia e por que padronizar antes do agrupamento? (2,0 pts):**
  * **Inércia:** É a soma das distâncias quadráticas de cada ponto ao centróide do seu respectivo cluster (mede a compactação interna dos grupos).
  * **Padronização:** Como o K-Means usa distância euclidiana, padronizar impede que variáveis com maior amplitude numérica (`comp_petala`) dominem o cálculo em detrimento das menores (`larg_petala`).
* **c) Por que `random` chegou a inércia 192,037 e qual a regra prática recomendada? (3,0 pts):**
  * O K-Means converge para **mínimos locais**: um sorteio aleatório ruim pode colocar dois centróides na mesma região (ex.: dentro da *setosa*) e fundir grupos distintos, travando em uma solução subótima ($192,037$).
  * **Regra prática:** Usar inicialização inteligente **`k-means++`** aliada a múltiplas reinicializações (`n_init=10` ou mais) e ficar com a menor inércia.
* **d) O que é o ARI (0 a 1) e por que a espécie só é usada no final? (2,0 pts):**
  * **ARI (Adjusted Rand Index):** Mede a concordância entre os clusters encontrados e as espécies reais, descontando acertos ao acaso ($0$ = aleatório, $1$ = correspondência perfeita).
  * A espécie só é usada no final como **auditoria externa**, pois o agrupamento é **não supervisionado** (usá-la antes transformaria o problema em classificação).

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
