# 📦 O que são dados?

Antes de falar de estruturas e linguagens, precisamos entender a base: **dados**.

**Dado** é qualquer informação bruta, ainda sem significado por si só — como números, letras, imagens ou sons.

Por exemplo, o número `"25"` isolado não quer dizer muita coisa.  
Mas, quando dizemos **“25 anos”**, **“25 graus”** ou **“25 alunos”**, esse dado ganha **contexto** e vira **informação útil**.

No computador, tudo isso é transformado em **dados binários (0 e 1)**.  
Cada texto, imagem ou vídeo é convertido em uma **sequência de bits** que o processador entende.  
Um **pixel** de uma imagem, por exemplo, é apenas um **conjunto de valores binários** representando a cor e o brilho daquele ponto da tela.  
O computador não “vê” imagens — ele **interpreta números e padrões**, e a tela traduz esses números em **luz e cor**.

---

## 🧩 Estruturas de Dados

Agora que entendemos o que são dados, vem a pergunta:  
**como o computador organiza tudo isso para funcionar rápido e de forma eficiente?**

É aí que entram as **estruturas de dados**.

> Estruturas de dados são maneiras de **organizar, armazenar e manipular informações** dentro da memória do computador.

Elas permitem que o programa **encontre, insira ou apague dados com rapidez**, dependendo da situação.

---

### 🔸 Estruturas estáticas x dinâmicas

- **Estruturas estáticas** têm **tamanho fixo**, como vetores ou matrizes.  
  São usadas quando sabemos de antemão quantos dados existirão (exemplo: tabela de meses do ano).

- **Estruturas dinâmicas** podem **crescer e diminuir** conforme o programa roda.  
  São ideais quando a quantidade de dados muda constantemente — por exemplo, mensagens novas chegando num chat.

---

## 🌱 Estruturas dinâmicas e seus usos práticos

| **Estrutura** | **O que faz** | **Exemplo real** |
|----------------|----------------|------------------|
| **Lista encadeada** | Armazena dados ligados em sequência. | Playlists de música, editores de texto. |
| **Pilha (Stack)** | Último que entra é o primeiro que sai (LIFO). | “Desfazer” ações, histórico do navegador. |
| **Fila (Queue)** | Primeiro que entra é o primeiro que sai (FIFO). | Fila de impressão, atendimento ao cliente. |
| **Árvore (Tree)** | Organização hierárquica. | Pastas do computador, menus, bancos de dados. |
| **Grafo (Graph)** | Relações entre elementos. | Redes sociais, GPS, recomendações. |
| **Tabela Hash** | Acesso rápido por chave. | Login de usuários, dicionários, cache da web. |

Essas estruturas são usadas em **toda parte** — de **redes sociais** a **sistemas bancários**, passando por **jogos, aplicativos e sites**.

Mas… e onde esses dados ficam armazenados de verdade?  
Como eles são **guardados e consultados** depois que o programa é fechado?

A resposta está em outro grande protagonista: **o banco de dados**.

---

## 🗄️ Bancos de Dados e o SQL

Agora que entendemos como os computadores **organizam dados na memória** usando estruturas como listas, pilhas e árvores, surge uma nova questão:  
**onde essas informações ficam guardadas de forma permanente**, para não desaparecer quando o computador é desligado?

É aí que entram os **bancos de dados**.

Um **banco de dados** é como um **grande armário digital**, feito para **armazenar, organizar e encontrar informações com rapidez e segurança**.  
Enquanto as **estruturas de dados** trabalham **dentro da memória do computador** (de forma temporária),  
o **banco de dados** guarda tudo **no armazenamento físico** — como o **HD ou SSD** — mantendo as informações salvas para uso futuro.

Pense assim:
- As **estruturas de dados** são como a **mesa de trabalho**, onde você organiza papéis que está usando no momento.  
- O **banco de dados** é o **arquivo permanente**, onde você guarda tudo quando termina, para poder acessar depois.

Esses bancos não apenas armazenam dados, mas também **permitem relacioná-los** — por exemplo, ligar um cliente a seus pedidos, ou um aluno às matérias que cursa.  
É essa capacidade de **conectar informações** que torna os bancos de dados tão poderosos e essenciais em praticamente todos os sistemas modernos.

E para conversar com esses bancos de forma clara e organizada, usamos uma linguagem própria: o **SQL (Structured Query Language)**.  
Ela serve para **consultar, adicionar, alterar e remover informações** armazenadas no banco, sendo o próximo passo natural após entender **como os dados são estruturados e organizados**.

---

## 💡 O que é SQL?

**SQL (Structured Query Language)** é uma linguagem usada para **criar, organizar e consultar bancos de dados relacionais**.  
O nome significa literalmente *“Linguagem de Consulta Estruturada”*.

Ela surgiu na década de **1970**, criada pela **IBM**, com base nos estudos de **Edgar F. Codd**, um cientista que propôs o **modelo relacional de dados** —  
uma forma de armazenar informações em **tabelas interligadas**, como **planilhas que se relacionam entre si**.

**Exemplo simples:**  
Um sistema de biblioteca pode ter:
- Uma tabela **Livros**
- Uma tabela **Autores**
- Uma tabela **Empréstimos**

E o SQL serve para **ligar essas tabelas** e **fazer perguntas ao banco de dados**, como:

```sql `
SELECT nome, autor
FROM livros
WHERE categoria = 'Fantasia'; ```
          
Essa instrução pede ao banco:  
> “Mostre o nome e o autor de todos os livros da categoria Fantasia.”

---

## ⚙️ Como o SQL funciona

O **SQL** não é uma linguagem de programação comum — ele é uma **linguagem de consulta declarativa**.  
Isso quer dizer que, com SQL, você **diz o que quer**, e o banco de dados **descobre como fazer**.

Por exemplo:

- Em **Python**, você escreveria passo a passo como percorrer uma lista e filtrar itens.  
- Em **SQL**, você simplesmente diz:  
  > “Quero todos os livros de Fantasia.”  
  E o sistema faz o resto automaticamente.

---

## 🔍 Para que serve o SQL

O **SQL** é usado para:

- **Criar e organizar tabelas** → `CREATE TABLE`, `ALTER TABLE`  
- **Inserir dados** → `INSERT INTO`  
- **Consultar dados** → `SELECT`  
- **Atualizar registros** → `UPDATE`  
- **Excluir registros** → `DELETE`  
- **Controlar acessos e permissões** → `GRANT`, `REVOKE`  

> 💡 Em resumo: o **SQL** é a **ponte entre o usuário e o banco de dados**.

---

Agora que entendemos o que são **Dados**, como eles se **organizam em Estruturas** dentro do **Banco de Dados**  
e sabemos como **extrair informações** desse banco usando **SQL**,  
precisamos entender os **diferentes tipos de dados usados em SQL**.

---

## 🔹 1. Tipos de Dados em SQL

Os **tipos de dados** determinam o formato e o tipo de valores que podem ser armazenados em cada coluna de uma tabela.  
Eles são fundamentais para o **desempenho** e **integridade** do banco de dados.

| **Categoria** | **Descrição** | **Exemplos de Tipos** | **Exemplo de Valor** | **Observações / Uso Comum** |
|----------------|----------------|------------------------|----------------------|-----------------------------|
| 🧮 **Numéricos** | Representam valores inteiros ou decimais. | `INT`, `FLOAT`, `DOUBLE`, `DECIMAL(p,s)` | `10`, `-5`, `3.14`, `12.50` | Usados em cálculos, quantidades e valores financeiros. |
| 🔤 **Texto (String)** | Armazenam letras, números e símbolos. | `CHAR(n)`, `VARCHAR(n)`, `TEXT` | `'Maria'`, `'Rua A, 123'` | `CHAR` = tamanho fixo; `VARCHAR` = tamanho variável; `TEXT` = grandes blocos de texto. |
| ⏰ **Data e Hora** | Representam informações de tempo. | `DATE`, `TIME`, `DATETIME`, `TIMESTAMP` | `2025-10-07`, `14:30:00`, `2025-10-07 14:30:00` | Usados para registrar datas de cadastro, horários e logs. |
| 🧩 **Outros Tipos** | Variam conforme o SGBD (MySQL, PostgreSQL, SQL Server etc.) | `BOOLEAN`, `BLOB`, `JSON` | `TRUE`, *(imagem)*, `'{"nome": "Ana"}'` | Usados para valores lógicos, arquivos binários e dados estruturados (JSON). |
