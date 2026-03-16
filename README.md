
# Sistema de Trading Quantitativo com IA

Projeto de **finanças quantitativas** inspirado em métodos usados por fundos quantitativos.

Este projeto demonstra como construir um pipeline completo de pesquisa quantitativa utilizando Python.

---

# Objetivo

Criar um sistema que:

- coleta dados de mercado
- cria fatores quantitativos
- usa machine learning para prever movimentos do mercado
- executa backtests de estratégias
- visualiza resultados em um dashboard

---

# Estrutura do Projeto

```
quant-ai-trading-system

data/
coleta de dados de mercado

factors/
criação de fatores quantitativos

models/
modelos de machine learning

backtest/
simulação de estratégia

dashboard/
visualização dos resultados
```

---

# Técnicas de Finanças Quantitativas

O projeto utiliza conceitos comuns em trading quantitativo.

## Momentum

Momentum mede a tendência do preço.

R = (Pt - Pt-n) / Pt-n

## Volatilidade

Estimada como o desvio padrão dos retornos.

## Machine Learning

Um modelo **Random Forest** é utilizado para prever a direção do próximo retorno.

---

# Instalação

Clone o repositório:

```
git clone https://github.com/seuusuario/quant-ai-trading-system
```

Instale as dependências:

```
pip install -r requirements.txt
```

---

# Executar o Dashboard

```
streamlit run dashboard/app.py
```

O dashboard mostrará a curva de capital da estratégia.

---

# Melhorias Futuras

- otimização de portfólio
- múltiplos ativos
- detecção de regimes de mercado
- reinforcement learning
- descoberta automática de fatores

---

# Aviso

Este projeto é apenas para **fins educacionais e pesquisa**.
Não constitui recomendação de investimento.
