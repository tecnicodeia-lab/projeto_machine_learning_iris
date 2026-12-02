# Questão 10 — Aula 10 · SVM, kernels, parâmetro C

> **Referência no Notebook:** Células 10.1 a 10.3; Tabelas 10.1 a 10.4  
> **Semente de Execução:** `SEED = 42`  
> **Visualização Gráfica:** [Abrir Gráfico da Questão 10](../graficos/grafico_10.png)

![Gráfico Questão 10](../graficos/grafico_10.png)

---

### Enunciado & Contexto
Dados em luas: SVM linear ($0,856$) vs RBF ($0,933$). Varredura de `C` no kernel `poly`. Prova prática simulada com base Wine (178 vinhos): baseline $0,389$, logística $0,972$ no teste.

### Desenvolvimento e Respostas
* **a) O que o parâmetro $C$ controla? Ilustração com o kernel `poly` (2,0 pts):**
  * $C$ controla o **compromisso entre margem larga e penalização de erros no treino** (regularização inversa):
    * Com $C = 0,1$ (regularização forte), o modelo tolera erros para manter margem ampla: usa **66 vetores de suporte**, mas sofre *underfitting* (treino $0,833$, validação $0,800$).
    * Ao subir para $C = 10$ e $C = 100$, a penalidade por erro cresce, a margem estreita (caindo para **20** e depois **12 vetores de suporte**) e a acurácia sobe e estabiliza em $0,989$ (treino) e $0,967$ (validação).
* **b) Por que RBF venceu em luas e por que isso não prova superioridade nas íris? (2,0 pts):**
  * Dados em formato de **luas** não são linearmente separáveis; o kernel **RBF** projeta os dados em dimensão superior criando fronteiras curvas, enquanto o linear traça apenas uma reta.
  * Isso **não prova superioridade nas íris** porque o desempenho de um kernel depende da geometria específica de cada conjunto de dados (as íris são quase linearmente separáveis).
* **c) Por que diferenças na validação das íris "não são conclusivas" e o que usar? (3,0 pts):**
  * Porque o conjunto de validação das íris tem apenas **30 flores**, onde 1 única flor equivale a $3,33\%$ de acurácia (empates ou oscilações de 1 flor são mero ruído amostral).
  * **Solução:** Usar **validação cruzada estratificada (k-fold / repetida)** em todo o conjunto de desenvolvimento para obter média e desvio-padrão mais estáveis.
* **d) Passos do fluxo da prova prática (Wine) e confiabilidade do 0,972 (3,0 pts):**
  * **Fluxo ordenado:** (1) Definir problema/métrica e baseline ($0,389$); (2) Exploração inicial (EDA); (3) Separação estratificada treino/teste antes de transformar; (4) Pré-processamento (`StandardScaler`) encapsulado em `Pipeline`; (5) Comparação de modelos via validação cruzada no treino; (6) Escolha do melhor modelo (Regressão Logística) e avaliação única no conjunto de teste ($0,972$).
  * **Por que é confiável:** Porque houve prevenção rigorosa contra vazamento (escala dentro do pipeline e teste trancado até o final) e superação expressiva do baseline.

---

### Navegação Rápida
* [Voltar ao Índice Principal (README.md)](../README.md)
* [Ir para Apresentação Final do Aluno (AV03)](../apresentacao/README.md)
* [Ver todos os Gráficos](../graficos/README.md)
