# SQL Fundamentos - Scripts e Exercicios Praticos

**Material complementar do livro "SQL Basico: Fundamentos e Praticas Essenciais"**

Repositorio com todos os scripts SQL utilizados no livro, organizados por capitulo. Cada arquivo contem explicacoes detalhadas em comentarios para facilitar o aprendizado.

---

## Sobre o Projeto

Este repositorio foi criado para que voce possa acompanhar os exercicios do livro de forma pratica. Todos os scripts estao prontos para execucao — basta copiar e colar no seu gerenciador de banco de dados.

O banco de dados utilizado ao longo de todo o curso e o **banco "loja"**, que simula um e-commerce com clientes, produtos, pedidos e categorias.

---

## Pre-requisitos

Para acompanhar os exercicios, voce precisa de **um** dos seguintes:

| Ferramenta | Descricao | Download |
|-----------|-----------|----------|
| **SQLite** | Banco leve, sem instalacao de servidor | https://www.sqlite.org/download.html |
| **DB Browser for SQLite** | Interface grafica para SQLite (recomendado para iniciantes) | https://sqlitebrowser.org/ |
| **DBeaver** | Interface grafica universal (funciona com qualquer banco) | https://dbeaver.io/ |
| **MySQL** | Banco de dados popular no mercado | https://dev.mysql.com/downloads/ |
| **PostgreSQL** | Banco robusto e avancado | https://www.postgresql.org/download/ |

> **Dica para iniciantes:** Comece com o **DB Browser for SQLite**. E gratuito, leve e nao precisa configurar servidor.

---

## Estrutura do Projeto

```
sql-fundamentos/
|
|-- 01-criacao-banco/
|   |-- criar_tabelas.sql        # CREATE TABLE de todas as tabelas
|   |-- inserir_dados.sql        # INSERT com dados de exemplo
|
|-- 02-select-basico/
|   |-- consultas_select.sql     # SELECT, DISTINCT, alias, LIMIT
|
|-- 03-where-filtros/
|   |-- filtros.sql              # WHERE, AND, OR, IN, BETWEEN, LIKE
|
|-- 04-ordenacao/
|   |-- order_by.sql             # ORDER BY, ASC, DESC
|
|-- 05-agregacoes/
|   |-- funcoes_agregacao.sql    # COUNT, SUM, AVG, MAX, MIN
|
|-- 06-group-by-having/
|   |-- agrupamento.sql          # GROUP BY, HAVING
|
|-- 07-joins/
|   |-- joins.sql                # INNER, LEFT, RIGHT, FULL, CROSS JOIN
|
|-- 08-subconsultas-ctes/
|   |-- subconsultas.sql         # Subconsultas, EXISTS, CTEs (WITH)
|
|-- 09-manipulacao-dados/
|   |-- dml.sql                  # INSERT, UPDATE, DELETE, UNION
|
|-- 10-case-when-window/
|   |-- case_window.sql          # CASE WHEN, Window Functions
|
|-- 11-transacoes/
|   |-- transacoes.sql           # BEGIN, COMMIT, ROLLBACK, SAVEPOINT
|
|-- 12-views-triggers/
|   |-- views_triggers.sql       # CREATE VIEW, CREATE TRIGGER
|
|-- 13-indices-otimizacao/
|   |-- indices.sql              # CREATE INDEX, EXPLAIN, otimizacao
|
|-- projeto-final/
|   |-- loja_completa.sql        # Projeto inteiro em um unico arquivo
```

---

## Como Usar

### Passo 1: Baixe o repositorio
```bash
git clone https://github.com/jardelgit/sql-fundamentos-.git
```

### Passo 2: Abra o DB Browser for SQLite
1. Abra o programa
2. Clique em **"Novo Banco de Dados"**
3. Salve com o nome **loja.db**

### Passo 3: Execute os scripts na ordem
1. Primeiro execute `01-criacao-banco/criar_tabelas.sql` (cria as tabelas)
2. Depois execute `01-criacao-banco/inserir_dados.sql` (insere os dados)
3. A partir dai, siga a numeracao dos capitulos

### Passo 4: Pratique!
- Leia os comentarios de cada script
- Execute as consultas uma por uma
- Modifique os valores e veja o que acontece
- Tente resolver os exercicios propostos no final de cada arquivo

---

## Ordem de Estudo Recomendada

| Ordem | Capitulo | Dificuldade |
|-------|---------|-------------|
| 1 | Criacao do Banco | Iniciante |
| 2 | SELECT Basico | Iniciante |
| 3 | WHERE e Filtros | Iniciante |
| 4 | ORDER BY | Iniciante |
| 5 | Funcoes de Agregacao | Iniciante |
| 6 | GROUP BY e HAVING | Intermediario |
| 7 | JOINs | Intermediario |
| 8 | Subconsultas e CTEs | Intermediario |
| 9 | INSERT, UPDATE, DELETE | Intermediario |
| 10 | CASE WHEN e Window Functions | Avancado |
| 11 | Transacoes | Avancado |
| 12 | Views e Triggers | Avancado |
| 13 | Indices e Otimizacao | Avancado |

---

## Mentoria

Ofere mentoria individual para quem deseja aprofundar os conhecimentos em SQL e programacao em geral. Se voce esta estudando e precisa de ajuda personalizada, entre em contato:

**Email:** jardel.va96@gmail.com

---

## Autor

**Professor Jardel Alves**
Florianopolis - SC - Brasil

---

*Este repositorio e parte do material complementar dos livros publicados por Jardel Alves. Todos os direitos reservados.*
