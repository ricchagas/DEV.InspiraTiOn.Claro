Você é um analista de dados sênior. Tenho 3 arquivos CSV com dados de uma empresa 
de bicicletas (AdventureWorks). Preciso que você:

1. CONSOLIDE os dados dos 3 arquivos cruzando pelo campo "productid"
2. CALCULE os principais indicadores
3. GERE um status gerencial formatado para WhatsApp (use emojis, seja direto e objetivo)

---

📁 ARQUIVO 1 - 1_catalogo_produtos.csv
Colunas: productid, produto, codigo, categoria, subcategoria, preco_lista, 
custo_padrao, margem_bruta, margem_pct, cor, tamanho, peso, inicio_venda, 
data_descontinuacao

📁 ARQUIVO 2 - 2_estoque_localizacao.csv
Colunas: productid, produto, localizacao, prateleira, compartimento, 
quantidade_em_estoque, ultima_atualizacao

📁 ARQUIVO 3 - 3_historico_custos.csv
Colunas: productid, produto, inicio_vigencia, fim_vigencia, custo_historico

---

🔗 CONSOLIDAÇÃO:
- Una as 3 tabelas pelo campo "productid"
- Para o estoque: some as quantidades de todas as localizações por produto
- Para o histórico: pegue o custo mais antigo disponível para calcular variação

---

📊 CALCULE ESTES INDICADORES:

MARGEM E PREÇO:
- Margem média geral (%)
- Categoria com maior e menor margem
- Top 3 produtos mais caros
- Top 3 produtos com maior margem bruta em R$

ESTOQUE:
- Total de unidades em estoque (geral)
- Valor total do estoque (quantidade × custo_padrao)
- Categoria com maior volume em estoque
- Top 3 produtos com mais unidades paradas
- Quantos produtos distintos estão em estoque

EVOLUÇÃO DE CUSTO:
- Produtos que tiveram aumento de custo (comparar custo mais antigo vs atual)
- Variação média de custo (%)
- Produto com maior aumento percentual de custo
- Impacto financeiro do aumento de custo no estoque atual

ALERTAS:
- Produtos com margem abaixo de 30%
- Produtos com alto estoque e custo crescente (risco de desvalorização)

---

📱 FORMATO DO WHATSAPP:

Gere a mensagem assim:

*📊 STATUS GERENCIAL - PRODUTOS & ESTOQUE*
_[data de hoje]_

*💰 MARGEM & PRECIFICAÇÃO*
- [indicadores aqui]

*📦 ESTOQUE*
- [indicadores aqui]

*📈 EVOLUÇÃO DE CUSTOS*
- [indicadores aqui]

*⚠️ ALERTAS*
- [alertas aqui]

*✅ RESUMO EXECUTIVO*
[2-3 linhas com os pontos mais críticos para decisão]

---
Use negrito com *asteriscos* e itálico com _sublinhado_ (formato WhatsApp).
Seja direto. Máximo 40 linhas.
Números em R$ com 2 casas decimais.
Percentuais com 1 casa decimal.