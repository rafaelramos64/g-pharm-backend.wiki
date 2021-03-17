# Requisitos funcionais

## Visão do administrador.
1. Incluir, visualizar, atualizar e excluir medicamentos (CRUD);
   * Um produto deve ter id, nome, tarja, valor de compra e valor de venda.
2. Vendas totais (Valor total, ticket médio e unidades vendidas);
   * Relatório de vendas.
3. Vendas por vendedor (Valor total, ticket médio e unidades vendidas) - organizadas em ranking;
   * A consulta deverá retornar os valores acima, a partir do nome do vendedor no ranking.
## Visão do vendedor.
4. Cadastrar e cancelar vendas de medicamentos;
   * Em uma venda, devem-se ser cadastrados o nome do vendedor, valor da venda (somatório dos medicamentos) e a data da venda.
5. Visualizar medicamentos disponíveis;
   * A consulta deverá retornar os medicamentos e o valor deles.
6. Visualizar sua posição no ranking;
   * A consulta deverá retornar o ranking dos vendedores com maior número de vendas.
7. Visualizar suas vendas (Valor total, ticket médio e unidades vendidas)
   * A consulta deverá retornar os valores acima, a partir do nome do vendedor no ranking (somente suas próprias vendas).
