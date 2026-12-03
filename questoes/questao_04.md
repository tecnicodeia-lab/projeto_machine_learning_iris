# Questão 04 — Aula 4 · Qualidade dos dados: faltantes, duplicadas e outliers

> **Referência no Notebook:** Células 4.1 a 4.4; Tabelas 4.1 a 4.6  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 04](../graficos/grafico_04.png)

![Gráfico Questão 04](../graficos/grafico_04.png)

---

### Enunciado & Contexto
14 células danificadas artificialmente (12 apagadas, 1 sinal trocado, 1 vírgula deslocada). Na base real: 3 linhas duplicadas e 4 outliers em `larg_sepala` ($Q1 = 2,80$; $Q3 = 3,30$).

### Desenvolvimento e Respostas
* **a) Cálculo dos limites do IQR para `larg_sepala` e análise de 4,4 cm e 2,0 cm (3,0 pts):**
  * $\text{IQR} = Q3 - Q1 = 3,30 - 2,80 = 0,50\text{ cm}$
  * $\text{Limite Inferior} = Q1 - 1,5 \times \text{IQR} = 2,80 - 1,5(0,50) = 2,80 - 0,75 = 2,05\text{ cm}$
  * $\text{Limite Superior} = Q3 + 1,5 \times \text{IQR} = 3,30 + 1,5(0,50) = 3,30 + 0,75 = 4,05\text{ cm}$
  * **Conclusão:** Como $4,4 > 4,05$ e $2,0 < 2,05$, **ambos os valores são candidatos a outlier**.
* **b) Justificativa para MANTER os outliers e as 3 linhas duplicadas (3,0 pts):**
  * **Outliers mantidos:** São valores biologicamente plausíveis na natureza (flores naturalmente mais largas ou estreitas), não erros de digitação; removê-los apagaria variação real da espécie.
  * **Duplicadas mantidas:** Como a base não possui ID único por flor e as medidas têm apenas 1 casa decimal, duas flores distintas da mesma espécie podem ter exatamente as mesmas quatro medidas por coincidência natural.
* **c) Ordenação das estratégias de imputação (menor para maior RMSE) e uso exclusivo do treino (3,0 pts):**
  * **Ordem crescente de erro:**
    1. k-NN (5 vizinhos): $0,211\text{ cm}$
    2. Regressão iterativa: $0,261\text{ cm}$
    3. Média dentro da espécie: $0,322\text{ cm}$
    4. Média da coluna: $0,946\text{ cm}$
    5. Mediana da coluna: $1,010\text{ cm}$
  * **Padrão:** Estratégias que aproveitam a relação com outras variáveis/vizinhos (k-NN, regressão) erram muito menos do que medidas globais cegas (média/mediana geral), que misturam espécies diferentes.
  * **Por que calcular só no treino:** Para evitar **vazamento de dados**, garantindo que estatísticas da validação/teste não influenciem o pré-processamento.
* **d) Por que restaram 14 células ausentes após converter valores impossíveis? (1,0 pt):**
  * Porque além das **12** células originalmente apagadas (`NaN`), os **2** valores corrompidos fisicamente impossíveis (1 medida negativa pelo sinal trocado e 1 medida dez vezes maior pela vírgula deslocada) foram detectados pela validação de domínio e convertidos em `NaN` ($12 + 2 = 14$).

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
