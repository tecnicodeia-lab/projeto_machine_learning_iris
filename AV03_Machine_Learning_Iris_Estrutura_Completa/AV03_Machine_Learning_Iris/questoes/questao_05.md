# Questão 05 — Aula 5 · Escala, codificação, divisão e pipeline

> **Referência no Notebook:** Células 5.1 a 5.5; Tabelas 5.1 a 5.8  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 05](../graficos/grafico_05.png)

![Gráfico Questão 05](../graficos/grafico_05.png)

---

### Enunciado & Contexto
Divisão estratificada 60% treino (90), 20% validação (30), 20% teste (30). No treino: `comp_sepala` tem média $5,837$ e desvio $0,861$; `comp_petala` tem mínimo $1,10$ e máximo $6,90$.

### Desenvolvimento e Respostas
* **a) O que é divisão estratificada e por que importa? (2,0 pts):**
  * É a divisão que preserva exatamente a mesma proporção das classes em todos os subconjuntos (33,3% de cada espécie: 30/30/30 no treino, 10/10/10 na validação e 10/10/10 no teste). Importa porque a base é pequena (150 linhas) e um sorteio comum poderia desbalancear alguma espécie no teste.
* **b) Cálculos de padronização (z-score) e normalização (Min-Max) (3,0 pts):**
  * **Z-score (`comp_sepala = 6,7 cm`):**
    $$z = \frac{x - \mu}{\sigma} = \frac{6,7 - 5,837}{0,861} = \frac{0,863}{0,861} \approx +1,002$$
  * **Min-Max (`comp_petala = 4,0 cm`):**
    $$x_{\text{norm}} = \frac{x - \min}{\max - \min} = \frac{4,0 - 1,10}{6,90 - 1,10} = \frac{2,90}{5,80} = 0,500$$
* **c) Por que parâmetros vêm apenas do treino e como o Pipeline garante isso? (3,0 pts):**
  * Se média, desvio, mínimo ou máximo incluírem validação/teste, ocorre **vazamento de dados** (o modelo conhece a distribuição futura). O `Pipeline` do scikit-learn chama `.fit()` exclusivamente nos dados de treino (aprendendo os parâmetros internos) e aplica apenas `.transform()` na validação e no teste.
* **d) Colunas no One-Hot Encoding (`drop="first"`) e por que não usar 0, 1 e 2? (2,0 pts):**
  * Com 3 espécies e `drop="first"`, são geradas **$3 - 1 = 2$ colunas binárias** (a terceira fica implícita quando ambas são 0, evitando multicolinearidade).
  * Não se codifica como `0, 1 e 2` porque modelos lineares e baseados em distância interpretariam uma **ordem numérica falsa** (ex.: *virginica* $= 2$ seria o dobro de *versicolor* $= 1$).

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
