Welcome to the Momentum wiki!
# Estratégia usando Indicador Técnico

## Implementação de Estratégia de Indicador Técnico em Python

### Instruções do Notebook

1. Os códigos e arquivos com dados usados nesse curso estão disponíveis para download na última seção do curso.
2. Você pode executar o notebook sequencialmente (uma célula de cada vez) pressionando `Shift + Enter`.
3. Enquanto uma célula está sendo executada, o símbolo `[*]` é mostrado à esquerda. Após a execução, o resultado aparecerá na célula abaixo.

Esse curso é baseado em versões específicas dos pacotes do Python. Você pode encontrar mais detalhes aqui:  
[Quantra Notebook](https://quantra.quantinsti.com/quantra-notebook).

---

## Indicadores Técnicos em uma Estratégia: o Maior Decil de Volatilidade

Neste notebook, você aplicará a análise técnica não em ações individuais ou índices de mercado, mas em uma carteira personalizada baseada nos **decil de volatilidade**.  
Isso significa dividir as ações de acordo com sua volatilidade em **10 subconjuntos iguais**. O **decil de maior volatilidade** será selecionado para a criação de uma estratégia de negociação.

### Objetivos:

- Aplicar o **indicador de média móvel** e o **indicador de breakout** para gerar sinais de negociação.
- Criar um **sinal de negociação exclusivo** mesclando os dois indicadores.
- Comparar o desempenho das três estratégias baseadas em indicadores.

### Após completar essa lição, você será capaz de:

1. **Ler os dados** de um arquivo CSV.
2. Usar **propriedades de data e hora**.
3. **Classificar as ações** de acordo com o desvio padrão de seus retornos diários.
4. Implementar **dois indicadores**: média móvel e indicador de breakout.
5. **Calcular os retornos** da estratégia.
6. **Traçar os retornos e drawdowns** da estratégia.

---

## Passos no Notebook

### 1. Ler os dados
Os dados de preço das ações do S&P500 estão armazenados no arquivo **CSV**.  
Para ler um arquivo CSV, use o método `read_csv` do **pandas**:

```python
import pandas as pd

# Ler os dados do arquivo CSV
data = pd.read_csv('caminho/para/arquivo.csv', index_col=0)

# Converter a data para formato datetime
data.index = pd.to_datetime(data.index)

# Calcular a variação percentual diária
data_pc = data.pct_change()
