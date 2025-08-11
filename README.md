Fórum Hub - Desafio Alura
Status Java Bota de mola Licença

📖 Sobre o Projeto
O Fórum Hub é uma API RESTful desenvolvida como parte do Challenge de Back-End da Alura Oracle Next Education (ONE) . O objetivo do projeto é criar o back-end de um fórum de discussão, permitindo que os usuários criem, leiam, atualizem e excluam tópicos, com um sistema de autenticação para proteger as rotas.

Este projeto demonstra a aplicação de conceitos essenciais para o desenvolvimento de back-end com Java e Spring, incluindo a criação de uma API REST, validações, segurança com autenticação stateless via Tokens JWT e persistência de dados.

✨ Funcionalidades Principais
🔐 Autenticação Segura : Sistema de login com autenticação stateless via Tokens JWT (JSON Web Tokens).
👤 Controle de Acesso : Endpoints protegidos que só podem ser acessados por usuários autenticados.
📝 CRUD de Tópicos :
Crie novos tópicos no fórum.
Recuperar (listar) todos os tópicos ou um tópico específico por ID.
Atualizar (atualizar) tópicos existentes.
D deletar (excluir) tópicos.
✅ Validações : Regras de negócio para evitar a duplicação de detalhes com mesmo título e mensagem.
🗃️ Persistência de Dados : Uso do Spring Data JPA para gerenciar a comunicação com o banco de dados.
🛠️ Tecnologias Utilizadas
Ferramenta	Descrição
Java 21	Linguagem de programação principal.
Bota de mola 3	Framework para criação de aplicações Java robustas.
Segurança de primavera	Para solicitação de autenticação e autorização.
JPA / Hibernar	Para persistência de dados e mapeamento objeto-relacional.
Especialista	Gerenciador de dependências e build do projeto.
Lombok	Para reduzir código padrão em entidades e DTOs.
MySQL	Banco de dados relacional utilizado no projeto.
JWT (Java JWT)	Biblioteca para geração e validação de tokens JWT.
🚀 Como Executar o Projeto
Siga os passos abaixo para executar o projeto em seu ambiente local.

Pré-requisitos
Java 21 ou superior.
Maven 4.0 ou superior.
Git .
Um cliente de API, como Postman ou Insomnia .

📄 Endpoints da API
A tabela abaixo descreve os endpoints disponíveis na API.

Método HTTP	Ponto final	Descrição	Precisa de autenticação?	Corpo da Requisição (JSON)
POST	/login	Autentica um usuário e retorna um token JWT.	Não	{ "email": "seu-email", "senha": "sua-senha" }
GET	/topicos	Lista todos os tópicos cadastrados.	Sim	N / D
GET	/topicos/{id}	Busque um tópico específico pelo seu ID.	Sim	N / D
POST	/topicos	Cadastrar um novo tópico.	Sim	{ "titulo": "...", "mensagem": "...", "curso": "..." }
PUT	/topicos/{id}	Atualiza um tópico existente.	Sim	{ "titulo": "...", "mensagem": "...", "curso": "..." }
DELETE	/topicos/{id}	Exclui um tópico lógico.	Sim	N / D
👨‍💻 Autor
Herivelto Batista Coutinho
📜 Licença
Este projeto está sob licença MIT. Veja o arquivo LICENSE para mais detalhes.
