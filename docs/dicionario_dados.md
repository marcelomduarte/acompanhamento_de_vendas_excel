# 📚 Dicionário de Dados

| Campo              | Tipo de Dado        | Exemplo                | Descrição                                                                 |
|--------------------|---------------------|------------------------|---------------------------------------------------------------------------|
| **loja**           | Texto (String)      | Loja01 / Loja02        | Identificador da loja onde ocorreu a venda.                               |
| **tipo**           | Texto (String)      | Matriz / Filial        | Tipo da loja (Matriz ou Filial).                                          |
| **cidade**         | Texto (String)      | Macaé / Belo Horizonte | Cidade onde a loja está localizada.                                       |
| **nome_vendedor**  | Texto (String)      | Maria das Graças       | Nome do vendedor responsável pela transação.                              |
| **preco_unitario** | Numérico (Moeda)    | 3000 / 200             | Preço unitário do produto vendido.                                        |
| **qtde**           | Numérico (Inteiro)  | 1 / 2 / 3              | Quantidade de itens vendidos na transação.                                |
| **data_venda**     | Data                | 10/06/2020             | Data em que ocorreu a venda.                                              |
| **faturamento**    | Numérico (Moeda)    | 3800 / 600             | Valor total da venda (`preco_unitario * qtde`).                           |
| **descricao_produto** | Texto (String)   | Sofá / Liquidificador  | Nome do produto vendido.                                                  |
| **categoria**      | Texto (String)      | Eletrônico / Móveis    | Categoria do produto vendido.                                             |
| **ano**            | Numérico (Inteiro)  | 2019 / 2020            | Ano da venda. (Derivado de `data_venda`)                                  |
| **nome_dia**       | Texto (String)      | domingo / quarta-feira | Nome do dia da semana da venda. (Derivado de `data_venda`)                |
