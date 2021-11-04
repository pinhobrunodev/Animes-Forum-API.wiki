- Criar rede docker para sistema : 

 <code>docker network create animes-forum-net</code>
 
 
- Subir a imagem do postgres:12-apline :

 <code>docker pull postgres:12-alpine</code>
  
  
- Testando o perfil  dev com Postgresql no Docker

 <code>docker run -p 5432:5432 --name animes-forum-pg12 --network animes-forum-net -e POSTGRES_PASSWORD=1234567 -e POSTGRES_DB=db_animes_forum postgres:12-alpine</code>

 OBS: Nesse momento , você precisará trocar o perfil do "application.properties" para "dev", além disso ,  vai ser gerado um arquivo "create.sql" , com as informações do Banco , neste momento você vai precisar ir no pgAdmin , criar um banco  com o "Maintance Base" com o valor : "db_animes_forum" e colocar no "Query Tool" todo script gerado do "create.sql" e apertar no "Run".