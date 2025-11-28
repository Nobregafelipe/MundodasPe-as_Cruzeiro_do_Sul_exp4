# 🛠️ Mundo das Peças – Banco de Dados SQL  
Projeto acadêmico desenvolvido para criação, modelagem e manipulação de dados em um banco relacional, baseado no minimundo de um marketplace de peças automotivas.

---

## 📚 Sobre o Projeto

O **Mundo das Peças** é um marketplace que conecta vendedores e clientes para comercialização de peças automotivas.  
Este repositório contém:

- Modelo lógico do banco de dados  
- Scripts SQL completos (DDL e DML)  
- Inserção de dados reais  
- Consultas com JOIN, WHERE, ORDER BY, LIMIT  
- Comandos de UPDATE e DELETE  
- Normalização aplicada (1FN, 2FN e 3FN)  
- Estrutura organizada para avaliação acadêmica  

---

## 📂 Estrutura do Repositório

/
├── sql/
│ ├── create_tables.sql # Script de criação do banco e tabelas (DDL)
│ ├── inserts.sql # Inserts completos para todas as tabelas
│ ├── selects.sql # Consultas SQL (SELECT + JOIN + WHERE)
│ ├── updates.sql # Atualizações em registros
│ ├── deletes.sql # Remoções de registros
│
├── diagramas/
│ ├── der.png # Diagrama Entidade-Relacionamento (DER)
│ ├── modelo_logico.png # Modelo lógico com PK e FK
│
└── README.md

---

## 🧩 Modelo Lógico – Tabelas Principais

O banco contém as seguintes entidades:

- **CLIENTE**  
- **VENDEDOR**  
- **CATEGORIA**  
- **PECA**  
- **PEDIDO**  
- **ITEMPEDIDO** (resolve N:N entre PEDIDO e PECA)  
- **NOTAFISCAL**  
- **AVALIACAO**

---

## 🛠️ Criação do Banco (DDL)

Arquivo: `/sql/create_tables.sql`

Inclui:

- Criação do banco de dados  
- Criação de todas as tabelas  
- PK e FK explicitadas  
- Uso de `AUTO_INCREMENT`  
- Restrição de integridade com `FOREIGN KEY`  

---

## 📥 Inserção de Dados (DML)

Arquivo: `/sql/inserts.sql`

Inclui:

- Cadastro de clientes  
- Cadastro de vendedores  
- Categorias  
- Peças vinculadas a vendedor + categoria  
- Pedidos, Itens de Pedido, Nota Fiscal  
- Avaliações com comentários  

---

## 🔎 Consultas SQL (SELECT)

Arquivo: `/sql/selects.sql`

Contém:

- JOIN entre múltiplas tabelas  
- Filtros com WHERE  
- Ordenação com ORDER BY  
- Limitação de registros com LIMIT  
- Contagens agrupadas com GROUP BY  

Exemplos:

✔ Listar peças + categoria + vendedor  
✔ Listar avaliações completas  
✔ Pedidos por cliente  
✔ 2 peças mais caras do sistema  

---

## ✏ Atualizações (UPDATE)

Arquivo: `/sql/updates.sql`

Inclui:

- Atualização de estoque  
- Atualizar telefone de vendedor  
- Revisão de avaliação de cliente  

---

## 🧨 Exclusões (DELETE)

Arquivo: `/sql/deletes.sql`

Inclui:

- Exclusão de avaliação  
- Remoção de item de pedido  
- Remoção de pedido vazio ou inexistente  

---

## 🧠 Normalização Aplicada

Todas as tabelas foram avaliadas e atendem:

- **1FN** – Atributos atômicos e sem repetições  
- **2FN** – Depêndencias totais da chave primária  
- **3FN** – Sem dependências transitivas  

A tabela ITEMPEDIDO foi criada para eliminar o relacionamento **N:N**.

---

## 💡 Objetivos de Aprendizagem (Taxonomias)

### ✔ Bloom
- **Aplicar** comandos SQL  
- **Criar** scripts completos e funcionais  

### ✔ Fink
- **Aplicação:** prática com Workbench / PGAdmin  
- **Integração:** modelagem + SQL + integridade  
- **Aprender a aprender:** resolução de erros e interpretação do SGBD  

---

## 🚀 Como Executar

1. Clone o repositório:
```bash
git clone https://github.com/SEU-USUARIO/mundo-das-pecas.git
Abra o MySQL Workbench ou PGAdmin

Execute primeiro:
create_tables.sql

Depois rode:
inserts.sql

Em seguida, os scripts:

selects.sql

updates.sql

deletes.sql

👨‍💻 Autor
Projeto desenvolvido por:
Felipe Nobrega

📜 Licença
Este projeto é destinado a fins educacionais e acadêmicos.


---