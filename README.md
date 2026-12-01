# Retail Sales Analysis

Análise de desempenho comercial, impacto de descontos e rentabilidade por categoria e canal de venda (**Online** vs. **Loja Física**) no varejo, utilizando Python (Pandas e Matplotlib) no Google Colab.

## Tratamento dos Dados
* Remoção de registros duplicados (`O005` e `O018`) para evitar distorção no faturamento e no lucro.
* Preenchimento dos valores ausentes em `discount_pct` (`O010` e `O020`) com `0` (sem desconto) antes do cálculo de receita líquida, lucro e margem.

## Principais Resultados
* **Eletrônicos (Motor de Lucro):** mesmo apresentando a menor margem percentual entre as categorias, representou cerca de **48% do lucro total** do período pelo alto valor agregado.
* **Acessórios e Demais Categorias:** possuem margens percentuais mais elevadas (com destaque para **Acessórios**), mas menor participação no volume financeiro total.
* **Online vs. Loja Física:** o canal **Online** teve maior volume bruto, mas os descontos aplicados aproximaram sua receita líquida e margem das da **Loja Física**.

## Recomendações de Negócio
* **Otimizar a margem em Eletrônicos:** negociar melhores condições com fornecedores ou ajustar custos operacionais da categoria — como ela concentra quase metade do lucro, qualquer ganho percentual na margem gera impacto relevante no resultado final.
* **Escalar vendas em Acessórios e categorias de alta margem:** promover campanhas, kits e ofertas promocionais aproveitando a folga de margem desses produtos para aumentar o giro e o ticket médio.
* **Substituir parte dos descontos diretos no Online por benefícios:** manter a atratividade do canal digital com vantagens de menor impacto na margem (como frete grátis acima de determinado valor, cashback para próxima compra ou brindes) em vez de depender apenas de cortes no preço.
