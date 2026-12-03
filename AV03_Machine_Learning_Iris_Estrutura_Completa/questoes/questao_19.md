# Questão 19 — Aula 19 · Comunicação de resultados: confiança

> **Referência no Notebook:** Células 19.1 a 19.4; Tabelas 19.1 a 19.5  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 19](../graficos/grafico_19.png)

![Gráfico Questão 19](../graficos/grafico_19.png)

---

### Enunciado & Contexto
Agrupamento por faixa de confiança na CV (120 flores): `< 0,60` (3 flores, 1 acerto), `0,60 a 0,80` (25 flores, 22 acertos), `0,80 a 0,95` (44 flores, 44 acertos), `>= 0,95` (48 flores, 48 acertos).

### Desenvolvimento e Respostas
* **a) Totais de flores, acertos, erros, acurácia geral e localização dos erros (2,0 pts):**
  * **Total de flores:** $3 + 25 + 44 + 48 = \mathbf{120\text{ flores}}$
  * **Total de acertos:** $1 + 22 + 44 + 48 = \mathbf{115\text{ acertos}}$
  * **Total de erros:** $120 - 115 = \mathbf{5\text{ erros}}$ (2 erros na faixa `< 0,60` e 3 erros na faixa `0,60 a 0,80`)
  * **Acurácia geral:** $\frac{115}{120} \approx \mathbf{0,958}$ ($95,8\%$)
  * **Localização:** **100% dos erros** concentram-se nas previsões com confiança **abaixo de 0,80** (acima de 0,80 o acerto é de $92/92 = 100\%$).
* **b) Impacto da regra "confiança < 0,80 vai ao botânico" (3,0 pts):**
  * **Encaminhadas:** $3 + 25 = \mathbf{28\text{ flores}}$, o que representa $\frac{28}{120} \approx \mathbf{23,3\%}$ do total.
  * **Erros capturados:** Captura todos os **$5\text{ de }5$ erros ($100\%$)**! Nas 92 flores restantes ($76,7\%$), o modelo automático acerta $100\%$.
  * **Custo da regra:** Exige trabalho humano/tempo do botânico para revisar cerca de um quarto ($23,3\%$) das amostras (sendo que 23 dessas 28 flores o modelo já havia acertado).
* **c) Resumo executivo de até 5 linhas para gestor (sem jargão) (3,0 pts):**
  > Desenvolvemos uma ferramenta de apoio que identifica automaticamente espécies de íris a partir de quatro medições simples feitas em campo. Avaliado em uma amostra histórica de 150 flores, o sistema acertou **93,3%** das identificações no teste final (com margem estatística entre **83% e 100%**). Nos casos em que o sistema indica baixa certeza (cerca de 23% das flores), a amostra é encaminhada para conferência de um especialista, garantindo **100% de precisão** nas decisões automatizadas e reduzindo o esforço manual da equipe.
* **d) Nota do ensaio pela rubrica (notas 4, 3, 3 e 4) (2,0 pts):**
  * Soma dos pontos: $4 + 3 + 3 + 4 = 14$ (de um máximo de $4 \times 4 = 16$).
  * **Fórmula e cálculo:**
    $$\text{Nota} = \frac{\text{Soma das notas}}{16} \times 10 = \frac{14}{16} \times 10 = 0,875 \times 10 = \mathbf{8,75}$$

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
