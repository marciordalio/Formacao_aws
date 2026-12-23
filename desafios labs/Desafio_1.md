Criei uma aplicação no benatalk

1 - create aplication

![image(5).png](../../../Downloads/image%285%29.png)

criando um ambiente simples spara testa

![image(6).png](../../../Downloads/image%286%29.png)

![image(7).png](../../../Downloads/image%287%29.png)

a ec2 

![image(8).png](../../../Downloads/image%288%29.png)

e deletei 

![image(9).png](../../../Downloads/image%289%29.png)

agora preparei um bia-app novamente

![image(10).png](../../../Downloads/image%2810%29.png)

cria um envoriment

![image(11).png](../../../Downloads/image%2811%29.png)

zipei na raiz do meu projeto do git hub e subi para o depliy o beanstalk 

![image(12).png](../../../Downloads/image%2812%29.png)

s3 

![image(14).png](../../../Downloads/image%2814%29.png)

no meu caso deu um erro de no dockerfile estava com latest e o npm chumbado

FROM node:18.08

removi  o RUN npm install -g npm@latest --loglevel=error

WORKDIR /usr/src/app

corriji tudo latest e fiz deploy novamente


![image(15).png](../../../Downloads/image%2815%29.png)

![image(16).png](../../../Downloads/image%2816%29.png)


exclui

![image(17).png](../../../Downloads/image%2817%29.png)

![image(18).png](../../../Downloads/image%2818%29.png)

vamos criar um script bash para realizar a subida do ambietne para o ebs de forma automatizada usando a imagem do ecr e o docker compose no s3 


![image(19).png](../../../Downloads/image%2819%29.png)

ecr

![image(20).png](../../../Downloads/image%2820%29.png)

uma politica que já tenho 

![image(21).png](../../../Downloads/image%2821%29.png)

subi a iagem para o ECR

![image(22).png](../../../Downloads/image%2822%29.png)


Imagem no ECR


![image(23).png](../../../Downloads/image%2823%29.png)

benastalk deploy

![image(24).png](../../../Downloads/image%2824%29.png)

ajustei a rota para o meu endereço

![image(25).png](../../../Downloads/image%2825%29.png)

pronto site em pe porém faltou rodar as migrations

![image(26).png](../../../Downloads/image%2826%29.png)

entrei no container vi as vars com printenV : grep DB_

e dps rodei as migrations

estava com erro na hora de rodar migrations dava erro verifiqeui com esse comando se a conexaõ do banco estava aberta ou fechada estava fechada entao adicionaei no security gorup do rds para liberar 5432 para benastalk

timeout 5 bash -c '</dev/tcp/bia-db-alb.ce5kkmys4ak1.us-east-1.rds.amazonaws.com/5432' && echo ABRIU || echo FECHADA


![image(27).png](../../../Downloads/image%2827%29.png)


rodei as migrations

![image(28).png](../../../Downloads/image%2828%29.png)

funcionando com sucesos 

![image(29).png](../../../Downloads/image%2829%29.png)

LOgs:

![image(30).png](../../../Downloads/image%2830%29.png)


**Aula Extra: Solucionando problemas e debugando o processo de deploy no Beanstalk da BIA**

work-tier - processa tipo fila para emails nao sirono mais assciorno

uma benastaljk outra ec2

