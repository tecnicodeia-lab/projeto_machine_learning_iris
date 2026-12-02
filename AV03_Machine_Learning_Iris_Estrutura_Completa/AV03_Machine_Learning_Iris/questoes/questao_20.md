# Questão 20 — Aula 20 · Apresentação final e Canvas previsto × realizado

> **Referência no Notebook:** Células 20.1 a 20.6; Tabelas 20.1 a 20.12  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 20](../graficos/grafico_20.png)

![Gráfico Questão 20](../graficos/grafico_20.png)

---

### Enunciado & Contexto
Pesos da rubrica: domínio técnico ($2,5$), clareza ($2,0$), tempo ($1,5$), visuais ($1,5$), perguntas ($1,5$), equipe ($1,0$). Roteiro de 10 min: $1,0; 1,5; 2,0; 2,0; 1,5; 1,5; 0,5$. Canvas teste: Acurácia $0,933$ (meta $\ge 0,93$), Menor recall $0,900$ (meta $\ge 0,90$), $R^2 = 0,970$ (meta $\ge 0,90$).

### Desenvolvimento e Respostas
* **a) Cálculo da nota final da equipe (notas 3, 4, 4, 3, 2 e 4) (2,0 pts):**
  * Fórmula: $\text{Nota} = \sum \left(\frac{\text{nota}_i}{4} \times \text{peso}_i\right)$
  * Domínio técnico: $(3/4) \times 2,5 = 1,875$
  * Clareza e linguagem: $(4/4) \times 2,0 = 2,000$
  * Uso do tempo: $(4/4) \times 1,5 = 1,500$
  * Visuais: $(3/4) \times 1,5 = 1,125$
  * Respostas às perguntas: $(2/4) \times 1,5 = 0,750$
  * Trabalho em equipe: $(4/4) \times 1,0 = 1,000$
  * **Total:** $1,875 + 2,000 + 1,500 + 1,125 + 0,750 + 1,000 = \mathbf{8,25}$
* **b) Verificação do tempo do roteiro e qual bloco encurtar se estourar 1 minuto (2,0 pts):**
  * **Soma:** $1,0 + 1,5 + 2,0 + 2,0 + 1,5 + 1,5 + 0,5 = \mathbf{10,0\text{ minutos}}$ (fecha exatamente o tempo previsto).
  * **Qual bloco encurtar:** Encurtaria os blocos intermediários de **detalhamento técnico/exploração ou comparação exaustiva de modelos** (os blocos de $2,0\text{ min}$), preservando intactos a abertura/problema, os resultados finais no teste e a conclusão/ética, pois detalhes técnicos aprofundados podem ser respondidos nos 5 minutos de perguntas.
* **c) Avaliação das metas no Canvas e declaração transparente à plateia (3,0 pts):**
  * **Sim, todas as metas foram atingidas** ($0,933 \ge 0,93$; $0,900 \ge 0,90$; $0,970 \ge 0,90$).
  * **Meta mais frágil:** O **menor recall por espécie ($0,900$)** (empatado no limite exato da meta) e a **acurácia ($0,933$)**, pois ambas foram atingidas na margem mínima (apenas 1 erro a mais em *versicolor* ou *virginica* derrubaria o recall para $0,800$ e a acurácia para $0,900$).
  * **O que declarar:** Declarar com transparência que o conjunto de teste é pequeno (30 flores, com IC 95% amplo entre 83% e 100%) e que o modelo deve operar com revisão humana nos casos de baixa confiança.
* **d) Resposta à pergunta: "Por que escolheram o modelo mais simples?" (Tabela 13.7) (3,0 pts):**
  * *"Na validação cruzada repetida ($5\times 3$), a Regressão Logística obteve acurácia média de **$0,958 \pm 0,031$**, ficando dentro de 1 desvio-padrão do melhor modelo (SVM com **$0,972 \pm 0,026$**, cujo limite de equivalência é $0,946$, e Random Forest com **$0,961 \pm 0,033$**). Como a diferença não é estatisticamente significativa, aplicamos o princípio da parcimônia: escolhemos o modelo mais simples, rápido, transparente e fácil de auditar e implantar em campo."*

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
