# Questão 13 — Aula 13 · Overfitting, regularização

> **Referência no Notebook:** Células 13.1 a 13.6; Tabelas 13.1 a 13.12  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 13](../graficos/grafico_13.png)

![Gráfico Questão 13](../graficos/grafico_13.png)

---

### Enunciado & Contexto
Árvore prof. 1 ($0,633$ treino / $0,617$ val.) vs prof. 6 ($0,890$ treino / $0,725$ val.). Ruído artificial (20 colunas): Linear $0,941$, Ridge $0,888$, Lasso $0,962$. CV $5\times 3$: SVM $0,972 \pm 0,026$, RF $0,961 \pm 0,033$, Logística $0,958 \pm 0,031$. Teste: $0,933$.

### Desenvolvimento e Respostas
* **a) Diagnóstico e cálculo do gap (treino − validação) (2,0 pts):**
  * **Profundidade 1:** **Underfitting** (subajuste — erra muito já no treino por ser simples demais); $\text{gap} = 0,633 - 0,617 = \mathbf{0,016}$.
  * **Profundidade 6:** **Overfitting** (sobreajuste — memoriza o treino e cai na validação); $\text{gap} = 0,890 - 0,725 = \mathbf{0,165}$.
* **b) Por que o Lasso venceu com ruído e por que não significa ser melhor no projeto real? (3,0 pts):**
  * A penalização **L1 do Lasso** zera coeficientes inúteis (manteve apenas 9 dos 23, eliminando as colunas de ruído), enquanto a regressão linear ajustou ruído e o Ridge ($\alpha=10$) apenas encolheu todos os 23 sem zerá-los.
  * Isso não torna o Lasso automaticamente melhor no projeto real porque **a base real das íris não tem 20 colunas de ruído puro** — todas as 4 medidas originais carregam sinal útil.
* **c) Aplicação da regra "dentro de 1 desvio do melhor" para escolher a Logística (3,0 pts):**
  * Melhor modelo: SVM com média $0,972$ e desvio $0,026$.
  * Limiar de 1 desvio-padrão: $0,972 - 0,026 = \mathbf{0,946}$.
  * Como a Regressão Logística obteve **$0,958 \ge 0,946$**, ela é estatisticamente equivalente ao melhor modelo e é escolhida por ter **menor complexidade (nível 1)** e maior interpretabilidade.
* **d) Margem da meta no teste ($0,933$ vs $\ge 0,93$) e por que abrir o teste uma única vez (2,0 pts):**
  * **Margem:** Atingida por apenas **$0,003$** ($0,3$ ponto percentual, equivalente a uma fração de 1 flor em 30).
  * **Abrir uma única vez:** Se usarmos o teste repetidamente para ajustar escolhas ou trocar modelos, ele se torna um segundo conjunto de validação, invalidando sua imparcialidade como estimativa final.

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
