API REST com Node.js e Express
Etapa de Desenvolvimento — 04/08/2026
Esta branch contém a etapa inicial do desenvolvimento de uma API REST utilizando Node.js, Express e JavaScript.
O objetivo desta versão é apresentar a estrutura básica de uma aplicação backend com Express, compreender o funcionamento de um servidor HTTP e iniciar a criação de rotas para comunicação entre cliente e servidor.
Primeira rota
A rota principal 
app.get("/", (req, res) => {
 res.send("Minha API REST com Express!");
});
Instalação
1. Verificar o Node.js
node --version
2. Verificar o npm
npm --version
3. Instalar as dependências
Dentro da pasta do projeto:
npm install
O npm instalará as dependências definidas no arquivo package.json.
Executando a API
Para executar diretamente pelo Node.js:
node server.js
Para executar utilizando Nodemon:
npm run dev
O Nodemon reinicia automaticamente a aplicação quando alterações são realizadas no código.
Depois de iniciar a aplicação, acesse:
http://localhost:3000
A resposta esperada da rota inicial é:
Minha API REST com Express!
Isso confirma que o servidor Express está funcionando corretamente.
Git e GitHub
O Git é utilizado para controlar as diferentes versões do projeto.
Verificar alterações
git status
Adicionar arquivos
git add .
Criar um commit
git commit -m "Descrição da alteração"
Enviar alterações para o GitHub
git push
Receber atualizações
git pull
