# 📊 Análise Exploratória de Dados de Vendas

## 📌 Descrição
Este projeto realiza uma **Análise Exploratória de Dados (EDA)** sobre um conjunto de dados de vendas de uma empresa fictícia.  
O objetivo é identificar padrões de comportamento, sazonalidades e métricas de desempenho que possam apoiar decisões estratégicas.

## 🎯 Objetivos da Análise
- Identificar os **produtos mais vendidos**
- Analisar se existe **sazonalidade** (meses de pico de vendas)
- Calcular o **ticket médio por cliente**
- Listar os **principais países/regiões compradores**
- Verificar **correlação entre desconto e lucro**
- Analisar a **relação entre quantidade vendida e lucro**

## 🗂️ Estrutura do Projeto

```
projeto-eda-vendas/
├── data/
│   └── raw/                # Arquivo CSV utilizado
├── notebooks/
│   └── eda_vendas.ipynb    # Notebook com análises
├── assets/                # Gráficos e imagens geradas
├── requirements.txt        # Dependências
└── README.md               # Documentação
```

## 🔧 Ferramentas Utilizadas
- **Python 3.14+**
- **Pandas** – Manipulação de dados
- **Matplotlib / Seaborn** – Visualização de dados
- **Jupyter Notebook** – Documentação da análise

## 📊 Principais Insights

### Produtos Mais Vendidos
- **Produto 'Classic Cars'** foi o mais vendido, gerando **$3,919,615.66** de receita.
- Levando em consideração os 3 produtos mais vendidos, eles são responsáveis por **69.66%** da receita total.

![Produtos Mais Vendidos](assets/produtos_mais_vendidos.png)

---

### Sazonalidade
- Observa-se um pico de vendas entre **Outubro e Dezembro**, levando em consideração principalmente o mês de **Novembro** com o maior pico entre os meses, indicando assim, uma sazonalidade de fim de ano.
- Leva-se em consideração também os meses de **Março e Abril**, onde é registrado o menor pico de vendas. Vê-se uma oportunidade para uma possível campanha promocional.

![Sazonalidade de Vendas por Mês/Ano](assets/sazonalidade_vendas_mes_ano.png)

---

### Ticket Médio por Cliente
- Ticket médio geral: **$3,551.38**
- Cliente com maior ticket médio: **Super Scale Inc.**, tendo ele o valor de: **$4,674.83**
---

### Principais Mercados
- **Estados Unidos, Espanha e França** são os 3 maiores paises comprados, sendo assim responsáveis por mais de **60% das vendas**.

![Países com Maiores Vendas](assets/paises_maiores_vendas.png)

---

### Correlação entre Desconto e Lucro
- Correlação encontrada: **0.54**
- Conclusão: Uma correlação de 0.54 indica uma **correlação moderada positiva** entre Desconto e Lucro, ou seja, quando os Descontos aumentam, o Lucro tende a aumentar também, mas não de forma perfeita.

![Correlação entre Desconto e Lucro](assets/grafico_relacao_desconto_lucro.png)

---

### Quantidade Vendida vs. Lucro
- Correlação: **0.18**
- Uma correlação de 0.18 indica uma **correlação fraca positiva**, ou seja, existe uma tendência de aumento conjunto, mas ela é bem pequena e pode ser pouco relevante na prática. Conclui-se que aumentar a quantidade vendida não necessariamente leva a um aumento significativo no lucro.

![Relação entre Quantidade e Lucro](assets/grafico_relacao_qtd_lucro.png)

---

### Mapa de Correlação entre Variáveis

O gráfico abaixo apresenta um heatmap de correlação entre as principais variáveis numéricas do dataset:

- Vendas (SALES)
- Quantidade Vendida (QUANTITYORDERED)
- Preço Unitário (PRICEEACH)

![Mapa de Correlação](assets/mapa_relacao_variaveis.png)

### Análise
- Vendas x Quantidade Vendida:  
Existe uma forte correlação positiva, indicando que quanto maior a quantidade vendida, maior o valor total das vendas. Isso é esperado, pois o valor de vendas depende diretamente da quantidade.

- Vendas x Preço Unitário:  
Existe uma correlação moderada positiva, indicando que quanto maior o preço unitário, maior tende a ser o valor total das vendas. Isso sugere que produtos com preços mais altos contribuem de forma relevante para o faturamento, mesmo que possam ser vendidos em menor quantidade.

- Quantidade Vendida x Preço Unitário:  
Existe uma correlação praticamente nula, indicando que não há relação linear entre a quantidade vendida e o preço unitário dos produtos. Ou seja, vender mais ou menos unidades não está diretamente associado ao preço cobrado por unidade, sugerindo que produtos de diferentes preços são vendidos em volumes variados sem um padrão claro.

- Conclusão:  
Considerando que a base de dados é de vendas de veículos, a correlação praticamente nula entre quantidade vendida e preço unitário indica que veículos mais caros não necessariamente são vendidos em menor quantidade, e veículos mais baratos não são vendidos em maior volume. Isso sugere que fatores como marca, modelo, condições de financiamento, preferências do público e estratégias de vendas podem ter mais influência sobre o volume vendido do que apenas o preço do veículo. Portanto, o preço unitário, isoladamente, não é um bom preditor da quantidade de veículos vendidos nessa base.

---

## Próximos Passos
- Criar segmentação de clientes com **Clusterização (K-Means)** para entender perfis de compra.
- Construir um **dashboard interativo** em Power BI ou Looker Studio para acompanhamento em tempo real.
- Analisar **elasticidade de preço** para entender impacto de promoções.

## 📌 Como Reproduzir
```bash
git clone https://github.com/seu-usuario/projeto-eda-vendas.git
cd projeto-eda-vendas
pip install -r requirements.txt
jupyter notebook notebooks/eda_vendas.ipynb