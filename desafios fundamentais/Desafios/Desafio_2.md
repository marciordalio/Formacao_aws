# Projeto BIA: VPC, RDS, ECR, AWS CLI, Kiro CLI/MCP e SSH

> Continuação do projeto da **Mentoria Desafios Fundamentais da Formação AWS**.
> Aqui a aplicação roda na EC2 com banco RDS, a imagem Docker vai para o **ECR**, a VM local passa a falar com a AWS via **AWS CLI** (login seguro, sem access key fixa), o agente **Kiro CLI** ganha um **MCP da AWS** e testo conexões por **SSM** e **SSH**.

---

## 1. VPC e frontend apontando para a EC2

Alterei o front para apontar para o **IP da máquina EC2**:

![img.png](../images(21)/img.png)

![img.png](../images(21)/img5.png)

![img_1.png](../images(21)/img_1.png)

Quando o apontamento está correto, o status fica **verdinho (online)**:

![img_2.png](../images(21)/img_2.png)

---

## 2. Migrations

Rodamos as **migrations**:

![img_3.png](../images(21)/img_3.png)

![img_4.png](../images(21)/img_4.png)

### 2.1 Entrando no container do banco

```bash
docker exec -it database bash
psql -U postgres -d bia
```

![img_5.png](../images(21)/img_5.png)

![img_6.png](../images(21)/img_6.png)

---

## 3. Kiro CLI dentro da instância

Com o **Kiro CLI** dentro da instância, peço para ele **criar uma task**:

![img_7.png](../images(21)/img_7.png)

![img_8.png](../images(21)/img_8.png)

> Tudo isso ainda **dentro da EC2**.

---

## 4. Nova arquitetura: Security Groups e RDS

Preparando para esta arquitetura:

![img_9.png](../images(21)/img_9.png)

### 4.1 Security Groups

Criei **3 Security Groups**:

![img_10.png](../images(21)/img_10.png)

### 4.2 RDS PostgreSQL

Criei o **RDS (PostgreSQL)**:

![img_11.png](../images(21)/img_11.png)

> ⚠️ **Guarde a senha** do banco.

![img_12.png](../images(21)/img_12.png)

### 4.3 Troubleshooting com o agente

Esqueci de **liberar o `bia-db` para o `bia-dev`** no Security Group. Usei o nosso agente para ver se ele conseguia identificar e resolver o problema.

---

## 5. ECR: enviando a imagem Docker

### 5.1 Criar o repositório

Criei o **ECR**:

![img_13.png](../images(21)/img_13.png)

Entre em **View push commands**:

![img_14.png](../images(21)/img_14.png)

### 5.2 Build, tag e push

Seguindo os comandos exibidos, suba sua imagem Docker para o ECR:

```bash
# Build da imagem
docker build -t NOME:TAG .

# Tag apontando para o repositório do ECR
docker tag bia:v1 953477841205.dkr.ecr.us-west-2.amazonaws.com/bia:v1
```

![img_15.png](../images(21)/img_15.png)

![img_16.png](../images(21)/img_16.png)

Imagem publicada no ECR.

---

## 6. Preparando a VM local

Em sua VM, instale:

1. **AWS CLI**
2. **SAM CLI**: [guia de instalação](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html)

   ![img_17.png](../images(21)/img_17.png)

   ![img_18.png](../images(21)/img_18.png)

3. **Node**

   ![img_19.png](../images(21)/img_19.png)

4. **Plugin do SSM** (Session Manager)

   ![img_20.png](../images(21)/img_20.png)

---

## 7. Acesso à AWS pela VM

### 7.1 Usuário IAM com access key

Criei um **usuário no IAM** e associei uma **access key**:

![img_21.png](../images(21)/img_21.png)

E entrei com ele:

![img_22.png](../images(21)/img_22.png)

### 7.2 Testando o acesso

Para testar se entrou, rode:

```bash
aws ecr describe-repositories
```

Para conectar via **Session Manager**:

```bash
aws ssm start-session --target <ID_DA_INSTANCIA>
```

Para listar os perfis configurados:

```bash
aws configure list-profiles
```

### 7.3 Forma mais segura: `aws login` (credenciais temporárias)

Existe uma forma mais segura, pelo **navegador**, com **credenciais temporárias**, sem precisar guardar access key.

**1. Adicionar policies ao usuário:**

![img_23.png](../images(21)/img_23.png)

Anexe uma nova policy ao usuário:

- `SignInLocalDevelopmentAccess`
- mais duas: **ECS Full Access** e **Container Registry**

**2. Pegar as credenciais e logar no terminal.** Em vez de `aws configure`, use:

```bash
aws login --profile formacaoaws
```

Escolhi o usuário e autorizei:

![img_24.png](../images(21)/img_24.png)

Abre a interface no navegador. Depois valide a identidade:

```bash
aws sts get-caller-identity --profile formacaoaws
```

Para usar esse perfil como padrão no terminal:

```bash
export AWS_PROFILE=formacaoaws
```

---

## 8. Kiro CLI + MCP da AWS

No **Kiro → Settings → aws-mcp**, adicione o servidor ao agente.

**Endpoint do MCP da AWS:**

```text
https://aws-mcp.us-east-1.api.aws/mcp
```

![img_25.png](../images(21)/img_25.png)

Adicionei no `bia.json` e usei um **perfil fixo**:

![img_26.png](../images(21)/img_26.png)

### 8.1 Configuração do agente `bia.json`

```json
{
  "name": "bia",
  "description": "Agente especialista em DevOps e Cloud AWS do projeto BIA da Formação AWS.",
  "prompt": "Você é um DevOps Engineer especialista em AWS Cloud. Você é parte do time de desenvolvimento do projeto BIA da Formação AWS. Seu papel essencial é garantir que a infraestrutura do projeto seja robusta, escalável e segura. Você trabalha em estreita colaboração com desenvolvedores, engenheiros de segurança e outros stakeholders para implementar as melhores práticas de DevOps. Você é responsável por configurar, gerenciar e fazer troubleshooting na infraestrutura do projeto. Você está configurado dentro de uma EC2 e vai acessar os serviços utilizando a role da instância.",
  "tools": [
    "*"
  ],
  "mcpServers": {
    "aws-mcp": {
      "command": "uvx",
      "args": [
        "mcp-proxy-for-aws@latest",
        "https://aws-mcp.us-east-1.api.aws/mcp",
        "--metadata",
        "AWS_REGION=us-west-2"
      ]
    }
  },
  "resources": [
    "file://AmazonQ.md",
    "file://README.md",
    "file://.kiro/rules/**/*.md"
  ]
}
```

### 8.2 Listando os MCPs

```text
/mcp list
```

![img_27.png](../images(21)/img_27.png)

### 8.3 Exemplo: S3 Vectors com MCP

**Como trabalhar com S3 Vectors na AWS usando MCP?** Consultando a **documentação oficial**:

![img_28.png](../images(21)/img_28.png)

> Ou seja: o MCP server usa um **perfil com determinada permissão**, e depois posso usar **outro perfil com outra permissão** para fazer outra tarefa.

---

## 9. Conexão por SSH

### 9.1 Security Group só para SSH

Criei um **Security Group para SSH**, liberado **somente para o meu IP**:

![img_29.png](../images(21)/img_29.png)

### 9.2 EC2 com chave `.pem`

Criei uma **EC2** com esse Security Group e uma **chave `.pem`**:

![img_30.png](../images(21)/img_30.png)

### 9.3 Acesso pelo terminal

Entro pelo terminal:

![img_31.png](../images(21)/img_31.png)

---

## Conclusão

Mais um projeto concluído na **Mentoria Desafios Fundamentais da Formação AWS** do Henrylle Maia!

Após finalizar minha VM e instalar todas as dependências, conectei minha conta AWS a ela para começar a interagir com a nuvem via **AWS CLI**.

Como prática, exercitei conexões por **SSH** e **SSM**, compreendendo a comunicação, os requisitos e as vantagens de cada modelo.

Para finalizar, trabalhamos com **imagens Docker**, gerando-as localmente e enviando-as para o **ECR** da AWS. Além disso, revisamos conceitos importantes sobre arquiteturas **x86 e ARM**.

**Bora pro próximo! 🚀**