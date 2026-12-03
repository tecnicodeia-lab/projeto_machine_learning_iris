# Avaliação AV03 — Machine Learning Aplicado (Projeto Base Iris)

**Instituição:** CETAM — Centro de Educação Tecnológica do Amazonas  
**Curso:** Técnico de Nível Médio em Inteligência Artificial (Turma 2026/1 — Noturno)  
**Componente Curricular:** Machine Learning Aplicado (60h) | **Professora:** Priscila Gonçalves  
**Parâmetro de Reprodutibilidade:** `SEED = 42` | **Pontuação Total:** 200 pontos (Nota = Pontos ÷ 20)

---

## 1. Apresentação Prévia da Estrutura do Repositório

Este repositório organiza de forma modular, rastreável e visualmente navegável todas as **20 questões resolvidas**, os **20 gráficos enumerados** e o **roteiro de apresentação final** da Avaliação AV03:

```text
projeto_machine_learning_iris/
├── README.md                      # Este guia central (apresentação prévia e navegação rápida)
├── apresentação/
│   └── README.md                  # Apresentação final do aluno (Canvas previsto x realizado e roteiro)
├── dados/
│   └── iris.csv                   # Base de dados original (150 flores, 3 espécies, 4 medidas em cm)
├── graficos/
│   ├── README.md                  # Galeria indexada dos 20 gráficos
│   └── grafico_01.png ... 20.png  # Gráficos gerados em Python alinhados a cada questão
├── notebook_colab/
│   └── projeto_iris_av03.ipynb    # Notebook completo executado no Google Colab (SEED = 42)
└── questoes/
    └── questao_01.md ... 20.md    # Arquivos individuais com enunciado, contas, resposta e gráfico
```

---

## 2. Acesso Rápido via Links (Visualização Compartilhada)

### Apresentação e Recursos Gerais
* **[Apresentação Final do Aluno (AV03 — Canvas e Roteiro)](./apresentacao/README.md)**
* **[Galeria Completa de Gráficos (01 a 20)](./graficos/README.md)**

### Navegação por Questão, Resposta e Gráfico (01 a 20)

| # | Aula / Tema | Arquivo da Questão & Resposta | Gráfico Enumerado |
|:---:|---|---|---|
| **01** | Aula 1 · Programação tradicional × aprendizado de máquina | [questao_01.md](./questoes/questao_01.md) | [grafico_01.png](./graficos/grafico_01.png) |
| **02** | Aula 2 · Canvas de projeto, vazamento de dados e critérios de sucesso | [questao_02.md](./questoes/questao_02.md) | [grafico_02.png](./graficos/grafico_02.png) |
| **03** | Aula 3 · Dicionário de dados e exploração (EDA) | [questao_03.md](./questoes/questao_03.md) | [grafico_03.png](./graficos/grafico_03.png) |
| **04** | Aula 4 · Qualidade dos dados: faltantes, duplicadas e outliers | [questao_04.md](./questoes/questao_04.md) | [grafico_04.png](./graficos/grafico_04.png) |
| **05** | Aula 5 · Escala, codificação, divisão e pipeline | [questao_05.md](./questoes/questao_05.md) | [grafico_05.png](./graficos/grafico_05.png) |
| **06** | Aula 6 · Regressão linear: comprimento da pétala | [questao_06.md](./questoes/questao_06.md) | [grafico_06.png](./graficos/grafico_06.png) |
| **07** | Aula 7 · Regressão logística: probabilidade, odds e limiar | [questao_07.md](./questoes/questao_07.md) | [grafico_07.png](./graficos/grafico_07.png) |
| **08** | Aula 8 · k-NN e árvore de decisão | [questao_08.md](./questoes/questao_08.md) | [grafico_08.png](./graficos/grafico_08.png) |
| **09** | Aula 9 · Random Forest | [questao_09.md](./questoes/questao_09.md) | [grafico_09.png](./graficos/grafico_09.png) |
| **10** | Aula 10 · SVM, kernels, parâmetro C | [questao_10.md](./questoes/questao_10.md) | [grafico_10.png](./graficos/grafico_10.png) |
| **11** | Aula 11 · Métricas de classificação: matriz de confusão, AUC e custo | [questao_11.md](./questoes/questao_11.md) | [grafico_11.png](./graficos/grafico_11.png) |
| **12** | Aula 12 · Métricas de regressão e validação cruzada | [questao_12.md](./questoes/questao_12.md) | [grafico_12.png](./graficos/grafico_12.png) |
| **13** | Aula 13 · Overfitting, regularização | [questao_13.md](./questoes/questao_13.md) | [grafico_13.png](./graficos/grafico_13.png) |
| **14** | Aula 14 · K-Means por dentro | [questao_14.md](./questoes/questao_14.md) | [grafico_14.png](./graficos/grafico_14.png) |
| **15** | Aula 15 · Escolha de k e interpretação dos clusters | [questao_15.md](./questoes/questao_15.md) | [grafico_15.png](./graficos/grafico_15.png) |
| **16** | Aula 16 · Hierárquico, DBSCAN e comparação de métodos | [questao_16.md](./questoes/questao_16.md) | [grafico_16.png](./graficos/grafico_16.png) |
| **17** | Aula 17 · Redução de dimensionalidade: PCA e t-SNE | [questao_17.md](./questoes/questao_17.md) | [grafico_17.png](./graficos/grafico_17.png) |
| **18** | Aula 18 · Reprodutibilidade, interpretabilidade e análise de erros | [questao_18.md](./questoes/questao_18.md) | [grafico_18.png](./graficos/grafico_18.png) |
| **19** | Aula 19 · Comunicação de resultados: confiança | [questao_19.md](./questoes/questao_19.md) | [grafico_19.png](./graficos/grafico_19.png) |
| **20** | Aula 20 · Apresentação final e Canvas previsto × realizado | [questao_20.md](./questoes/questao_20.md) | [grafico_20.png](./graficos/grafico_20.png) |

---

## 3. Resumo dos Resultados Esperados (Notebook `SEED = 42`)

* **Bloco 1 — Fundamentos, Canvas e EDA (Aulas 1 a 3):** Separação clara da *setosa* ($1,46 \pm 0,17\text{ cm}$ em `comp_petala`); sobreposição entre *versicolor* e *virginica*; prevenção de vazamento (`codigo_etiqueta`); máximo de **2 erros** no teste (30 flores) para acurácia $\ge 0,93$ e **1 erro por espécie** para recall $\ge 0,90$.
* **Bloco 2 — Limpeza e Pipeline (Aulas 4 e 5):** Limites IQR de `larg_sepala` em $[2,05; 4,05]\text{ cm}$; melhor imputação com k-NN ($\text{RMSE} = 0,211\text{ cm}$); divisão estratificada 60/20/20 (90/30/30) encapsulada em `Pipeline`.
* **Bloco 3 — Modelos Supervisionados (Aulas 6 a 10):** Regressão Linear Múltipla atinge $R^2 = 0,982$ na validação; Regressão Logística com limiar $0,20$ garante recall $1,00$ na triagem; Árvore concentra $98,4\%$ da importância nas pétalas; Random Forest estabiliza variância (OOB $0,978$).
* **Bloco 4 — Avaliação e Regularização (Aulas 11 a 13):** Limiar ótimo teórico de custo $= 0,167$; validação cruzada repetida ($5\times 3$) seleciona a **Regressão Logística** ($0,958 \pm 0,031$) pela regra de 1 desvio-padrão do SVM ($0,972 \pm 0,026$).
* **Bloco 5 — Não Supervisionado (Aulas 14 a 17):** K-Means com `k-means++` evita mínimos locais ($140,966$ vs $192,037$); pureza em $k=3$ de **$83,3\%$** ($125/150$); DBSCAN (`eps=0,7`) identifica 2 grupos densos com $5,33\%$ de ruído; PCA requer **3 componentes** ($99,48\%$) para reter $\ge 99\%$ da variância.
* **Bloco 6 — Reprodutibilidade e Entrega (Aulas 18 a 20):** Semente `42` garante determinismo ($0,933$); regra `confiança < 0,80` encaminha 28 flores ($23,3\%$) ao botânico e captura **100% dos erros**; todas as metas do Canvas atingidas no teste final (Acurácia $0,933$, Menor Recall $0,900$, $R^2 = 0,970$).

## 4. Colaboradores 
- Wallace Melo
- Izabela Costa
- leylapristeacher@gmail.com
