# Questão 11 — Aula 11 · Métricas de classificação: matriz de confusão, AUC e custo

> **Referência no Notebook:** Células 11.1 a 11.4; Tabelas 11.1 a 11.7  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 11](../graficos/grafico_11.png)

![Gráfico Questão 11](../graficos/grafico_11.png)

---

### Enunciado & Contexto
Matriz de confusão na validação (30 flores): Setosa (10/0/0), Versicolor (0/9/1), Virginica (0/1/9). Custo hipotético: $\text{FN} = 5$, $\text{FP} = 1$.

### Desenvolvimento e Respostas
* **a) VP, FN, FP, VN, Precisão, Recall e F1 para a classe *versicolor* (3,0 pts):**
  * $\text{VP} = 9$ (real *versicolor*, previsto *versicolor*)
  * $\text{FN} = 1$ (real *versicolor*, previsto *virginica*)
  * $\text{FP} = 1$ (real *virginica*, previsto *versicolor*)
  * $\text{VN} = 10 + 9 = 19$ (demais flores corretamente não previstas como *versicolor*)
  * $\text{Precisão} = \frac{9}{9 + 1} = \mathbf{0,900}$
  * $\text{Recall} = \frac{9}{9 + 1} = \mathbf{0,900}$
  * $\text{F1} = \frac{2 \times 0,900 \times 0,900}{0,900 + 0,900} = \mathbf{0,900}$
* **b) Acurácia global e diferença entre média macro e média ponderada (2,0 pts):**
  * $\text{Acurácia global} = \frac{10 + 9 + 9}{30} = \frac{28}{30} \approx \mathbf{0,933}$
  * **Diferença:** A **média macro** calcula a métrica de cada classe e faz a média aritmética simples (todas as classes têm o mesmo peso, ideal para detectar falhas em classes minoritárias); a **média ponderada (*weighted*)** pondera a métrica pelo suporte (número de exemplos reais) de cada classe.
* **c) O que a AUC mede e por que não depende de um limiar? (2,0 pts):**
  * A **AUC** (Área sob a Curva ROC) mede a capacidade de ranqueamento/discriminação do modelo — isto é, a probabilidade de o modelo atribuir um score maior a um exemplo positivo aleatório do que a um negativo aleatório.
  * Não depende de um limiar fixo porque integra o desempenho (TPR vs FPR) ao longo de **todos os limiares possíveis** de 0 a 1.
* **d) Custo total nos limiares 0,50 e 0,70 e cálculo do limiar teórico (3,0 pts):**
  * **Limiar 0,50 (2 FN e 1 FP):** $\text{Custo} = (2 \times 5) + (1 \times 1) = 10 + 1 = \mathbf{11}$
  * **Limiar 0,70 (6 FN e 0 FP):** $\text{Custo} = (6 \times 5) + (0 \times 1) = 30 + 0 = \mathbf{30}$
  * **Limiar teórico ótimo:**
    $$\theta^* = \frac{C_{\text{FP}}}{C_{\text{FP}} + C_{\text{FN}}} = \frac{1}{1 + 5} = \frac{1}{6} \approx \mathbf{0,167}$$

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
