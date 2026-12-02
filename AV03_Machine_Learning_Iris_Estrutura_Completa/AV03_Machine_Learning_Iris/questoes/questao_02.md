# Questão 02 — Aula 2 · Canvas de projeto, vazamento de dados e critérios de sucesso

> **Referência no Notebook:** Células 2.1 a 2.4; Tabelas 2.1 a 2.5  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 02](../graficos/grafico_02.png)

![Gráfico Questão 02](../graficos/grafico_02.png)

---

### Enunciado & Contexto
Uso de 2 medidas de sépala (acurácia 0,767) vs inclusão da coluna artificial `codigo_etiqueta` (acurácia 0,980). Metas no teste (30 flores, 10 por espécie): acurácia $\ge 0,93$, recall $\ge 0,90$ por espécie e $R^2 \ge 0,90$.

### Desenvolvimento e Respostas
* **a) Por que o modelo com `codigo_etiqueta` não serve e qual a pergunta de verificação? (3,0 pts):**
  * Trata-se de **vazamento de dados (*data leakage*)**: o código da etiqueta só é impresso no herbário *após* um especialista já ter identificado a flor, logo não existirá no momento da previsão em campo.
  * **Pergunta de verificação:** *"Essa informação existe no momento da previsão?"*
* **b) Análise de vazamento nas colunas candidatas (2,0 pts):**
  * **(A) `larg_petala`:** **Não é vazamento** — é uma medida física obtida antes da identificação.
  * **(B) `especie_confirmada_pelo_botanico`:** **É vazamento** — contém o próprio alvo e só existe após a identificação especializada.
  * **(C) `comp_sepala`:** **Não é vazamento** — é uma medida física legítima coletada em campo.
* **c) Cálculo do número máximo de erros permitidos no teste (3,0 pts):**
  * **Para acurácia $\ge 0,93$ em 30 flores:** Cada flor vale $\frac{1}{30} \approx 0,0333$ (3,33%).
    * $30/30 = 1,000$ (0 erros)
    * $29/30 \approx 0,967$ (1 erro)
    * $28/30 \approx 0,933 \ge 0,93$ (**máximo de 2 erros** no total)
    * $27/30 = 0,900 < 0,93$ (3 erros reprovam)
  * **Para recall $\ge 0,90$ por espécie (10 flores por classe):** É necessário acertar pelo menos $9/10 = 0,90$, permitindo **no máximo 1 erro por espécie**.
* **d) Reescrita mensurável do critério de sucesso no formato do Canvas (2,0 pts):**
  * *"Atingir acurácia $\ge 0,93$ e recall $\ge 0,90$ em cada uma das 3 espécies na classificação (superando o baseline de 0,333), além de $R^2 \ge 0,90$ na regressão do comprimento da pétala (superando o baseline de 0,000), todos avaliados exclusivamente no conjunto de teste de 30 flores."*

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
