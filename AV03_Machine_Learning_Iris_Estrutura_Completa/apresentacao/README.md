# Apresentação Final — Projeto Machine Learning Aplicado (Base Iris)
**Curso Técnico de Nível Médio em Inteligência Artificial — CETAM**  
**Componente Curricular:** Machine Learning Aplicado (60h) | **Turma:** 2026/1 (Noturno)  
**Professora:** Priscila Gonçalves  

---

## 1. Resumo Executivo (Visão de Negócio)
Desenvolvemos uma solução completa de Ciência de Dados e Machine Learning utilizando a base clássica **Iris** (150 flores, 3 espécies, 4 medidas morfológicas em cm). O sistema apoia técnicos de campo na identificação automática da espécie da flor e na estimativa do comprimento da pétala quando ausente, atingindo **93,3% de acurácia no teste final** (IC 95%: 83% a 100%) e **$R^2 = 0,970$** na regressão. Para mitigar riscos em casos limítrofes entre *versicolor* e *virginica*, implementamos uma política de triagem por confiança (`probabilidade < 0,80`), que captura **100% dos erros** do modelo encaminhando apenas 23,3% das amostras para conferência especializada.

---

## 2. Roteiro da Apresentação (10 Minutos + 5 Minutos de Perguntas)

| Bloco | Tempo | Tópico | Conteúdo-Chave & Evidência |
|:---:|:---:|---|---|
| **1** | `1,0 min` | **Problema e Decisão** | Triagem em campo de espécies de íris; apoio ao botânico nos casos duvidosos. |
| **2** | `1,5 min` | **Dados e Exploração (EDA)** | 150 flores balanceadas; *setosa* isolada; sobreposição *versicolor* × *virginica* ([Gráfico 03](../graficos/grafico_03.png)). |
| **3** | `2,0 min` | **Preparação e Pipeline** | Divisão estratificada 60/20/20; prevenção de *data leakage* com `Pipeline` e `StandardScaler` ([Gráfico 05](../graficos/grafico_05.png)). |
| **4** | `2,0 min` | **Modelagem e Seleção** | Validação cruzada ($5\times 3$); escolha da **Regressão Logística** ($0,958 \pm 0,031$) pela regra de 1 DP ([Gráfico 13](../graficos/grafico_13.png)). |
| **5** | `1,5 min` | **Resultados no Teste Final** | Abertura única do cofre (30 flores): Acurácia $0,933$, Recall mín. $0,900$, $R^2 = 0,970$ ([Gráfico 20](../graficos/grafico_20.png)). |
| **6** | `1,5 min` | **Confiança, Limites e Ética** | Encaminhamento de confiança $< 0,80$ (28 flores) captura 5/5 erros ([Gráfico 19](../graficos/grafico_19.png)); base pequena. |
| **7** | `0,5 min` | **Encerramento** | Síntese do valor entregue e abertura para perguntas da banca. |

---

## 3. Quadro Canvas: Previsto (Aula 2) × Realizado (Aula 20)

| Critério de Sucesso | Baseline | Meta Definida | Resultado no Teste (30 flores) | Status |
|---|---:|---:|---:|:---:|
| **Acurácia Global (Classificação)** | `0,333` | `>= 0,930` | **`0,933`** (28/30 acertos) | Atingida (margem $+0,003$) |
| **Menor Recall por Espécie** | `0,000` | `>= 0,900` | **`0,900`** (9/10 em *versicolor* e *virginica*) | Atingida (no limite exato) |
| **$R^2$ (Regressão `comp_petala`)** | `0,000` | `>= 0,900` | **`0,970`** | Superada com folga ($+0,070$) |

---

## 4. Perguntas Frequentes da Banca (Defesa Técnica)
1. **"Por que escolheram o modelo mais simples (Regressão Logística) em vez do SVM?"**
   * Na validação cruzada repetida ($5\times 3$), o SVM obteve $0,972 \pm 0,026$ (limiar de 1 DP $= 0,946$) e a Regressão Logística obteve $0,958 \pm 0,031$. Como a diferença é menor que 1 desvio-padrão, aplicamos o princípio da parcimônia: a Logística entrega probabilidades calibradas, transparência nos coeficientes e menor custo computacional.
2. **"Onde o modelo ainda erra e como vocês mitigam isso?"**
   * Todos os erros ocorrem na fronteira morfológica entre *versicolor* e *virginica*. Com a regra de encaminhar previsões com confiança $< 0,80$ ao botânico, o sistema automatiza $76,7\%$ das flores com $100\%$ de acerto.

---

* [Voltar ao Índice Principal](../README.md)
* [Consultar Gabarito Completo (Questões 01 a 20)](../questoes/questao_01.md)
