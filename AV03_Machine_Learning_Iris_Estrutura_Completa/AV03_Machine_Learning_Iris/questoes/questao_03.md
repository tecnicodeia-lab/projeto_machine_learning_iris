# Questão 03 — Aula 3 · Dicionário de dados e exploração (EDA)

> **Referência no Notebook:** Células 3.1 a 3.5; Tabelas 3.1 a 3.6  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 03](../graficos/grafico_03.png)

![Gráfico Questão 03](../graficos/grafico_03.png)

---

### Enunciado & Contexto
Base `iris.csv` (150 flores, 3 espécies de 50, 4 medidas em cm). Comparação com scikit-learn (2 linhas divergentes: linhas 36 e 39 do CSV) e correlação de 0,96 entre `comp_petala` e `larg_petala`.

### Desenvolvimento e Respostas
* **a) Qual medida separa melhor a *setosa* das demais? (3,0 pts):**
  * **Ambas separam perfeitamente**, mas **`comp_petala` oferece maior folga absoluta e relativa**:
    * Em `comp_petala`: a diferença entre *setosa* (média $1,46$; desvio $0,17$) e *versicolor* (média $4,26$; desvio $0,47$) é de $2,80\text{ cm}$ — mais de **16 desvios-padrão** de *setosa* (e quase 6 desvios de *versicolor*).
    * Em `larg_petala`: a diferença entre *setosa* ($0,24 \pm 0,11$) e *versicolor* ($1,33 \pm 0,20$) é de $1,09\text{ cm}$ — cerca de **10 desvios-padrão** de *setosa*.
* **b) Correlação 0,96 prova causalidade? (3,0 pts):**
  * **Não.** Correlação não implica causalidade. Na base inteira, a correlação alta ocorre porque as espécies têm tamanhos crescentes em conjunto (*setosa*: $1,46$ e $0,24\text{ cm}$; *versicolor*: $4,26$ e $1,33\text{ cm}$; *virginica*: $5,55$ e $2,03\text{ cm}$), refletindo o porte geral da flor de cada espécie (variável confundidora), e não que uma medida cause a outra.
* **c) Conclusão sobre as 2 linhas divergentes do scikit-learn (2,0 pts):**
  * O notebook constatou que o arquivo `iris.csv` (repositório UCI original) difere em 2 registros da cópia embutida no `scikit-learn` (que corrigiu erros históricos de digitação). O projeto **manteve o `iris.csv` original** para fidelidade à fonte fornecida e registrou a origem, versão e hash/fonte no **dicionário de dados** e na documentação (boa prática de rastreabilidade).
* **d) Sobreposição nos gráficos e previsão de erros (2,0 pts):**
  * Os histogramas e *boxplots* mostram clara **sobreposição entre *versicolor* e *virginica*** (especialmente nas medidas de sépala e na fronteira de pétala), enquanto *setosa* fica totalmente isolada. Isso antecipa que praticamente todos os erros de classificação ocorrerão confundindo *versicolor* e *virginica*.

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
