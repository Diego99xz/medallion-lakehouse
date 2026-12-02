# Medallion Lakehouse

Projeto educacional de Engenharia de Dados que demonstra um pipeline simples com a arquitetura Medallion e DuckDB.

## Objetivo

Demonstrar o fluxo de ingestão, tratamento e refinamento de dados em um lakehouse didático, utilizando Python, Pandas, SQL e Jupyter Notebook.

O projeto preserva os dados brutos da pasta `landing`, cria uma tabela Bronze com os registros de origem, uma tabela Silver com os dados padronizados e uma dimensão Gold pronta para análise.

## Arquitetura Medallion

```mermaid
flowchart LR
    A[Arquivos CSV<br/>landing] --> B[01_ingestao.ipynb]
    B --> C[(bronze_z0019)]
    C --> D[02_enriquecimento.ipynb]
    D --> E[(produtos)]
    E --> F[03_refinamento.ipynb]
    F --> G[(dim_produtos)]
```

## Tecnologias utilizadas

- Python
- Pandas
- SQL
- DuckDB
- Jupyter Notebook

## Estrutura do projeto

```text
medallion-lakehouse/
├── landing/
│   ├── z0019_1.csv
│   └── z0019_2.csv
├── scripts/
│   ├── 01_ingestao.ipynb
│   ├── 02_enriquecimento.ipynb
│   ├── 03_refinamento.ipynb
│   └── dados_duckdb.db
├── .gitignore
├── requirements.txt
└── README.md
```

## Camadas de dados

### Bronze

A tabela `bronze_z0019` recebe os registros dos arquivos CSV sem alteração das regras de negócio.

- Inclui `nome_arquivo`, para identificar a origem.
- Inclui `data_ingestao`, para registrar o momento da carga.
- Preserva as colunas originais: `NATBR`, `MAKTX`, `WERKS`, `MAINS` e `LABST`.

### Silver

A tabela `produtos` contém os dados enriquecidos e padronizados.

- Seleciona registros a partir de 11/01/2025.
- Mantém apenas o registro mais recente de cada `NATBR`.
- Renomeia as colunas para `id`, `nm_produto`, `id_categoria`, `id_fornecedor` e `vl_preco`.

### Gold

A tabela `dim_produtos` representa a dimensão final utilizada para consulta.

- `id_produto`: identificador do produto.
- `nm_produto`: descrição do produto.
- `vl_produto`: maior preço preservado pelo refinamento.

## Pré-requisitos

- Python 3.10 ou superior
- Jupyter Notebook
- Pip

## Instalação

Crie e ative um ambiente virtual:

```powershell
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
```

Instale as dependências:

```powershell
pip install -r requirements.txt
```

## Execução

Abra o Jupyter pelo diretório raiz:

```powershell
jupyter notebook
```

Execute os notebooks nesta ordem:

1. `scripts/01_ingestao.ipynb`
2. `scripts/02_enriquecimento.ipynb`
3. `scripts/03_refinamento.ipynb`

Cada notebook pode ser executado pela opção **Run All Cells**. As tabelas derivadas são recriadas durante a execução, permitindo repetir o fluxo sem acumular registros duplicados.

## Resultado esperado

Com os dois arquivos atuais da landing, a ingestão produz 6 registros na tabela Bronze.

A etapa de enriquecimento identifica 5 produtos únicos na tabela Silver. O produto `PREGO`, que possui registros nos dois arquivos, permanece apenas uma vez com o valor `60`.

A etapa final produz 5 registros na dimensão `dim_produtos`:

| id_produto | nm_produto | vl_produto |
|---:|---|---:|
| 10001 | PARAFUSO | 100 |
| 10002 | MARTELO | 1500 |
| 10003 | PREGO | 60 |
| 10004 | SERRA | 200 |
| 10005 | MACHADO | 100 |

## Conceitos aplicados

- Arquitetura Medallion
- Ingestão de dados
- Metadados de origem e carga
- Janelas SQL com `ROW_NUMBER`
- Padronização de nomes e tipos
- Separação entre dados brutos, enriquecidos e refinados
- Execução reproduzível de pipeline

## Conclusão

Este projeto demonstra de forma simples como arquivos CSV podem ser preparados em Python e organizados em camadas analíticas no DuckDB. A separação entre Bronze, Silver e Gold facilita a compreensão do fluxo de dados sem introduzir a complexidade de uma plataforma de produção.
