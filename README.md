# 📦 Entendendo a Base: Dados, Estruturas e Bancos de Dados com SQL

## 📦 O que são Dados?

[cite_start]Antes de falar de estruturas e linguagens, precisamos entender a base: **dados**[cite: 2].

[cite_start]**Dado** é qualquer informação bruta, ainda sem significado por si só — como números, letras, imagens ou sons[cite: 3].

* [cite_start]Por exemplo, o número **"25"** isolado não quer dizer muita coisa[cite: 4].
* [cite_start]Mas, quando dizemos **“25 anos”**, **“25 graus”** ou **“25 alunos”**, esse dado ganha **contexto** e vira **informação útil**[cite: 4].

[cite_start]No computador, tudo isso é transformado em **dados binários (0 e 1)**[cite: 5]. [cite_start]O computador não “vê” imagens — ele **interpreta números e padrões**[cite: 5].

---

## 🧩 Estruturas de Dados

[cite_start]As **estruturas de dados** são a resposta para como o computador organiza as informações de forma eficiente[cite: 7, 8].

[cite_start]Elas são maneiras de **organizar, armazenar e manipular** informações dentro da memória do computador[cite: 9].

### 🔸 Estruturas Estáticas x Dinâmicas

| Tipo de Estrutura | Característica Principal | Uso Comum |
| :--- | :--- | :--- |
| **Estáticas** | [cite_start]Têm **tamanho fixo** (ex: vetores ou matrizes)[cite: 12]. | [cite_start]Usadas quando a quantidade de dados é conhecida de antemão (ex: tabela de meses do ano)[cite: 12]. |
| **Dinâmicas** | [cite_start]Podem **crescer e diminuir** conforme o programa roda[cite: 13]. | [cite_start]Ideais quando a quantidade de dados muda constantemente (ex: mensagens novas chegando num chat)[cite: 13]. |

### 🌱 Estruturas Dinâmicas e seus Usos Práticos

| Estrutura | O que faz | Exemplo real |
| :--- | :--- | :--- |
| Lista encadeada | Armazena dados ligados em sequência | [cite_start]Playlists de música, editores de texto [cite: 15] |
| Pilha (Stack) | Último que entra é o primeiro que sai (**LIFO**) | [cite_start]“Desfazer” ações, histórico do navegador [cite: 15] |
| Fila (Queue) | Primeiro que entra é o primeiro que sai (**FIFO**) | [cite_start]Fila de impressão, atendimento ao cliente [cite: 15] |
| Árvore (Tree) | Organização hierárquica | [cite_start]Pastas do computador, menus, bancos de dados [cite: 15] |
| Grafo (Graph) | Relações entre elementos | [cite_start]Redes sociais, GPS, recomendações [cite: 15] |
| Tabela Hash | Acesso rápido por chave | [cite_start]Login de usuários, dicionários, cache da web [cite: 15] |

[cite_start]Essas estruturas são usadas **em toda parte** — de redes sociais a sistemas bancários, passando por jogos, aplicativos e sites[cite: 16].

---

## 🗄️ Bancos de Dados e o SQL

[cite_start]O **banco de dados** guarda as informações no armazenamento físico (HD ou SSD), mantendo-as salvas de forma **permanente**[cite: 20, 22].

* [cite_start]As estruturas de dados são como a mesa de trabalho, e o banco de dados é o arquivo permanente onde você guarda tudo[cite: 24, 25].
* [cite_start]Bancos de dados não apenas armazenam, mas também permitem **relacionar** dados (ex: ligar um cliente a seus pedidos)[cite: 26].

[cite_start]Para conversar com esses bancos, usamos o **SQL (Structured Query Language)**[cite: 27].

### 💡 O que é SQL?

[cite_start]**SQL** é uma linguagem usada para criar, organizar e consultar **bancos de dados relacionais**[cite: 29].

* [cite_start]O nome significa literalmente “Linguagem de Consulta Estruturada”[cite: 30].
* [cite_start]Ela se baseia no **modelo relacional de dados** proposto por Edgar F. Codd, que armazena informações em tabelas interligadas[cite: 31].

**Exemplo de Consulta SQL:**
[cite_start]O SQL serve para ligar tabelas e fazer perguntas ao banco de dados, como[cite: 36]:

```sql
SELECT nome, autor
FROM livros
WHERE categoria = 'Fantasia';
