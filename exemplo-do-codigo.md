# 📌 Instalar dependências necessárias (se estiver rodando no Colab)
!pip install yfinance

# 📌 Importação das bibliotecas necessárias
import pandas as pd
import numpy as np
import yfinance as yf
import matplotlib.pyplot as plt

# 📌 Carregar os dados das ações do S&P500 (Exemplo: usando Yahoo Finance)
tickers = ["AAPL", "MSFT", "GOOGL", "AMZN", "TSLA", "NVDA", "META", "NFLX", "AMD", "IBM"]
data = yf.download(tickers, start="2018-01-01", end="2023-12-31")["Adj Close"]

# 📌 Converter o índice para datetime
data.index = pd.to_datetime(data.index)

# 📌 Calcular os retornos diários (%)
data_pc = data.pct_change()

# 📌 Calcular volatilidade (desvio padrão anualizado)
data_std = data_pc.std() * (252**0.5) * 100

# 📌 Selecionar o decil superior de volatilidade (top 10%)
top_decile = data_std.sort_values(ascending=False).head(int(len(data_std) * 0.1))
selected_stocks = top_decile.index

# 📌 Criar um portfólio com as ações mais voláteis
stock_data = data[selected_stocks]
stock_data_pc = stock_data.pct_change()

# 📌 Criar DataFrame do portfólio com retorno médio diário
portfolio = pd.DataFrame()
portfolio["returns"] = stock_data_pc.mean(axis=1)
portfolio["value"] = (portfolio["returns"] + 1).cumprod()

# 📌 Função para estratégia de Média Móvel (SMA 10)
def get_strategy_returns_sma(portfolio):
    portfolio = portfolio.copy()
    portfolio["sma10"] = portfolio.value.rolling(window=10).mean()
    portfolio["signal"] = np.where(portfolio.value > portfolio.sma10, 1, 0)
    portfolio["str_returns"] = portfolio["returns"].shift(-1) * portfolio["signal"]
    return portfolio

# 📌 Função para estratégia de Breakout de 3 dias
def get_strategy_returns_breakout(portfolio):
    portfolio = portfolio.copy()
    portfolio["high"] = portfolio.value.rolling(window=3).max()
    portfolio["signal"] = np.where(portfolio.value >= portfolio.high, 1, 0)
    portfolio["str_returns"] = portfolio["returns"].shift(-1) * portfolio["signal"]
    return portfolio

# 📌 Função para estratégia combinada (SMA 10 + Breakout)
def get_strategy_returns_sma_breakout(portfolio):
    portfolio = portfolio.copy()
    sma10 = portfolio.value > portfolio.value.rolling(window=10).mean()
    breakout = portfolio.value >= portfolio.value.rolling(window=3).max()
    portfolio["signal"] = np.where(sma10 & breakout, 1, 0)
    portfolio["str_returns"] = portfolio["returns"].shift(-1) * portfolio["signal"]
    return portfolio

# 📌 Aplicar estratégias
portfolio_sma = get_strategy_returns_sma(portfolio)
portfolio_breakout = get_strategy_returns_breakout(portfolio)
portfolio_combined = get_strategy_returns_sma_breakout(portfolio)

# 📌 Calcular retornos cumulativos
portfolio["cum_returns"] = (portfolio["returns"] + 1).cumprod()
portfolio_sma["cum_str_returns"] = (portfolio_sma["str_returns"] + 1).cumprod()
portfolio_breakout["cum_str_returns"] = (portfolio_breakout["str_returns"] + 1).cumprod()
portfolio_combined["cum_str_returns"] = (portfolio_combined["str_returns"] + 1).cumprod()

# 📌 Gráfico comparando as estratégias
plt.figure(figsize=(12,6))
plt.plot(portfolio.index, portfolio["cum_returns"], label="Portfólio Original", color="black", linestyle="--")
plt.plot(portfolio_sma.index, portfolio_sma["cum_str_returns"], label="SMA 10", color="blue")
plt.plot(portfolio_breakout.index, portfolio_breakout["cum_str_returns"], label="Breakout 3 Dias", color="red")
plt.plot(portfolio_combined.index, portfolio_combined["cum_str_returns"], label="SMA 10 + Breakout", color="green")
plt.legend()
plt.title("Comparação de Estratégias - Retorno Cumulativo")
plt.xlabel("Data")
plt.ylabel("Retorno Cumulativo")
plt.grid()
plt.show()



O que mais você pode testar?
📌 Alterar os tickers das ações para testar outros ativos.
📌 Mudar os períodos da SMA (ex: SMA 20, SMA 50).
📌 Testar outras abordagens de Breakout (ex: 5 dias, 10 dias).
📌 Adicionar outros indicadores (ex: RSI, MACD, Bollinger Bands).
