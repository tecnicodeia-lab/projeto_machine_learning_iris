# Questão 12 — Aula 12 · Métricas de regressão e validação cruzada

> **Referência no Notebook:** Células 12.1 a 12.3; Tabelas 12.1 a 12.5  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 12](../graficos/grafico_12.png)

![Gráfico Questão 12](../graficos/grafico_12.png)

---

### Enunciado & Contexto
Cinco erros individuais: $-0,161; 0,001; 0,028; -0,274; 0,012$. 100 divisões do k-NN: média $0,945$, DP $0,038$, mín $0,833$, máx $1,000$. CV 5 dobras (120 flores): Logística $0,958 \pm 0,029$, k-NN $0,925 \pm 0,019$.

### Desenvolvimento e Respostas
* **a) Cálculo do MAE e RMSE das 5 flores e por que RMSE > MAE (3,0 pts):**
  * **MAE:**
    $$\text{MAE} = \frac{|-0,161| + |0,001| + |0,028| + |-0,274| + |0,012|}{5} = \frac{0,476}{5} = \mathbf{0,0952\text{ cm}}$$
  * **RMSE:**
    $$\text{RMSE} = \sqrt{\frac{(-0,161)^2 + (0,001)^2 + (0,028)^2 + (-0,274)^2 + (0,012)^2}{5}} = \sqrt{\frac{0,025921 + 0,000001 + 0,000784 + 0,075076 + 0,000144}{5}} = \sqrt{\frac{0,101926}{5}} = \sqrt{0,0203852} \approx \mathbf{0,1428\text{ cm}}$$
  * **Por que $\text{RMSE} > \text{MAE}$:** Porque ao elevar os erros ao quadrado antes de tirar a média, o RMSE penaliza desproporcionalmente os erros maiores (como $-0,274$ e $-0,161$).
* **b) Interpretação de $R^2 = 0,982$ e fórmula pelas somas de quadrados (2,0 pts):**
  * **Interpretação:** O modelo explica **$98,2\%$** da variância total do comprimento da pétala em relação à média.
  * **Fórmula:** $R^2 = 1 - \frac{\text{SQ}_{\text{res}}}{\text{SQ}_{\text{tot}}}$, onde $\text{SQ}_{\text{res}} = \sum (y_i - \hat{y}_i)^2$ é a soma dos quadrados dos resíduos e $\text{SQ}_{\text{tot}} = \sum (y_i - \bar{y})^2$ é a soma total dos quadrados.
* **c) Diferença em flores entre mín ($0,833$) e máx ($1,000$) e lição extraída (2,0 pts):**
  * Amplitude de $0,167$ em 30 flores equivale a $0,167 \times 30 = \mathbf{5\text{ flores}}$ ($25/30$ no pior sorteio contra $30/30$ no melhor).
  * **Lição:** Em bases pequenas, depender de uma **única divisão treino/validação** é instável e sujeito à sorte do sorteio.
* **d) Comparação CV 5 dobras vs validação única e flores por dobra (3,0 pts):**
  * Mostra que o $0,967$ do k-NN na validação única foi fruto de um sorteio favorável; quando avaliado em todas as dobras, a **Regressão Logística** ($0,958$) supera consistentemente o k-NN ($0,925$).
  * **Flores por dobra:** $\frac{120}{5} = \mathbf{24\text{ flores}}$ por dobra (8 de cada espécie).

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
