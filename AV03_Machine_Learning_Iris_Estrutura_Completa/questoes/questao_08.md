# Questão 08 — Aula 8 · k-NN e árvore de decisão

> **Referência no Notebook:** Células 8.1 a 8.3; Tabelas 8.1 a 8.5  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 08](../graficos/grafico_08.png)

![Gráfico Questão 08](../graficos/grafico_08.png)

---

### Enunciado & Contexto
k-NN varreu $k$; Árvore (profundidade 4): `comp_petala <= 2,45` → setosa; senão `larg_petala > 1,65` → virginica; senão `comp_petala <= 5,00` e `comp_sepala <= 6,15` → versicolor, senão virginica.

### Desenvolvimento e Respostas
* **a) Por que $k=1$ dá 1,000 no treino e 0,900 na validação? Por que k-NN exige escala e árvore não? (3,0 pts):**
  * Com **$k=1$**, o vizinho mais próximo de cada ponto de treino é ele mesmo (distância zero), gerando 100% de acerto no treino por memorização (*overfitting*), mas errando pontos ruidosos/fronteiriços na validação ($0,900$).
  * O **k-NN** calcula distâncias euclidianas, sendo dominado por variáveis em escalas maiores se não padronizado; a **árvore** faz cortes ortogonais eixo a eixo ($x_j \le t$), que são invariantes a mudanças monotônicas de escala.
* **b) Cálculo do índice de Gini na raiz, nos filhos e o Gini ponderado (3,0 pts):**
  * **Gini da raiz (30 setosa, 30 versicolor, 30 virginica; $n=90$):**
    $$G_{\text{raiz}} = 1 - \left[\left(\frac{30}{90}\right)^2 + \left(\frac{30}{90}\right)^2 + \left(\frac{30}{90}\right)^2\right] = 1 - 3\left(\frac{1}{9}\right) = \frac{2}{3} \approx \mathbf{0,667}$$
  * **Nó esquerdo (30 setosas; $n=30$):**
    $$G_{\text{esq}} = 1 - (1^2 + 0^2 + 0^2) = \mathbf{0,000}$$
  * **Nó direito (30 versicolor, 30 virginica; $n=60$):**
    $$G_{\text{dir}} = 1 - \left[\left(\frac{30}{60}\right)^2 + \left(\frac{30}{60}\right)^2\right] = 1 - (0,25 + 0,25) = \mathbf{0,500}$$
  * **Gini ponderado:**
    $$G_{\text{pond}} = \frac{30}{90}(0,000) + \frac{60}{90}(0,500) = 0 + \frac{2}{3}(0,500) = \frac{1}{3} \approx \mathbf{0,333}$$
* **c) Classificação das flores X, Y e Z pelas regras da árvore (2,0 pts):**
  * **Flor X (`comp_petala=4,0; larg_petala=1,3; comp_sepala=5,6`):** $4,0 > 2,45$ (não é setosa) → $1,3 \le 1,65$ → $4,0 \le 5,00$ e $5,6 \le 6,15$ → **versicolor**.
  * **Flor Y (`comp_petala=5,2; larg_petala=1,5; comp_sepala=6,5`):** $5,2 > 2,45$ → $1,5 \le 1,65$ → falha na condição `comp_petala <= 5,00` → **virginica**.
  * **Flor Z (`comp_petala=5,0; larg_petala=1,9; comp_sepala=6,0`):** $5,0 > 2,45$ → $1,9 > 1,65$ → **virginica**.
* **d) Interpretação das importâncias da árvore (2,0 pts):**
  * `comp_petala` ($0,516$) e `larg_petala` ($0,468$) concentram **$98,4\%$** ($0,984$) de toda a redução de impureza da árvore, enquanto `comp_sepala` ($0,017$) tem peso residual e `larg_sepala` ($0,000$) nem chega a ser usada nas divisões.

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
