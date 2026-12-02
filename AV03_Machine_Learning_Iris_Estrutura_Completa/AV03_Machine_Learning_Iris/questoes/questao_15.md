# Questão 15 — Aula 15 · Escolha de k e interpretação dos clusters

> **Referência no Notebook:** Células 15.1 a 15.3; Tabelas 15.1 a 15.4  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 15](../graficos/grafico_15.png)

![Gráfico Questão 15](../graficos/grafico_15.png)

---

### Enunciado & Contexto
Critérios para $k=2, 3, 4$. Contingência para $k=3$: G1 (50 setosa), G2 (39 versicolor, 14 virginica), G3 (11 versicolor, 36 virginica).

### Desenvolvimento e Respostas
* **a) Qual $k$ a silhueta aponta, por que escolheu $k=3$ e qual a lição? (3,0 pts):**
  * A silhueta aponta **$k = 2$** ($0,580 > 0,459$), pois geometricamente *setosa* forma um bloco isolado e *versicolor + virginica* formam uma nuvem contínua.
  * O notebook escolheu **$k = 3$** pelo **conhecimento de domínio** (sabemos biologicamente que existem 3 espécies).
  * **Lição:** Métricas internas (como silhueta) guiam a geometria dos dados, mas a decisão final exige o contexto do problema.
* **b) Cálculo da pureza do agrupamento para $k=3$ (2,0 pts):**
  * Majoritária em G1: *setosa* = **50**
  * Majoritária em G2: *versicolor* = **39**
  * Majoritária em G3: *virginica* = **36**
  * $$\text{Pureza} = \frac{50 + 39 + 36}{150} = \frac{125}{150} \approx \mathbf{0,833} \text{ (ou } 83,3\%\text{)}$$
* **c) Queda da inércia ($2 \to 3$ e $3 \to 4$) e por que ela sozinha não escolhe $k$ (2,0 pts):**
  * De $k=2$ para $k=3$: $223,732 - 140,966 = \mathbf{82,766}$ de queda.
  * De $k=3$ para $k=4$: $140,966 - 114,618 = \mathbf{26,348}$ de queda.
  * **Por que não usar sozinha:** A inércia **sempre diminui** conforme $k$ aumenta (chegando a zero quando $k = n$ pontos), favorecendo clusters excessivos sem ganho estrutural.
* **d) Por que padronizar piorou ARI ($0,730 \to 0,620$) e silhueta ($0,553 \to 0,459$)? (3,0 pts):**
  * Porque nas íris as medidas da **pétala** (que têm maior amplitude natural) são justamente as mais discriminativas entre espécies, enquanto `larg_sepala` contém muito ruído/sobreposição; padronizar deu **peso igual ao ruído da sépala**, borrando a separação dos clusters.
  * **Cuidado geral:** Padronizar é o padrão seguro quando escalas são arbitrárias, mas pode diluir variáveis naturalmente mais informativas.

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
