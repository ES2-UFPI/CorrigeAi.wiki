# Visao Geral
![68747470733a2f2f692e696d6775722e636f6d2f494364495730752e706e67](https://user-images.githubusercontent.com/99376373/212588864-a1ffca77-902e-4369-bb9c-cd151af1c577.png)

O sistema do CorrigeAi segue o padrão arquitetural em executivos. Nesses casos, três modalidades foram adotadas: Visualização, Lógica e Dados.

A camada de Visualização representa a interface com a qual o cliente da aplicação interagirá. Ela é responsável por exibir os dados da aplicação de forma inteligível e intuitiva pelo cliente, além de receber os eventos acionados por esse e tratá-los rastreados (geralmente, atraiu uma outra entidade, mas também é possível que os eventos alterem apenas a visualização e não os dados).

A camada da Lógica é responsável por implementar as regras de negocio  e verificar a validade ou invalidação das ações que os usuários tentam tomar. Por exemplo, a camada da Lógica deve verificar se determinado aluno fez a atividade ou não.

A camada de Dados interage com o banco de dados da aplicação diretamente. Ela pode ler, alterar ou deletar os dados da aplicação.

A comunicação entre as três etapas deve ser dada apenas nas instruções indicadas pelo diagrama. Isto é, a camada de Visualização não pode interagir com a camada de Dados diretamente, é sempre necessária a intervenção da camada Lógica(API rest). A razão disso se dá pelo fato de que, por descuido ou até por malícia, um cliente pode tentar alterar os dados da aplicação de forma que as regras desta sejam violadas; Assim, a camada Lógica deve primeiro verificar a validade de uma determinada operação antes de passá-la para a camada de Dados.