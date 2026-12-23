# Projeto BIA: Desafios Fundamentais da Formação AWS

> Projeto finalizado na **Mentoria Desafios Fundamentais da Formação AWS**, do Henrylle Maia.

## Resumo

Iniciei a jornada preparando o ambiente de trabalho, da VM Linux até a instalação das principais dependências: **AWS CLI, Docker, VS Code, DBeaver e SAM**.

Outra etapa interessante foi a instalação e ativação do agente de IA **Amazon Q CLI** (hoje **Kiro CLI**), que vai nos acompanhar durante a Formação AWS.

Com o setup concluído, baixei um projeto em **Node.js com React** e o coloquei para rodar localmente via Docker, tanto a parte web quanto o banco relacional **PostgreSQL**.

Além de estabelecer a comunicação entre a aplicação e o banco, também me conectei diretamente ao banco via **DBeaver** para validação.

Repositório do projeto: <https://github.com/henrylle/bia>

---

## Parte 1: Rodando o projeto BIA localmente

### 1.1 Configurar o Docker sem `sudo`

Para usar o Docker sem precisar de `sudo` a cada comando, crie o grupo `docker` e adicione seu usuário a ele:

```bash
sudo groupadd docker
sudo usermod -aG docker $USER
```

### 1.2 Clonar o projeto

Cloneei o projeto da BIA:

![image (1).png](../images/image%20(1).png)

![image (2).png](../images/image%20(2).png)

### 1.3 Entendendo a arquitetura

O `docker compose` sobe **dois containers**:

| Container    | Função                    | Porta (host:container) |
|--------------|---------------------------|------------------------|
| **server**   | Aplicação BIA (VM/local)  | `3001:8080`            |
| **database** | Banco de dados PostgreSQL | `5433:5432`            |

É possível acessar a aplicação **por fora** e **por dentro** do container:

![image (3).png](../images/image%20(3).png)

### 1.4 Subindo o ambiente (por fora do container)

```bash
docker compose up -d
```

![image (4).png](../images/image%20(4).png)

Acesse `http://localhost:3001`. Na primeira vez deu erro, então inspecionei os logs para descobrir o motivo:

![image (5).png](../images/image%20(5).png)

**Causa:** faltou rodar as **migrations**.

![image (6).png](../images/image%20(6).png)

Depois de rodar as migrations, acessei o `localhost` novamente e a aplicação funcionou:

![image (7).png](../images/image%20(7).png)

### 1.5 Acessando por dentro do container

![image (8).png](../images/image%20(8).png)

![image (9).png](../images/image%20(9).png)

### 1.6 Conectando ao banco com o DBeaver (por fora do container)

![image (10).png](../images/image%20(10).png)

![image (11).png](../images/image%20(11).png)

Configure a conexão de acordo com o `docker-compose.yml` (host `localhost`, porta `5433`):

![image (12).png](../images/image%20(12).png)

### 1.7 Acessando o banco por dentro do container

![image (13).png](../images/image%20(13).png)

---

## Parte 2: Ambiente na AWS

### 2.1 Instalando o Amazon Q CLI (Kiro CLI)

Instalei o CLI a partir do link do Kiro CLI.

### 2.2 Criando a conta AWS

![image (14).png](../images/image%20(14).png)

### 2.3 Abrindo o projeto pelo CloudShell

1. Abri o **CloudShell**.
2. Baixei o projeto **bia dev**.
3. Rodei o script `validar_recurso_zona A`.

### 2.4 Security Group

Criei um **Security Group**:

![image (15).png](../images/image%20(15).png)

### 2.5 IAM Role

Criei uma **Role** com permissão de **SSM**:

![image (16).png](../images/image%20(16).png)

### 2.6 Instância EC2 `bia-dev`

Criei a instância **bia-dev** usando:

- o **Security Group** criado acima;
- a **Role** com acesso **SSM**.

Em seguida, rodei o script abaixo (user data) para instalar tudo que a aplicação precisa: Docker, Node, Git, AWS CLI, Python etc.

![image (17).png](../images/image%20(17).png)

#### Script de provisionamento

```bash
#!/bin/bash

# Instalar Docker, Git, jq e AWS CLI
sudo yum update -y
sudo yum install git -y
sudo yum install docker -y
sudo yum install jq -y

# Instalar AWS CLI v2
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo yum install unzip -y
unzip awscliv2.zip
sudo ./aws/install
rm -rf awscliv2.zip aws/

# Permissões do Docker para os usuários
sudo usermod -a -G docker ec2-user
sudo usermod -a -G docker ssm-user
id ec2-user ssm-user
sudo newgrp docker

# Ativar Docker
sudo systemctl enable docker.service
sudo systemctl start docker.service

# Instalar Docker Compose 2
sudo mkdir -p /usr/local/lib/docker/cli-plugins
sudo curl -SL https://github.com/docker/compose/releases/download/v2.23.3/docker-compose-linux-x86_64 -o /usr/local/lib/docker/cli-plugins/docker-compose
sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose

# Adicionar swap
sudo dd if=/dev/zero of=/swapfile bs=128M count=32
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
sudo echo "/swapfile swap swap defaults 0 0" >> /etc/fstab

# Instalar Node e npm
curl -fsSL https://rpm.nodesource.com/setup_21.x | sudo bash -
sudo yum install -y nodejs

# Configurar Python 3.11 e uv para uso com MCP servers da AWS
sudo dnf install python3.11 -y
sudo ln -sf /usr/bin/python3.11 /usr/bin/python3
sudo -u ec2-user bash -c 'curl -LsSf https://astral.sh/uv/install.sh | sh'
echo 'export PATH="$HOME/.local/bin:$PATH"' >> /home/ec2-user/.bashrc
```

### 2.7 Conectando na instância

Conectei na EC2 via **SSM** (Session Manager).

### 2.8 Subindo a BIA na EC2

1. Clonei o projeto BIA: <https://github.com/henrylle/bia>
2. Rodei o `docker compose`.
3. Acessei a aplicação:

![image (18).png](../images/image%20(18).png)

![image (19).png](../images/image%20(19).png)

### 2.9 Instalando o Kiro CLI dentro da EC2

Mesmo passo da instalação local:

```bash
curl --proto '=https' --tlsv1.2 -sSf 'https://desktop-release.q.us-east-1.amazonaws.com/latest/kirocli-x86_64-linux.zip' -o 'kirocli.zip'

unzip kirocli.zip
./kirocli/install.sh

kiro-cli
```

---

## Conclusão

Ambiente local e ambiente AWS configurados, aplicação **BIA** rodando em containers (web + PostgreSQL) e banco validado via **DBeaver**.

**Bora pro próximo! 🚀**