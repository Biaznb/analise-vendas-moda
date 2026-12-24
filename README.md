# Análise de vendas de moda: o que produzir em cada estação?

## O problema
Uma marca de moda fictícia com 3 lojas precisa decidir **quais categorias produzir em cada estação**. Produzir demais gera estoque parado, e produzir de menos perde venda.

## O que fiz
1. **Dados:** gerei com Python (pandas) 1.836 vendas simuladas de 2025, com sazonalidade (jaquetas vendem menos no verão, vestidos menos no inverno).
2. **Banco transacional:** guardei produtos, lojas e vendas em SQLite.
3. **Modelo dimensional (estrela):** criei a tabela fato `fato_vendas` (quantidade, receita, lucro) e as dimensões `dim_produto`, `dim_loja` e `dim_tempo` (com estação do ano).
4. **SQL:** consultas com JOIN, GROUP BY e ORDER BY para somar as vendas por estação e categoria.

## O que descobri
- Jaquetas venderam **40 unidades no Verão** contra **262 na Primavera**.
- Vestidos venderam **47 unidades no Inverno**, contra 118 na Primavera.
- Recomendação: reduzir a produção de jaquetas no verão e antecipar a produção para a primavera.

## Limitações
- Os dados são **simulados**, não vêm de uma operação real.
- A estação foi definida só pelo mês, de forma simplificada.
- Categorias com mais modelos vendem mais no total, então a comparação mais justa é da mesma categoria entre estações.
- Por serem dados simulados, a Jaqueta aparece forte também na Primavera. Em dados reais, eu validaria esse padrão antes de decidir a produção.

## Ferramentas
Python, pandas, SQLite, SQL, Google Colab.

## Contexto
Projeto feito para praticar SQL, modelagem dimensional e Python, aproveitando minha experiência em desenvolvimento de produto e pesquisa de tendências na moda.
