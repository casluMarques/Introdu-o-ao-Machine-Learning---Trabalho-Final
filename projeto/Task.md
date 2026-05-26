# Task.md - Cronograma de Tarefas Atômicas e Test-Driven Structure

1.  **Infraestrutura de Dados:**
    * [ ] Instalar e configurar a biblioteca `kagglehub`.
    * [ ] Criar célula no Notebook para baixar o dataset `adityakadiwal/water-potability` e instanciar o DataFrame.
2.  **Preparação de Cenários (Divisão Sem Vazamento):**
    * [ ] Executar `train_test_split` com `random_state` fixado.
    * [ ] *Validação:* Verificar se as dimensões das matrizes de treino e teste estão corretas antes de qualquer imputação.
3.  **Construção do Pipeline de Virtual Sensing:**
    * [ ] Construir o objeto `Pipeline` contendo `KNNImputer` e `StandardScaler`.
    * [ ] Acoplar o `SMOTE` no fluxo de balanceamento (aplicando exclusivamente ao conjunto de treino).
    * [ ] *Teste de Quebra:* Passar os dados de teste contendo nulos brutos para o pipeline e garantir que o método `predict` resolva a imputação sem disparar erros de execução.
4.  **Desenvolvimento dos Modelos e Engenharia:**
    * [ ] Treinar o baseline Gaussian Naive Bayes dentro do pipeline protegido.
    * [ ] Criar colunas de interação química (ex: multiplicação e razão entre pH e minerais) no conjunto de treino e validar impacto no Naive Bayes.
    * [ ] Treinar o estimador XGBoost.
5.  **Otimização de Limiares e Métricas:**
    * [ ] Extrair probabilidades preditivas das amostras de teste.
    * [ ] Implementar rotina para varredura de Threshold (de 0.5 a 0.95), selecionando o ponto ideal que maximize a métrica $F_{0.5}$ e a Precisão da classe 1.
6.  **Geração das Evidências Visuais:**
    * [ ] Gerar os gráficos das curvas PR-AUC sobrepondo as três abordagens.
    * [ ] Plotar Matrizes de Confusão relativas ao threshold ajustado.