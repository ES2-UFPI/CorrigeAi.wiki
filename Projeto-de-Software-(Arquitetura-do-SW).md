# Visao Geral

O projeto fará uso do padrão arquitetural MVC (model view controller), sendo o modelo a base de dados da aplicação, view a interface gráfica disponibilizada aos usuários e controller é o componente responsável por disparar as ações requisitadas pelos usuários.

![Screenshot from 2023-01-18 22-46-50](https://user-images.githubusercontent.com/47484699/213336373-c9433e15-3db7-4d28-ab84-282134aedc21.png)


# Detalhamento dos módulos
A comunicação entre os módulos é feita utilizando JSON , para aproveitar as facilidades do JavaScript e do motor Node.js .

# Diagrama de implantação
![](https://user-images.githubusercontent.com/35118969/158704403-c0c1456c-7c3d-4d32-8be4-dc976d6d205a.png)

Na aplicação web, o cliente se comunicará com o servidor (REST API) através de requisições https. Este servidor de aplicação está aprimorado em um serviço, e irá comunicar-se com o banco de dados, que deve estar hospedado em outro servidor.
# Definição Tecnológica

As tecnologias usadas serao ‘React JS’ para a contruçao da interface gráfica, ‘MongoDB’ para a a persistencia de dados, ‘nodejs’ e ‘express’ para realizar a comunicaçao entre a base de dados e a interface gráfica.