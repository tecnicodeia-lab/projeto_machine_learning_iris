# Questão 07 — Aula 7 · Regressão logística: probabilidade, odds e limiar

> **Referência no Notebook:** Células 7.1 a 7.3; Tabelas 7.1 a 7.4  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 07](../graficos/grafico_07.png)

![Gráfico Questão 07](../graficos/grafico_07.png)

---

### Enunciado & Contexto
Classificação binária ("é virginica?"). Coeficientes padronizados: `comp_petala` $= 1,769$ (OR $= 5,862$) e `larg_petala` $= 2,839$ (OR $= 17,107$). Validação: 10 virginicas em 30 flores.

### Desenvolvimento e Respostas
* **a) Cálculo da função sigmoide $p = \frac{1}{1 + e^{-z}}$ para $z = 0, 2, -2$ (2,0 pts):**
  * Para $z = 0$: $p = \frac{1}{1 + e^0} = \frac{1}{1 + 1} = \mathbf{0,500}$
  * Para $z = 2$: $p = \frac{1}{1 + e^{-2}} = \frac{1}{1 + \frac{1}{7,389}} = \frac{1}{1 + 0,1353} \approx \mathbf{0,881}$
  * Para $z = -2$: $p = \frac{1}{1 + e^{2}} = \frac{1}{1 + 7,389} = \frac{1}{8,389} \approx \mathbf{0,119}$
* **b) Interpretação do Odds Ratio (OR) de 17,107 para `larg_petala` (2,0 pts):**
  * A cada aumento de **1 desvio-padrão** na largura da pétala (mantendo as demais variáveis fixas), a chance (*odds*) de a flor ser *virginica* é multiplicada por **17,107 vezes**.
* **c) Virginicas verdadeiras encontradas por limiar e compromisso precisão vs recall (3,0 pts):**
  * Com 10 *virginicas* reais na validação ($	ext{VP} = \text{Recall} \times 10$):
    * **Limiar 0,20:** $\text{Recall} = 1,00 \rightarrow \mathbf{10}$ virginicas encontradas (de 15 previstas; 5 falsos positivos).
    * **Limiar 0,50:** $\text{Recall} = 0,90 \rightarrow \mathbf{9}$ virginicas encontradas (de 10 previstas; 1 falso positivo).
    * **Limiar 0,80:** $\text{Recall} = 0,60 \rightarrow \mathbf{6}$ virginicas encontradas (de 6 previstas; 0 falsos positivos).
  * **Compromisso:** Baixar o limiar aumenta o *recall* (captura mais positivos reais), mas reduz a *precisão* (gera mais falsos alarmes); subir o limiar exige mais certeza, elevando a precisão às custas de deixar escapar casos positivos.
* **d) Escolha do limiar na triagem e quem decide (3,0 pts):**
  * **Limiar preferido:** **`0,20`**, pois garante recall de $1,00$ (nenhuma *virginica* deixa de ser detectada), e os falsos alarmes serão filtrados na revisão posterior.
  * **Quem decide:** O **especialista de domínio / gestor do negócio** (botânico/cliente), com base nos custos reais de cada tipo de erro — não apenas o cientista de dados.

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
