📊 Previsão de Demanda de Produtos

📌 Contexto
Este projeto tem como objetivo prever a demanda de produtos de uma empresa de varejo, visando otimizar o gerenciamento de estoque, reduzir rupturas e minimizar excessos.
O modelo é capaz de prever a demanda futura com base em dados históricos de vendas e pode ser utilizado para diversos SKUs, incluindo produtos novos (cold start).

🎯 Objetivos do Projeto
Carregar e processar dados históricos de vendas.

Treinar e comparar pelo menos dois modelos preditivos.

Implementar técnicas para interpretação do modelo.

Avaliar os modelos utilizando métricas relevantes.

Gerar previsões para os próximos 7 dias.

(Bônus) Visualizar a demanda real vs. prevista.

(Bônus) Criar função para previsão de um SKU específico.

📂 Estrutura dos Dados (vendas.csv)
Coluna	Descrição
sku	Identificador único do produto
data	Data da venda (AAAA-MM-DD)
vendas	Quantidade de unidades vendidas no dia

⚙️ Pipeline do Projeto
Carregamento dos dados (pandas.read_csv).

Pré-processamento:

Tratamento de valores ausentes.

Conversão de tipos e ordenação temporal.

Criação de lags e rolling features.

Divisão em treino e teste respeitando a ordem temporal.

Treinamento de modelos:

Exemplo: RandomForestRegressor e XGBoost.

Ajuste de hiperparâmetros com Time Series Cross-Validation.

Interpretação do modelo:

Importância de variáveis.

SHAP values.

Avaliação de desempenho:

Métricas como MAE, RMSE, sMAPE.

Previsão para 7 dias usando o melhor modelo.

Visualização:

Gráficos comparando real vs previsto.

Função para previsão por SKU:

python
Copiar
Editar
prever_por_sku(sku_id: str, dias: int = 7)
🛠 Tecnologias Utilizadas
Python 3.x

Pandas / NumPy

Scikit-learn

Matplotlib / Seaborn

XGBoost

SHAP

Jupyter Notebook

📈 Resultados Principais
Melhora de 38.2% no erro médio (MAE: 9.23 → 5.70).

Modelo robusto para mais de 5.600 SKUs.

Suporte a cold-start (produtos novos).

Pipeline simples de manutenção.

🚀 Melhorias Futuras
Inclusão de variáveis externas (feriados, promoções, estoque atual).

Técnicas avançadas de encoding para SKUs (Target / Hash Encoding).

Otimização de hiperparâmetros com Bayesian Optimization.

Automação do monitoramento e retraining com MLOps.

Preenchimento de dias com vendas zero para capturar melhor a intermitência.

📊 Exemplo de Uso
python
Copiar
Editar
# Prever próximos 7 dias para SKU específico
prever_por_sku("SKU123", dias=7)
📜 Licença
Este projeto é de uso acadêmico/demonstrativo. Ajuste conforme sua necessidade antes de usar em produção.