# Plain.md - Plano Técnico e Escolhas Arquiteturais

* **Tecnologias e Bibliotecas:**
    * Ambiente: Jupyter Notebook / Google Colab (Python 3.x).
    * Ingestão: `kagglehub` (API do Kaggle).
    * Processamento e Pipelines: `scikit-learn` (`Pipeline`, `KNNImputer`, `StandardScaler`, `GaussianNB`).
    * Balanceamento: `imblearn.over_sampling.SMOTE`.
    * Modelagem Avançada: `xgboost.XGBClassifier`.
* **Estratégia de Ingestão:**
    ```python
    import kagglehub
    path = kagglehub.dataset_download("adityakadiwal/water-potability")
    # O arquivo 'water_potability.csv' será lido a partir do path retornado
    ```
* **Mecânica Antivazamento (Anti-Data Leakage):**
    * A divisão `train_test_split` ocorre imediatamente após a carga do CSV.
    * O `KNNImputer` e o `StandardScaler` serão encapsulados dentro de um objeto `Pipeline` do Scikit-Learn.
    * O método `.fit()` será invocado apenas com os dados de treino. O conjunto de testes passará intacto até a chamada de `.predict()`, onde sofrerá apenas a transformação matemática baseada nas médias e vizinhanças calculadas no treino.
* **Tratamento de Falhas de Sensores:**
    * O Naive Bayes será protegido de quebras de execução estruturais por meio do imputador do pipeline.
    * O XGBoost será avaliado tanto por meio do pipeline tradicional quanto recebendo os nulos brutos (usando sua capacidade nativa de tratamento de dados esparsos), servindo como ponto de discussão para a resiliência do modelo.