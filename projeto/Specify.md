# Specify.md - Especificação Funcional

* **Objetivo:** Implementar um ecossistema preditivo em um Notebook Python que determine a potabilidade da água, servindo como uma camada de redundância inteligente (Virtual Sensing) frente à inatividade ou leitura nula de sensores de campo.
* **Origem dos Dados:** Consumo automatizado do "Water Quality Dataset" hospedado no Kaggle via API de download direto.
* **Abordagem do Problema Operacional:**
    * Tratar os registros nulos contidos no conjunto de testes como uma simulação fiel de falhas mecânicas e eletrônicas de sensores físicos.
    * Validar a capacidade do sistema de processar e limpar esses dados em tempo de execução sem interromper a rotina de monitoramento.
* **Comparações de Inteligência:**
    * Avaliar o comportamento limitante do algoritmo Gaussian Naive Bayes puro diante da ausência de dados e da incapacidade de correlacionar variáveis (Efeito Coquetel).
    * Testar a mitigação dessa falha através da engenharia manual de atributos químicos combinados.
    * Demonstrar a superioridade e a resiliência a nulos do modelo XGBoost ao mapear relações multidimensionais intrínsecas automaticamente.