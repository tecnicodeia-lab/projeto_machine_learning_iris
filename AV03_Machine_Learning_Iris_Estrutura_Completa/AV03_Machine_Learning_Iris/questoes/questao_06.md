# Questão 06 — Aula 6 · Regressão linear: comprimento da pétala

> **Referência no Notebook:** Células 6.1 a 6.3; Tabelas 6.1 a 6.5  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 06](../graficos/grafico_06.png)

![Gráfico Questão 06](../graficos/grafico_06.png)

---

### Enunciado & Contexto
Reta simples: $b_0 = 1,0657$ e $b_1 = 2,2450$. Baseline $R^2 = -0,002$. Meta: $R^2 \ge 0,90$.

### Desenvolvimento e Respostas
* **a) Previsão com a reta simples e interpretação de $b_1$ (3,0 pts):**
  * Equação: $\hat{y} = 1,0657 + 2,2450 \times \text{larg\_petala}$
  * Para `larg_petala = 1,0 cm`: $\hat{y} = 1,0657 + 2,2450(1,0) = 3,3107\text{ cm}$ (ou $3,31\text{ cm}$).
  * Para `larg_petala = 2,0 cm`: $\hat{y} = 1,0657 + 2,2450(2,0) = 5,5557\text{ cm}$ (ou $5,56\text{ cm}$).
  * **Interpretação de $b_1 = 2,2450$:** A cada aumento de $1,0\text{ cm}$ na largura da pétala, o comprimento médio da pétala aumenta em $2,245\text{ cm}$.
* **b) Queda percentual do MAE (Modelo 1 para 3) e comparação com baseline/meta (3,0 pts):**
  * $\text{Queda} = \frac{0,431 - 0,174}{0,431} = \frac{0,257}{0,431} \approx 0,5963 \rightarrow \mathbf{59,6\%}$ de redução no erro absoluto médio.
  * **Sim**, todos os três modelos ($R^2$ de $0,907$; $0,974$ e $0,982$) superam amplamente o baseline ($R^2 = -0,002$) e atingem a meta do projeto ($R^2 \ge 0,90$).
* **c) Significado da média dos resíduos perto de zero e de um padrão curvo (2,0 pts):**
  * **Média perto de zero ($0,060\text{ cm}$):** Indica que o modelo não possui viés sistemático (não superestima nem subestima consistentemente as previsões).
  * **Padrão curvo nos resíduos:** Indicaria que a relação real entre as variáveis não é puramente linear e que falta algum termo não linear (como polinomial ou interação).
* **d) Significado do coeficiente `especie_virginica = 1,886` no Modelo 3 (2,0 pts):**
  * Mantidas constantes as demais medidas físicas, uma flor da espécie *virginica* tem, em média, **$1,886\text{ cm}$ a mais** no comprimento da pétala em comparação com a espécie de referência (*setosa*).

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
