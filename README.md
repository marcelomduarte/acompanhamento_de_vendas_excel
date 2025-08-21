# 📊 Projeto de Análise de Vendas

![Dashboard](./assets/dashboard.png)

[![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://www.microsoft.com/excel) [![Power Query](https://img.shields.io/badge/Power_Query-F2C811?style=for-the-badge&logo=power-bi&logoColor=black)](https://powerquery.microsoft.com/)


## 🎯 Visão Geral

Automação completa do processo de análise de vendas para a rede **EmpowerStore**. Transforma dados brutos em insights acionáveis através de ETL automatizado e dashboards interativos.

### Desafios Enfrentados

- 3 dias para consolidar dados de vendas
- 3 analistas trabalhando manualmente
- Dados inconsistentes entre filiais
- Escalabilidade limitada para novas unidades

## 📊 KPIs de Negócio Analisados

### Indicadores Financeiros

| Métrica | Valor | Insight |
|---------|-------|---------|
| **Faturamento Total** | R$ 2.037.580 | Volume anual consolidado |
| **Total de Pedidos** | 974 transações | Base robusta de vendas |
| **Matriz vs Filiais** | 28,5% vs 71,5% | Distribuição de vendas |

### Performance por Categoria

| Categoria | Valor | Participação |
|-----------|-------|--------------|
| **Eletrônicos** | R$ 820.800 | 40,3% do faturamento |
| **Móveis** | R$ 634.640 | 31,1% do faturamento |
| **Eletrodomésticos** | R$ 582.140 | 28,6% do faturamento |

### Top Produtos - Análise Pareto (80/20)

| Produto | Faturamento | % Acumulado |
|---------|-------------|-------------|
| **Cama Box** | R$ 330.400 | 16,22% |
| **Televisão** | R$ 311.500 | 31,50% |
| **Máquina Lavar Roupa** | R$ 276.000 | 45,05% |
| **Notebook** | R$ 198.000 | 54,77% |
| **Smartphone** | R$ 169.500 | 63,08% |
| **Sofá** | R$ 136.800 | 69,80% |
| **Guarda Roupa** | R$ 129.000 | 76,13% |
| **Tablet** | R$ 95.000 | 80,79% |
| **Outros (12 produtos)** | R$ 391.380 | 100% |

**Insight:** Os **8 principais produtos** representam **80,79%** do faturamento, evidenciando oportunidades de otimização no portfólio de produtos.

### Top Vendedores por Loja

| Loja | Vendedor | Faturamento |
|------|----------|-------------|
| **Loja01** (Matriz) | José Maria | R$ 209.280 |
| **Loja02** (Filial) | Marta Cury | R$ 278.350 |
| **Loja03** (Filial) | Marcos Coelho | R$ 300.100 |

### Performance por Unidade

| Loja | Faturamento | Pedidos | Ticket Médio |
|------|-------------|---------|--------------|
| **Loja01** (Matriz) | R$ 581.600 | 331 | R$ 1.757 |
| **Loja02** (Filial) | R$ 755.510 | 328 | R$ 2.303 |
| **Loja03** (Filial) | R$ 700.470 | 315 | R$ 2.223 |

## 🚀 Resultados da Implementação

| Métrica Técnica | Antes | Depois | Melhoria |
|-----------------|-------|--------|----------|
| **Tempo de Processamento** | 3 dias | 1 dia | 66% redução |
| **Horas Semanais da Equipe** | 24h | 8h | 16h economizadas |
| **Capacidade de Lojas** | 3 lojas | 6 lojas | 100% ↑ |
| **Frequência de Relatórios** | Semanal | Diário | De semanal para diário |


## 📊 Arquitetura da Solução

```mermaid
graph LR
    subgraph Input ["📥 DADOS DE ENTRADA"]
        A["🏢 Loja 1<br/>Matriz - Macaé<br/>💼 data_base_loja1.xlsx"]
        B["🏢 Loja 2<br/>Filial - BH<br/>💼 data_base_loja2.xlsx"]
        C["🏢 Loja 3<br/>Filial - Vitória<br/>💼 data_base_loja3.xlsx"]
        D["📦 Produtos<br/>Categorias<br/>💼 data_base_produtos.csv"]
    end
    
    subgraph ETL ["⚙️ ETL"]
        E["🔧 Power Query<br/>Extração<br/>Transformação<br/>Carregamento"]
        F[💎 Dados Consolidados]
    end
    
    subgraph Output ["📈 RESULTADOS"]
        G[📊 Dashboard]
        H[📋 Tabelas Dinâmicas]
    end
    
    A --> E
    B --> E
    C --> E
    D --> E
    E --> F
    F --> G
    F --> H

    %% Grupos com bordas mais suaves
    style Input fill:#F8FFFE,stroke:#34495E,stroke-width:2px,color:#2C3E50
    style ETL fill:#FFF8E7,stroke:#E67E22,stroke-width:2px,color:#D35400
    style Output fill:#F0F8FF,stroke:#3498DB,stroke-width:2px,color:#1565C0
    
    %% Dados de entrada em cinza neutro
    style A fill:#7F8C8D,stroke:#5D6D7E,stroke-width:2px,color:#FFFFFF
    style B fill:#7F8C8D,stroke:#5D6D7E,stroke-width:2px,color:#FFFFFF
    style C fill:#7F8C8D,stroke:#5D6D7E,stroke-width:2px,color:#FFFFFF
    style D fill:#7F8C8D,stroke:#5D6D7E,stroke-width:2px,color:#FFFFFF
    
    %% Processamento em laranja vibrante
    style E fill:#E67E22,stroke:#D35400,stroke-width:3px,color:#FFFFFF
    style F fill:#F39C12,stroke:#E67E22,stroke-width:3px,color:#FFFFFF
    
    %% Saídas em tons de azul e verde
    style G fill:#2E86C1,stroke:#1B4F72,stroke-width:3px,color:#FFFFFF
    style H fill:#27AE60,stroke:#229954,stroke-width:3px,color:#FFFFFF
```

## 📁 Estrutura do Projeto

```text
acompanhamento_de_vendas_excel/
│
├── data/
│   └── raw/                         # Dados brutos
│       ├── lojas/
│       │   ├── data_base_loja1.xlsx
│       │   ├── data_base_loja2.xlsx
│       │   └── data_base_loja3.xlsx
│       └── data_base_produtos.csv
│
├── reports/                         # Relatórios
│   └── gestao_vendas_v1.xlsx
│
├── assets/                          # Recursos visuais
│   ├── dashboard.png
│   └── template_vendas.xlsx
│
├── docs/                            # Documentação
│   └── dicionario_dados.md
│
└── README.md
```

## 📚 Documentação dos Dados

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
