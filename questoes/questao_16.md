# Questão 16 — Aula 16 · Hierárquico, DBSCAN e comparação de métodos

> **Referência no Notebook:** Células 16.1 a 16.4; Tabelas 16.1 a 16.4  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 16](../graficos/grafico_16.png)

![Gráfico Questão 16](../graficos/grafico_16.png)

---

### Enunciado & Contexto
Hierárquico `ward` (71/49/30; ARI $0,615$; silhueta $0,446$) vs `single` (100/49/1; ARI $0,558$; silhueta $0,503$). DBSCAN (`min_samples=5`): `eps=0,3` (120 ruídos) vs `eps=0,7` (2 grupos, 8 ruídos).

### Desenvolvimento e Respostas
* **a) Por que `single` teve maior silhueta ($0,503$) sendo pior e o que mostra o dendrograma? (2,0 pts):**
  * A ligação `single` sofre do **efeito de encadeamento**: uniu *versicolor* e *virginica* em um grupão de 100 flores e isolou 1 único ponto extremo como terceiro cluster (100/49/1), inflando artificialmente a silhueta média apesar de falhar em separar as espécies.
  * O **dendrograma** mostra toda a hierarquia de fusões dos pontos e a altura (distância) em que os grupos se unem, permitindo escolher o número de clusters pelo corte horizontal.
* **b) Parâmetros do DBSCAN, rejeição de `eps=0,3` e verificação de ruído em `eps=0,7` (3,0 pts):**
  * **`eps`:** Raio máximo de vizinhança ao redor de um ponto; **`min_samples`:** número mínimo de pontos dentro do raio `eps` para formar uma região densa (ponto central).
  * `eps=0,3` foi rejeitado por ser restritivo demais, classificando **80%** ($120/150$) da base como ruído.
  * **Verificação de `eps=0,7`:** Com 8 ruídos em 150 flores, $\frac{8}{150} \approx \mathbf{5,33\%} \le 10\%$ e forma **2 grupos** ($\ge 2$), atendendo perfeitamente aos critérios.
* **c) Por que DBSCAN (ARI 1,000) venceu K-Means (0,247 e -0,003) em luas e círculos? (3,0 pts):**
  * O **K-Means** pressupõe grupos convexos/esféricos ao redor de um centroide, falhando completamente em formas não convexas (como anéis concêntricos ou meias-luas). O **DBSCAN** conecta regiões contínuas de alta densidade, acompanhando qualquer formato geométrico arbitrário.
* **d) Recomendação ao botânico: "três espécies" vs "estrutura natural" (2,0 pts):**
  * **Para descrever "três espécies":** **K-Means ($k=3$)** ou **Hierárquico Ward ($k=3$)** (ARI $\approx 0,615\text{–}0,620$), pois permitem fixar exatamente 3 grupos particionando a região de transição.
  * **Para descrever a "estrutura natural dos dados":** **DBSCAN (`eps=0,7`)** (silhueta $0,610$), pois revela sem viés que os dados formam naturalmente **2 grandes ilhas de densidade** (*setosa* isolada e *versicolor+virginica* unidas) mais alguns pontos atípicos.

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
