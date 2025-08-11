# 📊 Previsão de Demanda de Produtos

## 📌 Contexto

Este projeto tem como objetivo prever a demanda de produtos de uma empresa de varejo, visando otimizar o gerenciamento de estoque, reduzir rupturas e minimizar excessos. O modelo é capaz de prever a demanda futura com base em dados históricos de vendas e pode ser utilizado para diversos SKUs, incluindo produtos novos (cold start).

---

## 🎯 Objetivos do Projeto

- ✅ Carregar e processar dados históricos de vendas
- ✅ Treinar e comparar pelo menos dois modelos preditivos
- ✅ Implementar técnicas para interpretação do modelo
- ✅ Avaliar os modelos utilizando métricas relevantes
- ✅ Gerar previsões para os próximos 7 dias
- 🎁 **Bônus:** Visualizar a demanda real vs. prevista
- 🎁 **Bônus:** Criar função para previsão de um SKU específico

---

## 📂 Estrutura dos Dados

### Arquivo: `vendas.csv`

| Coluna  | Tipo      | Descrição                                    |
|---------|-----------|----------------------------------------------|
| `sku`   | String    | Identificador único do produto               |
| `data`  | Date      | Data da venda (formato: AAAA-MM-DD)         |
| `vendas`| Integer   | Quantidade de unidades vendidas no dia       |

---

## ⚙️ Pipeline do Projeto

### 1. **Carregamento dos Dados**
```python
import pandas as pd
df = pd.read_csv('vendas.csv')
```

### 2. **Pré-processamento**
- Tratamento de valores ausentes
- Conversão de tipos e ordenação temporal
- Criação de lags e rolling features
- Divisão em treino e teste respeitando a ordem temporal

### 3. **Treinamento de Modelos**
- **Modelos utilizados:** RandomForestRegressor e XGBoost
- Ajuste de hiperparâmetros com Time Series Cross-Validation

### 4. **Interpretação do Modelo**
- Análise de importância de variáveis
- Implementação de SHAP values para explicabilidade

### 5. **Avaliação de Desempenho**
- **Métricas utilizadas:** MAE, RMSE, sMAPE
- Análise comparativa entre modelos

### 6. **Previsão e Visualização**
- Geração de previsões para 7 dias
- Gráficos comparativos: real vs. previsto

---

## 🛠 Tecnologias Utilizadas

| Tecnologia        | Versão     | Propósito                           |
|-------------------|------------|-------------------------------------|
| **Python**        | 3.x        | Linguagem principal                 |
| **Pandas**        | Latest     | Manipulação de dados                |
| **NumPy**         | Latest     | Computação numérica                 |
| **Scikit-learn**  | Latest     | Machine Learning                    |
| **XGBoost**       | Latest     | Algoritmo de boosting               |
| **Matplotlib**    | Latest     | Visualização básica                 |
| **Seaborn**       | Latest     | Visualização estatística            |
| **SHAP**          | Latest     | Interpretabilidade do modelo        |
| **Jupyter**       | Latest     | Ambiente de desenvolvimento         |

---

## 📈 Resultados Principais

### 🎯 Performance do Modelo
- **Melhoria de 38.2%** no erro médio
- **MAE:** 9.23 → 5.70
- **Cobertura:** Mais de 5.600 SKUs
- **Cold-start:** Suporte para produtos novos
- **Pipeline:** Simples manutenção e deploy

### 📊 Métricas de Avaliação
```
┌─────────────────┬──────────────┬──────────────┐
│ Métrica         │ Modelo Base  │ Modelo Final │
├─────────────────┼──────────────┼──────────────┤
│ MAE             │ 9.23         │ 5.70         │
│ RMSE            │ 15.42        │ 11.18        │
│ sMAPE           │ 23.4%        │ 18.7%        │
└─────────────────┴──────────────┴──────────────┘
```

---

## 🚀 Exemplo de Uso

### Previsão para SKU Específico
```python
# Prever próximos 7 dias para SKU específico
resultado = prever_por_sku("SKU123", dias=7)
print(resultado)

# Output esperado:
# {'sku': 'SKU123', 'previsoes': [45, 52, 38, 41, 49, 33, 37]}
```

### Visualização dos Resultados
```python
# Plotar comparação real vs previsto
plot_comparison(sku="SKU123", dias=30)
```

---

## 🔮 Melhorias Futuras

### 📈 Expansão de Features
- [ ] Inclusão de variáveis externas (feriados, promoções)
- [ ] Dados de estoque atual e preço
- [ ] Informações sazonais e tendências de mercado

### 🧠 Técnicas Avançadas
- [ ] Target Encoding / Hash Encoding para SKUs
- [ ] Bayesian Optimization para hiperparâmetros
- [ ] Ensemble methods e stacking

### 🏭 MLOps e Produção
- [ ] Pipeline de CI/CD automatizado
- [ ] Monitoramento de drift nos dados
- [ ] Sistema de retreinamento automático
- [ ] API para servir predições em tempo real

### 🔍 Análise de Dados
- [ ] Preenchimento automático de dias com vendas zero
- [ ] Análise de intermitência por categoria
- [ ] Segmentação avançada de produtos

---

## 📋 Pré-requisitos

### Instalação das Dependências
```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn shap jupyter
```

---

## 📜 Licença

Este projeto é de uso **acadêmico/demonstrativo**. 

⚠️ **Importante:** Ajuste e valide conforme suas necessidades antes de utilizar em ambiente de produção.

---

**⭐ Se este projeto foi útil para você, considere dar uma estrela!**