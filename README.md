# Análise e Previsão de Churn de Clientes

Este projeto analisa os dados de clientes de uma empresa de telecomunicações, identificando fatores que levam ao churn (cancelamento de serviço) e desenvolvendo modelos preditivos para antecipar quais clientes têm maior probabilidade de cancelar. O foco está na interpretação dos resultados e aplicação de estratégias para retenção.

## 📊 Visão Geral do Projeto

O fluxo do projeto está dividido em etapas clássicas de Machine Learning, com explicações práticas de cada passo:

1. **Extração de Dados**: Carregamento inicial do dataset do Google Drive.
2. **Preparação dos Dados**: Limpeza, agrupamento de categorias ("No" e "No internet service"), tratamento de valores nulos, engenharia de features e codificação one-hot das variáveis categóricas.
3. **Análise Exploratória de Dados (EDA)**: Visualização de correlações entre variáveis e filtragem de correlações relevantes com heatmap limpo.
4. **Verificação de Multicolinearidade**: Aplicação e análise do VIF (Variance Inflation Factor) para garantir robustez do modelo e eliminar redundâncias.
5. **Balanceamento de Classes**: Uso do SMOTE para equilibrar a base dos dados de treino.
6. **Modelagem Preditiva**: Treinamento, avaliação e comparação de modelos de Regressão Logística e Random Forest, detalhando métricas de acurácia, F1-score e ROC AUC.
7. **Conclusão e Estratégias de Retenção**: Interpretação dos principais fatores para churn e sugestões para retenção de clientes.

## 🚀 Tecnologias Utilizadas

- Python (Google Colab)
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Scikit-learn

## ⚙️ Como Executar o Projeto

1. **Clone o Repositório:**
    ```
    git clone git@github.com:SergioBurlamaK/telecom-churn-insights-pt2.git
    cd telecom-churn-insights-pt2
    ```
    (Alternativamente, baixe o arquivo `.ipynb` e o `.csv` diretamente.)

2. **Abra o Notebook no Google Colab:**
    - Vá para [Google Colab](https://colab.research.google.com/).
    - File > Upload notebook e selecione `churn2.ipynb`.

3. **Baixe o Dataset:**
    - O notebook espera o arquivo `df_limpo.csv` em `/content/drive/MyDrive/df_limpo.csv`. Certifique-se de montar o Google Drive (já automatizado no início do notebook). Caso o caminho seja diferente, ajuste no código.

4. **Execute as Células:**
    - Execute as células seguindo as seções:
        - Extração: Monta o Drive e carrega os dados.
        - Transformação: Realiza limpeza, agrupamento e codificação.
        - EDA: Visualiza distribuíções, correlações, heatmaps e VIF.
        - Modelagem: Balanceamento (SMOTE), split dos dados, normalização/padronização, treinamento e avaliação dos modelos.

## 📌 Etapas Detalhadas

### １．Extração
- Montagem do Google Drive e leitura do arquivo CSV.
- Visualização inicial das primeiras linhas e colunas via `head()` e `columns`.
- Inspeção dos tipos de dados e valores ausentes via `info()`.

### ２．Preparação dos Dados
- **Remoção de Colunas Irrelevantes:** `customerID` é excluída para evitar overfitting.
- **Agrupamento de Categorias:** "No internet service" e "No" unificados para evitar redundância e multicolinearidade, tornando variáveis binárias (Yes/No).
- **Codificação One-Hot:** Uso de `get_dummies()` com `drop_first=True`.
- **Tratamento de Valores Nulos:** Remoção de linhas com nulos nas colunas `Total.Day` e `account.Charges.Total`, evitando distorções pelos pequenos números de registros afetados.
- **Normalização:** Colunas numéricas são normalizadas com `MinMaxScaler` para garantir escala uniforme.

### ３．Análise Exploratória e Correlação
- Utilização de Heatmaps filtrados por limiar de correlação (≥0.2 ou ≤-0.2) e máscara do triângulo superior para facilitar a leitura.
- Principais variáveis correlacionadas com churn: tipo de internet, método de pagamento, contrato, tempo de permanência.

### ４．Análise de Multicolinearidade
- Cálculo do VIF, destacando variáveis redundantes e recomendando exclusão ou uso de encoding adequado.
- Multicolinearidade crítica removida, permanecendo apenas dependências conhecidas (custos mensais vs. total).

### ５．Modelagem Preditiva
- **Balanceamento com SMOTE:** Aumento da classe minoritária para evitar viés nos modelos.
- **Regressão Logística:** Modelo interpretável, acurácia em torno de 80%, bom F1-score e ROC AUC.
- **Random Forest:** Mais robusto, melhor capacidade preditiva para interações complexas, acurácia cerca de 78%.

### ６．Principais Fatores para Churn
- Tipo de internet, método de pagamento, duração do contrato, tempo de permanência, e custos mensais são determinantes e suportam insights práticos para retenção.

### ７．Recomendações de Retenção
- Ofertas personalizadas para clientes de fibra ótica e grandes custos mensais.
- Incentivo a contratos longos.
- Monitoramento de métodos de pagamento.
- Programas de fidelidade para clientes antigos.

## 🤝 Contribuição

Sinta-se à vontade para fazer fork, sugerir melhorias, relatar problemas ou propor novas ideias.

## 👨‍💻 Autor

|  |  |
|--|--|
| ✨ **Nome** | Sergio Burlamaqui |
| 📌 **GitHub** | [![GitHub](https://img.shields.io/badge/-SergioBurlamaK-181717?style=flat&logo=github&logoColor=white)](https://github.com/SergioBurlamaK) |
| 📧 **E-mail** | [![Outlook](https://img.shields.io/badge/-sergio_o.b_junior@hotmail.com-0078D4?style=flat&logo=microsoft-outlook&logoColor=white)](mailto:sergio_o.b_junior@hotmail.com) |
| 💼 **LinkedIn** | [![LinkedIn](https://img.shields.io/badge/-Sergio_Burlamaqui-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sergioburlamaqui/) |

---