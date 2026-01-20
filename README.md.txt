# 🍃 Viagens NoSQL - MongoDB Atlas & Compass

Repositório de estudos práticos desenvolvido durante o Bootcamp da DIO. O projeto foca na transição do modelo relacional para o **NoSQL** (Document-Oriented), explorando as vantagens de flexibilidade de schema e escalabilidade horizontal.

## 🗂 Estrutura do Projeto

* **`/backups`**: Contém os dados exportados das coleções `usuarios` e `destinos` para importação imediata.
* **`/src`**: Scripts de estudo e exemplos de modelagem de dados (Embedding vs Referencing).

## 🛠 Tecnologias e Ferramentas
* **MongoDB Atlas** (Cluster M0 Sandbox - Nuvem AWS)
* **MongoDB Compass** (Interface Gráfica)
* **Mongo Shell (mongosh)** (Manipulação via linha de comando)
* **JSON/BSON** (Estruturação de dados)

## 🧠 Aprendizados Chave

### 1. Modelagem de Dados (Schema Design)
Diferente dos bancos relacionais (SQL), aqui focamos na forma como os dados são **acessados**.
* **Embedding (Documentos Aninhados):** Utilizamos para dados que são acessados juntos (ex: Endereço dentro do Usuário), evitando JOINs custosos.
* **Referencing:** Entendimento de quando separar dados em coleções distintas (ex: `usuarios` vs `destinos`).

### 2. Operações CRUD (Mongo Shell)
Prática intensa de comandos no terminal (baseado no arquivo `src/cheat-sheet.js`):
* **Insert:** `insertOne`, `insertMany`.
* **Read:** Filtros com `find`, projeções de campos, `limit`, `skip` (paginação) e `sort`.
* **Update:** Uso de operadores atômicos como `$set` (atualizar valor), `$inc` (incrementar), `$rename` (renomear campos).
* **Delete:** `deleteOne`, `deleteMany`.

### 3. Operadores Avançados
* **Comparação:** `$eq` (igual), `$gt` (maior que), `$in` (está na lista).
* **Lógicos:** `$and`, `$or` (para consultas complexas).
* **Regex:** Busca textual parcial (ex: encontrar "Wesley" dentro de "Wesley Castilho").

## 🚧 Desafios Reais Resolvidos
Durante o desenvolvimento, enfrentei e corrigi cenários comuns de inconsistência de dados:

**Caso 1: Correção de Tipagem (String vs Array)**
Um campo foi criado acidentalmente como *String* simples, impedindo a adição de novos itens.
* **Problema:** O comando `$push` falhava porque o alvo não era um array.
* **Solução:** Utilizei o `$set` para reescrever o campo convertendo-o para um Array de strings, permitindo futuras inserções.

```javascript
// A correção aplicada:
db.usuarios.updateOne(
    { nome: "Wesley Castilho" },
    { $set: { interesses: ["kart", "futebol", "video game", "academia"] } }
)