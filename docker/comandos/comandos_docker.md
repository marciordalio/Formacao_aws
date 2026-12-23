# Docker - Comandos Essenciais

## `docker run`
Executa uma imagem e cria um novo container.

```bash
docker run -d --rm --name my-apache-app -p 8080:80 -v "$PWD":/usr/local/apache2/htdocs/ httpd:2.4
```

| Flag | Descrição |
|------|-----------|
| `-d` | Roda em segundo plano (detached) |
| `--rm` | Quando o container para, é excluído automaticamente — não aparece nem no `ps` nem no `ps -a` |
| `--name` | Define um nome para o container |
| `-p 8080:80` | Mapeia porta do host → porta do container |
| `-v <seu>:<container>` | Compartilha uma pasta entre seu computador e o container |

### Sobre o `-v`
```
-v "$PWD":/usr/local/apache2/htdocs/
```
- **Antes dos `:`** → pasta no **seu** computador (`$PWD` = diretório atual)
- **Depois dos `:`** → pasta **dentro do container** (onde o Apache serve os arquivos)

> Os dois juntos funcionam como uma pasta compartilhada: você edita no seu computador, o container reflete em tempo real.

---

## Listando Containers

```bash
docker ps         # lista containers em execução
docker ps -a      # lista todos, incluindo os parados
```

---

## Parando e Removendo

```bash
docker stop <container>   # para o container
```

> Com `--rm`: parou → excluiu. Não aparece em `ps` nem em `ps -a`.

---

## Outros Comandos

```bash
docker pull <imagem>          # baixa uma imagem do Docker Hub

docker exec -ti <container>   # entra dentro do container (terminal interativo)

docker volume ls              # lista os volumes existentes

docker inspect <volume>       # informações detalhadas do volume

docker logs <container>       # exibe o log de execução do container
docker logs -f <container>    # acompanha o log em tempo real (follow)
```


chmod 400 minha-chave.pem
ssh -i minha-chave.pem ec2-user@IP_PUBLICO

docker -t nome


compose 

-docker compose up -v (apaga volume)

posso ter dois compose


docker-compose.aws.yml : 3002
docker-compose.yml : 5004

docker compose -f nome (docker compose)

build:
context: .
dockerfile: Dockerfile.aws
context: . diz que o build usa a pasta atual.
dockerfile: Dockerfile.aws diz qual Dockerfile usar. Aqui é o mesmo papel do -f, só que para o docker build.


Escrita	Onde os dados ficam no seu PC	Nome
pgdata:/var/lib/postgresql	numa área do Docker, com o nome que você escolheu	volume nomeado
./pgdata:/var/lib/postgresql	na pasta pgdata, ao lado do docker-compose.yml	bind mount
/home/voce/dados:/var/lib/postgresql	exatamente nessa pasta	bind mount
/var/lib/postgresql (sem :)	numa área do Docker, com um nome aleatório	volume anônimo
