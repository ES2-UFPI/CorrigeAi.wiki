# Preparando ambiente de desenvolvimento

## Instalando VScode
Primeiramente vamos instalar o editor de código em nossa maquina, escolhemos o VScode para nosso exemplo, pois é bem leve e acessível. Basta acessar o link para download [VScode](https://code.visualstudio.com/) e escolher a plataforma adequada (windows ou linux). Após o download do VScode basta executa-lo e apertar "next" para opções.

![image](https://user-images.githubusercontent.com/62776981/212574675-405e98d8-5c13-42cb-985f-65e188b35d5b.png)

## NodeJS
Para nossa aplicação escolhemos trabalhar com framework **React** para o front-end e **NodeJS** no back-end. Consequentemente, precisamos instalar o Node em nossa maquina para conseguir rodar nossa aplicação localmente, pois o Node é a tecnologia usada para executar o javascript fora do navegador. Além disso, o gerenciador de pacotes *npm* também é instalado junto com o Node, para instalar as dependências que serão utilizadas no projeto.  

A instalação é simples, basta acessar o link [Node](https://nodejs.org/pt-br/) para acessar a documentação, e baixar o Node. 

![image](https://user-images.githubusercontent.com/62776981/212575259-e6bd7499-d9dc-4018-9ceb-fd67391bb691.png)

Baixe a versão LTS para garantir a estabilidade e compatibilidade da aplicação.

Após baixar execute o instalador e prossiga. Logo mais, verifique se instalou tudo corrtamente, abrindo o prompt de comandos e digitando:
```
node -v  
npm -v 
```
Se tudo ocorreu bem, a versão instalada vai ser mostrada.

## Iniciando o projeto em React 
Apresentando brevemente o que é React, esse é um framework de javascript usado para criação de interfaces. Ele é baseado em componentes, onde uma tela é composta por eles, e podem ser manipuladas individualmente. Dessa forma, facilitando a construção das interfaces. 

Com essa ideia de componentes, é possível fazer a reutilização dos mesmos durante a criação. Tornando-o flexível.

Uma das formas de iniciar um projeto em React é usando o **Create-react-app**, usando o "npx" que é um [package runner que vem com npm 5.2+](https://medium.com/@maybekatz/introducing-npx-an-npm-package-runner-55f7d4bd282b), cujo vem junto a instalação do Node. Portanto, basta usar o comando: 
```
npx create-react-app my-app
```
Dessa maneira, o projeto React vai estar pronto para rodar. Basta entrar no diretório do projeto, e usar o comando: 

```
cd my-app 
npm start
``` 

## Com typescript
Entretanto, nossa aplicação vai usar o React juntamente com typescript, para podermos obter tipagem estática, que não seria possível usando com o javascript. 

Dessa forma, exige uma maneira diferente no uso do comando. Acrescentando o ```--template typescript```. Diante disso, o formato dos arquivos irão mudar para .tsx ao invés de .js, além da criação do arquivo tsconfig.json, que são as configurações do typescript dentro do projeto. Logo, o comando ficaria da seguinte forma: 
```
npx create-react-app my-app --template typescript
```
![image](https://user-images.githubusercontent.com/62776981/212580741-bf839ae0-4448-4367-9d9b-aa67c39c2abb.png)

## MongoDB








