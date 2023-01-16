# Definicao Tecnologica
Considerando-se que o projeto se trata de uma aplicação web, a linguagem escolhida para ser utilizada é JavaScript. A estrutura das páginas segue o padrão HTML e suas estilizações são definidas usando CSS.

Para tornar o desenvolvimento mais pratico e fluido, o framework React (https://reactjs.org/) é utilizado por toda a aplicação. É a partir dele que são geradas todas as páginas e componentes da interface. [O React geralmente é utilizado em conjunto com o JSX](https://reactjs.org/docs/introducing-jsx.html), uma extensão de sintaxe para o JavaScript que permite incorporar elementos HTML à linguagem. Entretanto, nossa aplicação vai usar o React juntamente com typescript, para podermos obter tipagem estática, que não seria possível usando com o javascript.

No que tange ao backend, iremos usar express.js para construir nossa API rest, alem do ORM Prisma para fazer a persistencia no banco de dados.
O banco de dados usado será o PostgreSQL(relacional) e mongoDB(nao relacional).