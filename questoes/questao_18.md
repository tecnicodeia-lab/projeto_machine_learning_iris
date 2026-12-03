# Questão 18 — Aula 18 · Reprodutibilidade, interpretabilidade e análise de erros

> **Referência no Notebook:** Células 18.1 a 18.6; Tabelas 18.1 a 18.8  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 18](../graficos/grafico_18.png)

![Gráfico Questão 18](../graficos/grafico_18.png)

---

### Enunciado & Contexto
5 execuções sem semente ($0,933; 0,933; 0,933; 0,900; 0,900$) vs com semente 42 ($0,933$ sempre). CV (120 flores): 40/40 setosa, 38/40 versicolor, 37/40 virginica. Pasta com 6 arquivos.

### Desenvolvimento e Respostas
* **a) Valores distintos de acurácia e importância de fixar a semente (2,0 pts):**
  * **Sem semente:** **2 valores distintos** ($0,933$ e $0,900$). **Com semente 42:** **1 único valor** ($0,933$).
  * Fixar a semente (`SEED = 42`) garante que sorteios pseudoaleatórios (divisões de dados, inicializações, subamostragens) sigam exatamente a mesma sequência, tornando o experimento auditável e reproduzível por terceiros.
* **b) Seis arquivos da pasta `entrega_projeto_iris/` e regras de `.gitignore` / GitHub (3,0 pts):**
  1. `README.md`: Apresentação do projeto, instruções de instalação/execução e resumo dos resultados.
  2. `projeto_iris.ipynb` (ou script `.py`): Código-fonte completo e comentado do pipeline.
  3. `iris.csv`: Base de dados utilizada no projeto.
  4. `modelo_iris.joblib` (ou `.pkl`): Modelo final treinado e serializado pronto para uso.
  5. `requirements.txt`: Lista exata das bibliotecas e versões do ambiente.
  6. `relatorio_final.pdf` (ou `.md`): Relatório técnico/executivo com métricas, gráficos e conclusões.
  * **No `.gitignore`:** Pastas temporárias como `__pycache__/`, `.ipynb_checkpoints/` ou ambientes virtuais (`venv/`).
  * **Nunca subir ao GitHub:** Senhas, chaves de API/tokens secretos ou dados sensíveis/pessoais (LGPD).
* **c) Comparação das três importâncias e por que importância não é causa (2,0 pts):**
  * **Concordância:** Todos os três métodos apontam **`larg_petala`** (1º) e **`comp_petala`** (2º) como as variáveis mais importantes.
  * **Discordância:** Nas sépalas há inversão (a Floresta dá $0,006$ para `larg_sepala` contra $0,136$ para `comp_sepala`, enquanto a Permutação dá $0,071$ vs $0,061$), pois cada métrica mede algo distinto (peso linear, redução de impureza em splits ou queda de acurácia ao embaralhar) e sofre influência da colinearidade.
  * **Importância $\neq$ causa:** Indica apenas associação estatística usada pelo modelo para prever, não mecanismo biológico causal.
* **d) Acurácia global em CV, recall por espécie e tratamento dos erros (3,0 pts):**
  * **Acurácia global:** $\frac{40 + 38 + 37}{120} = \frac{115}{120} \approx \mathbf{0,958}$ ($95,8\%$).
  * **Recall por espécie:**
    * *setosa:* $\frac{40}{40} = \mathbf{1,000}$ ($100\%$)
    * *versicolor:* $\frac{38}{40} = \mathbf{0,950}$ ($95\%$)
    * *virginica:* $\frac{37}{40} = \mathbf{0,925}$ ($92,5\%$)
  * **Onde estão e o que fazer:** Todos os **5 erros** estão na zona de fronteira entre *versicolor* (2 erros) e *virginica* (3 erros). O projeto deve inspecionar esses casos limítrofes e usar a **probabilidade prevista (faixa de confiança)** para encaminhar casos incertos à revisão humana.

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
