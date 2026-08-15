API REST com Node.js e Express
Desenvolvimento da API REST — 11/08/2026
Foram trabalhados conceitos fundamentais de desenvolvimento backend, incluindo criação de rotas, utilização dos métodos HTTP, manipulação de dados em formato JSON e implementação das operações básicas de um CRUD.
Tecnologias utilizadas
O projeto utiliza as seguintes tecnologias e ferramentas:
•	Node.js — ambiente de execução JavaScript;
•	Express — framework utilizado para construção da API;
•	JavaScript — linguagem utilizada no desenvolvimento;
•	Nodemon — reinicialização automática do servidor durante o desenvolvimento;
•	Git — controle de versão;
•	GitHub — armazenamento e versionamento remoto;
•	Visual Studio Code — ambiente de desenvolvimento;
•	Postman — testes das requisições HTTP.
Arquivo responsável por inicializar o servidor da aplicação.
Exemplo:
import app from "./src/app.js";

const port = 3000;

app.listen(port, () => {
    console.log(`Servidor rodando em http://localhost:${port}`);
});
src/app.js
Arquivo principal da aplicação Express.
Nele são configuradas as rotas, requisições e respostas utilizadas pela API.
Executando a aplicação
Para executar utilizando o Nodemon:
npm run dev
Também é possível iniciar diretamente pelo Node.js:
node server.js
Por padrão, o servidor poderá ser acessado através de:
http://localhost:3000
Códigos de status HTTP
A API pode utilizar códigos HTTP para indicar o resultado das operações.
Status	Significado
200 OK	Requisição executada com sucesso
201 Created	Registro criado com sucesso
400 Bad Request	Dados enviados são inválidos
404 Not Found	Registro não encontrado
500 Internal Server Error	Erro interno da aplicação
Testes com Postman
O Postman pode ser utilizado para testar as rotas da API.
Exemplo — GET
Método:
GET
URL:
http://localhost:3000/alunos
Exemplo — POST
Método:
POST
URL:
http://localhost:3000/alunos
No Postman:
Body → raw → JSON
Exemplo:
{
    "id": 6,
    "nome": "José",
    "curso": "ADS"
}
Clique em Send para enviar a requisição.

Versionamento com Git
Verificar os arquivos modificados:
git status
Adicionar alterações:
git add .
Criar um commit:
git commit -m "Descrição da alteração"
Enviar as alterações:
git push
Receber alterações do repositório remoto:
git pull
Conceitos estudados
Com esta etapa do projeto são praticados conceitos relacionados a:
•	desenvolvimento backend;
•	arquitetura REST;
•	Node.js;
•	Express;
•	JavaScript;
•	requisições HTTP;
•	respostas HTTP;
•	rotas;
•	parâmetros de rota;
•	JSON;
•	CRUD;
•	códigos de status HTTP;
•	Postman;
•	Git;
•	GitHub.
•	
