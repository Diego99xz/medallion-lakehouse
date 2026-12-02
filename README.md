# Medallion Lakehouse | Data Engineering

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## 📌 Sobre o projeto

Projeto prático de Engenharia de Dados que demonstra a implementação de um pipeline **End-to-End**, baseado na arquitetura Medallion, utilizando Python, Pandas, SQL e DuckDB.

O pipeline contempla todo o ciclo de processamento dos dados, desde a ingestão de arquivos CSV até a disponibilização de uma dimensão de produtos estruturada para consumo analítico.

Desenvolvido com foco em simplicidade, organização, rastreabilidade e transformação progressiva dos dados, o projeto apresenta conceitos de Engenharia de Dados em um ambiente local, sem a necessidade de infraestrutura em nuvem.

## 🎯 Objetivos

- Implementar um pipeline de dados End-to-End.
- Aplicar os conceitos da arquitetura Medallion.
- Preservar os dados originais para rastreabilidade.
- Realizar tratamento, padronização e deduplicação de registros.
- Aplicar transformações utilizando Python e SQL.
- Disponibilizar dados refinados para consumo analítico.
- Garantir uma estrutura de processamento simples e reproduzível.

## 🏗️ Arquitetura de dados

O projeto utiliza a arquitetura Medallion, organizando os dados em camadas com diferentes níveis de qualidade e refinamento.

```mermaid
flowchart LR
    A["SOURCE<br/>Arquivos CSV"]
    B["LANDING<br/>Dados originais"]
    C[("BRONZE<br/>bronze_z0019")]
    D[("SILVER<br/>produtos")]
    E[("GOLD<br/>dim_produtos")]

    A --> B
    B -->|Ingestão| C
    C -->|Enriquecimento| D
    D -->|Refinamento| E

    style A fill:#7C3AED,stroke:#5B21B6,color:#FFFFFF
    style B fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF
    style C fill:#CD7F32,stroke:#8B4513,color:#FFFFFF
    style D fill:#C0C0C0,stroke:#808080,color:#222222
    style E fill:#FFD700,stroke:#B8860B,color:#222222
```

| Camada | Responsabilidade | Dados |
|---|---|---|
| Landing | Armazenamento dos arquivos originais | CSV |
| Bronze | Ingestão e rastreabilidade | Dados brutos |
| Silver | Enriquecimento e padronização | Dados tratados |
| Gold | Refinamento e modelagem analítica | Dimensão de produtos |

## 🛠️ Stack tecnológica

| Tecnologia | Aplicação |
|---|---|
| Python | Processamento e integração de dados |
| Pandas | Manipulação e transformação de DataFrames |
| SQL | Consultas, transformações e deduplicação |
| DuckDB | Armazenamento e processamento analítico local |
| Jupyter Notebook | Desenvolvimento e execução dos pipelines |
| Git | Controle de versão |
| GitHub | Versionamento e publicação do projeto |

## 📂 Estrutura do repositório

```text
medallion-lakehouse/
│
├── landing/
│   ├── z0019_1.csv
│   └── z0019_2.csv
│
├── scripts/
│   ├── 01_ingestao.ipynb
│   ├── 02_enriquecimento.ipynb
│   ├── 03_refinamento.ipynb
│   └── dados_duckdb.db
│
├── .gitignore
├── requirements.txt
└── README.md
```

## ⚙️ Pipeline de processamento

### Landing — Dados de origem

Camada responsável por armazenar os arquivos CSV utilizados como fonte de dados.

Os arquivos são preservados em seu formato original, permitindo a rastreabilidade e o reprocessamento das informações.

**Arquivos de entrada:**

- `z0019_1.csv`
- `z0019_2.csv`

### Bronze — Ingestão

**Notebook:** `01_ingestao.ipynb`

Responsável pela leitura dos arquivos da camada Landing e pelo carregamento dos registros no DuckDB.

Principais operações:

- Leitura dos arquivos CSV.
- Consolidação dos registros de origem.
- Preservação das colunas originais.
- Inclusão de metadados de ingestão.
- Armazenamento dos dados na tabela Bronze.

**Metadados adicionados:**

| Coluna | Descrição |
|---|---|
| `nome_arquivo` | Identificação do arquivo de origem |
| `data_ingestao` | Data e horário do processamento |

**Tabela de destino:** `bronze_z0019`

### Silver — Enriquecimento

**Notebook:** `02_enriquecimento.ipynb`

Responsável pelo tratamento e pela padronização dos registros provenientes da camada Bronze.

Principais operações:

- Seleção dos registros a partir de 11/01/2025.
- Deduplicação por identificador de produto.
- Seleção do registro mais recente.
- Padronização dos nomes das colunas.
- Transformação dos dados para a camada Silver.

A deduplicação utiliza a função de janela `ROW_NUMBER()`, permitindo identificar o registro prioritário de cada produto.

**Mapeamento DE/PARA:**

| Origem — Bronze | Destino — Silver |
|---|---|
| `NATBR` | `id` |
| `MAKTX` | `nm_produto` |
| `WERKS` | `id_categoria` |
| `MAINS` | `id_fornecedor` |
| `LABST` | `vl_preco` |

**Tabela de destino:** `produtos`

### Gold — Refinamento

**Notebook:** `03_refinamento.ipynb`

Responsável pela preparação dos dados para consumo analítico, consolidando a dimensão de produtos.

Principais operações:

- Seleção dos atributos relevantes.
- Remoção de colunas desnecessárias.
- Refinamento e consolidação dos registros.
- Padronização da estrutura final.
- Disponibilização da dimensão de produtos.

**Modelo de dados final:**

| Coluna | Descrição |
|---|---|
| `id_produto` | Identificador do produto |
| `nm_produto` | Nome do produto |
| `vl_produto` | Valor do produto após o refinamento |

**Tabela de destino:** `dim_produtos`

## 🔄 Fluxo de execução

```mermaid
flowchart TD
    A["01_ingestao.ipynb"]
    B["02_enriquecimento.ipynb"]
    C["03_refinamento.ipynb"]
    D["Dimensão de produtos"]

    A --> B
    B --> C
    C --> D

    style A fill:#CD7F32,stroke:#8B4513,color:#FFFFFF
    style B fill:#C0C0C0,stroke:#808080,color:#222222
    style C fill:#FFD700,stroke:#B8860B,color:#222222
    style D fill:#15803D,stroke:#166534,color:#FFFFFF
```

| Ordem | Notebook | Processo | Destino |
|---|---|---|---|
| 01 | `01_ingestao.ipynb` | Ingestão | Bronze |
| 02 | `02_enriquecimento.ipynb` | Enriquecimento | Silver |
| 03 | `03_refinamento.ipynb` | Refinamento | Gold |

## 🚀 Como executar o projeto

### Pré-requisitos

- Python 3.10 ou superior
- Git
- Pip
- Jupyter Notebook

### 1. Acesse o diretório do projeto

```powershell
cd medallion-lakehouse
```

### 2. Crie um ambiente virtual

```powershell
python -m venv .venv
```

### 3. Ative o ambiente virtual

**Windows — PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Linux ou macOS:**

```bash
source .venv/bin/activate
```

### 4. Instale as dependências

```bash
pip install -r requirements.txt
```

### 5. Inicie o Jupyter Notebook

```bash
jupyter notebook
```

### 6. Execute os notebooks

Execute os notebooks na ordem numérica apresentada no fluxo de execução, utilizando a opção **Run All Cells**.

## 📊 Resultados esperados

O processamento transforma os registros brutos dos arquivos CSV em uma dimensão de produtos organizada para consumo analítico.

| Camada | Tabela | Registros esperados |
|---|---|---:|
| Bronze | `bronze_z0019` | 6 |
| Silver | `produtos` | 5 |
| Gold | `dim_produtos` | 5 |

### Consulta da camada Gold

```sql
SELECT
    id_produto,
    nm_produto,
    vl_produto
FROM dim_produtos
ORDER BY id_produto;
```

**Resultado esperado:**

| id_produto | nm_produto | vl_produto |
|---:|---|---:|
| 10001 | PARAFUSO | 100.00 |
| 10002 | MARTELO | 1500.00 |
| 10003 | PREGO | 60.00 |
| 10004 | SERRA | 200.00 |
| 10005 | MACHADO | 100.00 |

## 🧠 Conceitos de Engenharia de Dados aplicados

- Arquitetura Medallion.
- Pipelines de dados End-to-End.
- Ingestão e transformação de dados.
- Processamento em lote (Batch Processing).
- Data Lineage e rastreabilidade de origem.
- Metadados de ingestão.
- Deduplicação de registros.
- SQL Window Functions.
- Padronização de schemas.
- Modelagem dimensional.
- Separação de responsabilidades entre camadas.
- Controle de versão.

## 📚 Documentação de referência

- [Python](https://docs.python.org/3/)
- [Pandas](https://pandas.pydata.org/docs/)
- [DuckDB](https://duckdb.org/docs/)
- [Jupyter Notebook](https://docs.jupyter.org/)
- [Medallion Architecture](https://docs.databricks.com/en/lakehouse/medallion.html)

## 📝 Considerações finais

Este projeto demonstra a aplicação prática de conceitos fundamentais de Engenharia de Dados, utilizando uma arquitetura organizada em camadas e tecnologias de processamento analítico local.

A proposta é apresentar um pipeline funcional, didático e de fácil reprodução, priorizando a clareza do código e a compreensão do ciclo de vida dos dados, sem introduzir complexidades desnecessárias de ambientes corporativos.

---

**Data Engineering | Python | SQL | DuckDB | Medallion Architecture**
