# Introdução a SQL

Este artigo apresenta os fundamentos da linguagem SQL, explorando tipos de dados e regras de integridade em bancos de dados relacionais. Desenvolvido como atividade acadêmica do **Curso de Análise e Desenvolvimento de Sistemas da Faculdade SENAC**.

![images_9353691196_bf0353ae89496-O-que-e-SQL-Server](https://github.com/user-attachments/assets/6ab46264-730e-41a0-bd64-e0efd164ee7d)


# Índice

- [📦 O que são dados?](#-o-que-são-dados)
- [🧩 Estruturas de Dados](#-estruturas-de-dados)
- [🗄️ Bancos de Dados e SQL](#️-bancos-de-dados-e-sql)
- [💡 O que é SQL?](#-o-que-é-sql)
- [🔹 Tipos de Dados em SQL](#-tipos-de-dados-em-sql)
- [🔹 Regras de Integridade](#-regras-de-integridade)
- [🧩 Projeto: Sistema de RH](#-projeto-sistema-de-rh)
- [🧭 Referências](#-referências)

---

# 📦 O que são dados?

<img width="512" height="512" alt="17193728" src="https://github.com/user-attachments/assets/420b4a6d-19ce-4539-9f27-5ad4b9795cff" />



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

<img width="300" height="168" alt="images" src="https://github.com/user-attachments/assets/f500e936-ed08-4fe1-a3a5-1873c987bac0" />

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

![360_F_568432405_XFcMG3gOylx7gUjwKBXtbzQcFBiACIY0](https://github.com/user-attachments/assets/b2a84dfa-f31c-4ff6-a736-b8e406bb4338)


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

<img width="900" height="420" alt="Sql_data_base_with_logo" src="https://github.com/user-attachments/assets/2aebd53a-9d91-4feb-81af-98870a690cc5" />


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

![sql_data_types](https://github.com/user-attachments/assets/6abcd579-6990-4fc5-bb1d-b22317ea52c5)


Os **tipos de dados** determinam o formato e o tipo de valores que podem ser armazenados em cada coluna de uma tabela.  
Eles são fundamentais para o **desempenho** e **integridade** do banco de dados.

| **Categoria** | **Descrição** | **Exemplos de Tipos** | **Exemplo de Valor** | **Observações / Uso Comum** |
|----------------|----------------|------------------------|----------------------|-----------------------------|
| 🧮 **Numéricos** | Representam valores inteiros ou decimais. | `INT`, `FLOAT`, `DOUBLE`, `DECIMAL(p,s)` | `10`, `-5`, `3.14`, `12.50` | Usados em cálculos, quantidades e valores financeiros. |
| 🔤 **Texto (String)** | Armazenam letras, números e símbolos. | `CHAR(n)`, `VARCHAR(n)`, `TEXT` | `'Maria'`, `'Rua A, 123'` | `CHAR` = tamanho fixo; `VARCHAR` = tamanho variável; `TEXT` = grandes blocos de texto. |
| ⏰ **Data e Hora** | Representam informações de tempo. | `DATE`, `TIME`, `DATETIME`, `TIMESTAMP` | `2025-10-07`, `14:30:00`, `2025-10-07 14:30:00` | Usados para registrar datas de cadastro, horários e logs. |
| 🧩 **Outros Tipos** | Variam conforme o SGBD (MySQL, PostgreSQL, SQL Server etc.) | `BOOLEAN`, `BLOB`, `JSON` | `TRUE`, *(imagem)*, `'{"nome": "Ana"}'` | Usados para valores lógicos, arquivos binários e dados estruturados (JSON). |

## 🔹 2. Regras de Integridade de Dados

As **regras de integridade** mantêm os dados **corretos, coerentes e confiáveis** dentro do banco,  
mesmo quando há várias tabelas relacionadas.

| **Tipo de Integridade** | **Função** | **Como é Garantida** | **Exemplo Prático** | **Objetivo Principal** |
|--------------------------|------------|----------------------|----------------------|------------------------|
| 🆔 **Integridade da Entidade** | Garante que cada registro seja único. | `PRIMARY KEY` (chave primária) | Cada aluno tem um `id_aluno` exclusivo. | Evitar registros duplicados. |
| 🔗 **Integridade Referencial** | Mantém a relação correta entre tabelas. | `FOREIGN KEY` (chave estrangeira) | O `id_curso` em “Alunos” deve existir na tabela “Cursos”. | Assegurar consistência entre dados relacionados. |
| 🔒 **Integridade da Chave** | Impede que chaves tenham valores nulos ou repetidos. | Regras aplicadas sobre `PK` e `FK`. | Nenhum `id_aluno` pode estar vazio ou duplicado. | Garantir que cada vínculo entre tabelas seja válido. |




# 🧩 Projeto: Sistema de RH – Admissões e Demissões



Este modelo representa um **sistema de Recursos Humanos (RH)** que controla informações de funcionários, cargos, setores, admissões, demissões, salários e histórico de trabalho.

Com base no que vimos sobre **tipos de dados em SQL** e **regras de integridade**, podemos identificar claramente como esses conceitos foram aplicados neste projeto.

---
![projetorh](https://github.com/user-attachments/assets/8c9a71ec-a4a7-43eb-ba67-c3f25c91622f)

## 🔹 1. Tipos de Dados Usados no Projeto

Cada atributo (coluna) do modelo possui um tipo de dado adequado à informação que ele armazena.  
Veja abaixo os principais exemplos:

| **Categoria** | **Atributos no Projeto** | **Exemplo de Tipo SQL** | **Exemplo de Valor** | **Uso / Justificativa** |
|----------------|--------------------------|--------------------------|----------------------|--------------------------|
| 🧮 **Numéricos (inteiros)** | `id_funcionario`, `id_cargo`, `id_admissao`, `id_demissao`, `id_setor`, `id_admin`, `id_motivo`, `id_historico`, `id_salario` | `INT` | `101`, `202`, `303` | Usados para identificar registros de forma única (chaves primárias e estrangeiras). |
| 🔤 **Texto (String)** | `nome`, `cpf`, `email`, `telefone`, `endereco`, `descricao`, `competencias_chave`, `observacao`, `responsavel_setor`, `senha` | `VARCHAR(100)` ou `TEXT` | `'João Silva'`, `'Rua das Flores, 100'`, `'Analista de RH'` | Armazenam nomes, descrições e textos curtos. Campos longos usam `TEXT`. |
| ⏰ **Data e Hora** | `data_nascimento`, `data_admissao`, `data_demissao`, `data_inicio`, `data_fim`, `data_cadastro` | `DATE` ou `DATETIME` | `2025-03-10`, `2025-03-10 09:00:00` | Armazenam informações temporais — entrada, saída, cadastros e histórico. |
| 💰 **Numéricos decimais** | `salario_base`, `valor` | `DECIMAL(10,2)` | `4500.00` | Permitem cálculos financeiros precisos (evitam erros de arredondamento). |
| 🧩 **Outros Tipos** | `genero`, `estado_civil` | `CHAR(1)` ou `VARCHAR(20)` | `'M'`, `'Solteiro'` | Campos curtos, com valores limitados ou pré-definidos. |

---

## 🔹 2. Regras de Integridade Aplicadas

As **regras de integridade de dados** garantem que o banco de dados permaneça **correto, consistente e sem contradições**.  
Veja como elas aparecem no projeto:

| **Tipo de Integridade** | **Como aparece no modelo** | **Exemplo / Explicação** |
|--------------------------|----------------------------|---------------------------|
| 🆔 **Integridade da Entidade** | Cada tabela tem um campo `id_...` como **PRIMARY KEY (PK)**. | `id_funcionario`, `id_cargo`, `id_setor`, etc. garantem que cada registro seja único. |
| 🔗 **Integridade Referencial** | Uso de **FOREIGN KEY (FK)** conectando tabelas. | `id_funcionario` em **Admissão**, **Demissão**, **Salários** e **Histórico de Trabalho** garante que só existam registros se o funcionário estiver cadastrado. |
| 🔒 **Integridade da Chave** | Chaves primárias não aceitam valores nulos ou duplicados. | Dois funcionários não podem ter o mesmo `id_funcionario`. |
| 🧩 **Integridade de Domínio** | Cada coluna aceita apenas o tipo de dado definido. | `data_nascimento` aceita apenas datas, `salario_base` aceita apenas números decimais, etc. |
| ⚖️ **Integridade de Negócio (ou Regras de Negócio)** | Mantém a lógica do RH. | Exemplo: não pode haver uma demissão sem admissão anterior; um salário precisa estar vinculado a um funcionário ativo. |

---

## 🔹 3. Conexões entre as Tabelas

| **Relação** | **Tipo** | **Descrição Prática** |
|--------------|-----------|-----------------------|
| **Funcionários – Cargos** | 1:N | Um cargo pode ter vários funcionários, mas cada funcionário ocupa apenas um cargo. |
| **Funcionários – Setor** | 1:N | Um setor possui vários funcionários, mas cada funcionário pertence a um único setor. |
| **Funcionários – Admissões / Demissões** | 1:N | Cada funcionário pode ter várias admissões e demissões ao longo do tempo. |
| **Funcionários – Salários** | 1:N | Cada funcionário pode ter diferentes registros salariais (histórico de aumentos). |
| **Motivo_Demissão – Demissão** | 1:N | Um motivo pode estar associado a várias demissões. |
| **Administradores – Admissão/Demissão** | 1:N | Um administrador pode registrar várias admissões e demissões. |

---

## 🔹 4. Tipos de Dados e Integridade no Contexto do Projeto

- Os **tipos de dados** foram escolhidos para **garantir compatibilidade e precisão** (ex: `DECIMAL` para salários, `DATE` para admissões).  
- As **regras de integridade** asseguram que **não existam dados órfãos ou inconsistentes** (ex: uma demissão sem funcionário).  
- As **chaves primárias e estrangeiras** criam o **relacionamento entre as tabelas**, mantendo a coesão dos dados.  
- O uso de **VARCHAR** e **TEXT** permite **flexibilidade** nas informações textuais.  
- Datas e valores numéricos garantem **histórico e cálculos confiáveis**.

---

## 🧠 **Resumo Visual**

| **Conceito** | **Aplicação no Projeto RH** |
|---------------|-----------------------------|
| **Tipos de Dados** | `INT`, `VARCHAR`, `DATE`, `DECIMAL`, `TEXT`, `CHAR` |
| **Regras de Integridade** | `PK`, `FK`, `NOT NULL`, relacionamentos `1:N` |
| **Objetivo** | Garantir segurança, coerência e precisão dos dados |
| **Benefício** | Evita duplicidade, inconsistência e perda de informações |

## 🧭 4. Referências e Materiais de Apoio

Este artigo não seria possível sem a pesquisa e consulta dos materiais organizados abaixo.  
Convido todos os leitores a se aprofundarem no mundo do **SQL** e expandirem ainda mais sua base de conhecimento.  
**Aproveitem!**

---

### 🌐 **Sites e Documentações Oficiais**

1. **[W3Schools – SQL Data Types](https://www.w3schools.com/sql/sql_datatypes.asp)**  
   Explicações simples e exemplos dos principais tipos de dados em diferentes SGBDs (MySQL, SQL Server, PostgreSQL).

2. **[Microsoft Learn – SQL Constraints and Data Integrity](https://learn.microsoft.com/en-us/sql/relational-databases)**  
   Guia completo sobre integridade de dados, chaves primárias, estrangeiras e restrições.

3. **[PostgreSQL Official Documentation – Data Types](https://www.postgresql.org/docs/current/datatype.html)**  
   Detalha todos os tipos de dados disponíveis no PostgreSQL e suas características.

4. **[MySQL Reference Manual – Data Types](https://dev.mysql.com/doc/refman/8.0/en/data-types.html)**  
   Documentação oficial da Oracle sobre os tipos de dados suportados no MySQL.

5. **[Khan Academy – Introdução a SQL](https://pt.khanacademy.org/computing/computer-programming/sql)**  
   Curso gratuito e interativo que explica conceitos básicos de SQL, incluindo integridade e tipos de dados.

---

### 🎥 **Vídeos e Aulas Online**

1. **[Curso em Vídeo – Banco de Dados e SQL (YouTube)](https://www.youtube.com/@CursoemVideo)**  
   Série de vídeos em português que aborda desde os conceitos básicos de modelagem até integridade referencial.

2. **[Alura – Modelagem de Banco de Dados: Entidades, Relacionamentos e Tipos](https://www.alura.com.br/)**  
   Curso detalhado sobre modelagem e estruturação de dados em SQL.

3. **[Hashtag Programação – Tipos de Dados e Chaves no SQL](https://www.youtube.com/@HashtagProgramacao)**  
   Aula prática sobre criação de tabelas, definição de tipos de dados e aplicação de regras de integridade.

---

### 📚 **Livros Recomendados**

1. **"Sistemas de Banco de Dados" – Elmasri & Navathe (7ª edição)**  
   Um dos livros mais utilizados em cursos de Banco de Dados.  
   Explica modelagem relacional, integridade e SQL em profundidade.

![91isLlXTTEL](https://github.com/user-attachments/assets/ec853c03-8c36-4d84-8fc1-859bf8d9b100)


2. **"Use a Cabeça! SQL" – Lynn Beighley & Michael Morrison**  
   Ideal para iniciantes: apresenta conceitos de SQL com linguagem acessível e exemplos práticos.
![71dUGrZiyyL _UF1000,1000_QL80_](https://github.com/user-attachments/assets/a7f53009-4b41-4804-9efd-adcf5c06db21)

3. **"SQL – Guia Prático" – Anthony Molinaro**  
   Aborda comandos SQL, tipos de dados, boas práticas e integridade referencial com foco em aplicação real.
![5173dA82-CL _UF1000,1000_QL80_](https://github.com/user-attachments/assets/448b5583-cf03-4722-b9d0-2a7d60d9554f)

4. **"Database System Concepts" – Abraham Silberschatz, Henry Korth e S. Sudarshan**  
   Livro clássico de referência para compreender fundamentos de integridade e estrutura de dados em sistemas relacionais.
![51dC4E2S+qL _UF1000,1000_QL80_](https://github.com/user-attachments/assets/ec396983-404e-45af-bb52-f6cf44548a93)

---

## 🙌 Agradecimentos e Créditos

Este material foi desenvolvido com dedicação e curiosidade acadêmica, buscando tornar o aprendizado de **SQL** mais acessível e compreensível a todos os estudantes e entusiastas da área de tecnologia.  
Agradecemos a todos os professores, colegas e fontes de estudo que contribuíram para este trabalho.

---

### 👨‍💻 **Autores**
![WhatsApp Image 2025-10-08 at 22 26 25](https://github.com/user-attachments/assets/3416d277-1fd7-45a5-903b-69342eb9944d)



**Danilo Henrique Basilio da Silva**  
Graduando em **Análise e Desenvolvimento de Sistemas** pela **Faculdade SENAC**  
🔗 [GitHub: danilohenrique23](https://github.com/danilohenrique23)
![WhatsApp Image 2025-10-08 at 22 21 19](https://github.com/user-attachments/assets/2ed8aaba-ab4f-4ce4-aefb-eddedd134428)



**Guilherme Henrique Ferreira**  
Graduando em **Análise e Desenvolvimento de Sistemas** pela **Faculdade SENAC**  
🔗 [GitHub: guihenriquefer](https://github.com/guihenriquefer)

---

### 🧠 **Agradecimento Especial**
A todos os leitores que se dedicam a aprender e compartilhar conhecimento —  
porque ensinar e aprender são duas faces do mesmo saber. 💡

---
![obrigado-obrigado-em-portugues-word-cloud-background-todas-as-linguas-multilingue-para-educacao-ou-dia-de-acao-de-gracas-700-104211145](https://github.com/user-attachments/assets/40e37007-6e80-46eb-9453-efcbb22cd74c)


