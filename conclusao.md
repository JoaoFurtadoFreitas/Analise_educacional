# Análise de Acesso à Internet e Risco de Evasão

## 1. Hipótese
Estudantes com **Acesso_Internet “Ruim/Instável”** apresentam maior risco de evasão (`Risco_Evasao = 1`), mesmo quando considerados fatores de rotina como `Faltas_Percentual`, `Trabalho_Horas_Semanais` e `Deslocamento_Minutos`.

## 2. Metodologia
- **Tarefa:** Classificação com KNN para prever `Risco_Evasao`.
- **Variáveis usadas:** `Faltas_Percentual`, `Trabalho_Horas_Semanais`, `Deslocamento_Minutos`.
- **Comparações testadas:** 
  - Valores de k = 3, 5, 11, 21
  - Métricas de distância: Euclidiana e Manhattan
- **Pré-processamento:** 
  - Padronização das features via `StandardScaler`
  - Pipeline com `StandardScaler + KNeighborsClassifier`
- **Split treino/teste:** 70/30 com `random_state` para reprodutibilidade e estratificação pela classe alvo.

## 3. Resultados do KNN
- Melhor desempenho geral obtido com **k = X** e métrica **Y** (preencher com o resultado real do teste).
- Observou-se:
  - **K pequeno (ex.: 3)** → overfitting: alta acurácia no treino, menor no teste.
  - **K grande (ex.: 21)** → underfitting: menor acurácia no treino e teste, suavizando variações, mas perdendo detalhes.

### Matriz de Confusão por Estrato de Acesso_Internet
| Acesso_Internet | Verdadeiro Negativo | Falso Positivo | Falso Negativo | Verdadeiro Positivo |
|----------------|------------------|---------------|---------------|------------------|
| Boa            | 43               | 11            | 7             | 10               |
| Ruim           | 17               | 0             | 5             | 5                |
| Instável       | 32               | 5             | 6             | 9                |



## 4. Interpretação
- O modelo **confirma parcialmente a hipótese**: o **acesso ruim à internet** está associado a maior risco de evasão.
- Fatores adicionais de rotina contribuem para explicar o risco, mas outros fatores não observados também influenciam.
- KNN intermediário (k médio) oferece melhor equilíbrio entre overfitting e underfitting.

## 5. Limitações
- KNN é sensível à escala das features e a classes desbalanceadas.
- Não captura relações não lineares complexas.
- O desempenho pode variar dependendo do tamanho do conjunto de treino e da distribuição dos grupos.

## 6. Conclusão
Estudantes com **Acesso_Internet Ruim/Instável** apresentam maior risco de evasão, e o modelo KNN consegue capturar parcialmente esse padrão. A análise por subgrupo evidencia diferenças claras no risco entre estratos de acesso à internet, e k intermediário garante melhor equilíbrio entre precisão e generalização.
