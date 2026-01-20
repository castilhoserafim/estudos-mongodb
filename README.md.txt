# 🍃 Estudos de Banco de Dados NoSQL com MongoDB

Projeto prático desenvolvido durante o Bootcamp da DIO, focado na criação e manipulação de bancos de dados não relacionais (NoSQL) utilizando MongoDB Atlas e Compass.

## 🛠️ Tecnologias Utilizadas
* **MongoDB Atlas:** Database as a Service (Nuvem).
* **MongoDB Compass:** Interface gráfica para gestão do banco.
* **JSON:** Formato de estruturação dos dados.

## 🗂️ Estrutura do Banco (`viagens`)

O projeto simula um sistema de viagens com as seguintes coleções:

### 1. Coleção `usuarios`
Armazena informações dos clientes, utilizando documentos semiestruturados.
* **Campos:** `nome`, `email`, `data_nascimento`, `endereco` (documento aninhado).
* **Conceito aplicado:** Inner Documents (Desnormalização) para evitar JOINS custosos.

### 2. Coleção `destinos`
Armazena os locais de viagem disponíveis.

## 🚀 Comandos Praticados (Shell)

Durante o curso, pratiquei operações de CRUD no Mongo Shell:

```javascript
// Exemplo de Inserção
db.usuarios.insertOne({
    nome: "Wesley Castilho",
    email: "wesley@teste.com",
    interesses: ["kart", "futebol", "games"]
})

// Exemplo de Busca com Filtro
db.usuarios.find({ "nome": /Wesley/ })

// Exemplo de Update (Corrigindo estrutura de dados)
db.usuarios.updateOne(
    { nome: "Wesley Castilho" },
    { $set: { interesses: ["kart", "futebol", "video game", "academia"] } }
)