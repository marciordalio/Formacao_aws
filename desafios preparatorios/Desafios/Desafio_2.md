# Projeto BIA, Parte 2: ECS, ALB, RDS, Pipeline e CloudFront

> Continuação do projeto da **Mentoria Desafios Fundamentais da Formação AWS**.
> Aqui a aplicação sai do Docker Compose e vai para a AWS com **ECS + ALB + RDS**, ganha **CI/CD** com CodePipeline, domínio no **Route 53** e **CloudFront** na frente do ALB.

---

## 1. Rede e segurança

### 1.1 Security Groups

Criei **três Security Groups**:

![image(20).png](../../imagens/images/image%2820%29.png)

![image(21).png](../../imagens/images/image%2821%29.png)

![image(22).png](../../imagens/images/image%2822%29.png)

---

## 2. Load Balancer e Target Group

Criei o **ALB** (Application Load Balancer) e o **Target Group**:

![image(23).png](../../imagens/images/image%2823%29.png)

![image(24).png](../../imagens/images/image%2824%29.png)

![image(25).png](../../imagens/images/image%2825%29.png)

---

## 3. ECS

### 3.1 Cluster

![image(26).png](../../imagens/images/image%2826%29.png)

### 3.2 Service

![image(27).png](../../imagens/images/image%2827%29.png)

![image(28).png](../../imagens/images/image%2828%29.png)

![image(29).png](../../imagens/images/image%2829%29.png)

### 3.3 DNS do ALB

Peguei o **DNS do ALB**:

![img_1.png](../../imagens/images/img_1.png)

---

## 4. Banco de dados (RDS)

Criei o **RDS**:

![image(30).png](../../imagens/images/image%2830%29.png)

### 4.1 Apontando a aplicação para o ALB

Direcionei o endpoint do ALB para o `Dockerfile`:

![image(31).png](../../imagens/images/image%2831%29.png)

### 4.2 Deploy

![image(32).png](../../imagens/images/image%2832%29.png)

![image(33).png](../../imagens/images/image%2833%29.png)

![image(34).png](../../imagens/images/image%2834%29.png)

### 4.3 Conectando a aplicação ao RDS

Para conectar ao banco:

1. Coloquei o **endpoint do RDS** na configuração.
2. Fiz o **deploy novamente**.
3. Adicionei o **Security Group** `bia-dev`.
4. Rodei as **migrations**.

![image(35).png](../../imagens/images/image%2835%29.png)

![image(36).png](../../imagens/images/image%2836%29.png)

---

## 5. Pipeline de CI/CD (CodePipeline)

Criei um **Pipeline**, que é o fluxo automatizado de build e deploy:

![image(37).png](../../imagens/images/image%2837%29.png)

### 5.1 Conexão com o GitHub

Conectei o pipeline ao meu GitHub:

![image(39).png](../../imagens/images/image%2839%29.png)

### 5.2 Build

Usei o projeto de build, que será o arquivo JSON:

![img_2.png](../../imagens/images/img_2.png)

### 5.3 Deploy com ECS

![img_3.png](../../imagens/images/img_3.png)

![img_4.png](../../imagens/images/img_4.png)

### 5.4 Troubleshooting

#### Erro 1: login em um ECR que não existe

O build tentava fazer login em um repositório **ECR** que não existia.

![img_5.png](../../imagens/images/img_5.png)

![img_6.png](../../imagens/images/img_6.png)

**Solução:** coloquei o **meu ECR** no `buildspec` e disparei o pipeline novamente.

![img_7.png](../../imagens/images/img_7.png)

#### Erro 2: falta de permissão na Role

**Solução:** adicionei a permissão necessária à **Role** do pipeline.

![img_8.png](../../imagens/images/img_8.png)

#### Aprovação manual

Configurei o pipeline para **pedir aprovação antes do build e do deploy**:

![img_9.png](../../imagens/images/img_9.png)

![img_10.png](../../imagens/images/img_10.png)

![img_11.png](../../imagens/images/img_11.png)

![img_12.png](../../imagens/images/img_12.png)

---

## 6. HTTPS e domínio

### 6.1 Listener com certificado

No ALB, adicionei o **listener** apontando para o **certificado**:

![img_13.png](../../imagens/images/img_13.png)

### 6.2 Record no Route 53

Criei o **record**:

![img_14.png](../../imagens/images/img_14.png)

![img_15.png](../../imagens/images/img_15.png)

---

## 7. Dois ambientes: `bia` e `bia-dev`

A ideia é ter um **segundo service** com um endpoint diferente, para separar produção e dev.

Para isso criei um **novo Target Group**.

### 7.1 Como o tráfego flui

```text
Listener (porta 80 = bia | 443 = bia-dev)   ← "ouve" as requisições que chegam
│
▼  (regra: encaminhar para...)
Target Group (tg-bia)
│
├──▶ task 1 (porta dinâmica na EC2, us-east-1a)
└──▶ task 2 (porta dinâmica na EC2, us-east-1a)

Target Group (tg-bia-dev)
│
├──▶ task 1 (porta dinâmica na EC2, us-east-1b)
└──▶ task 2 (porta dinâmica na EC2, us-east-1b)
```

### 7.2 Associando cada service ao seu Target Group

Para registrar as **portas altas (dinâmicas)** e definir **quais tasks recebem esse tráfego**, entro no **ECS**, escolho o **service** e defino o Target Group:

- service `bia-dev` → `tg-bia-dev`
- service `bia` → `tg-bia`

![img_16.png](../../imagens/images/img_16.png)

### 7.3 Route 53 para o domínio `-dev`

![img_17.png](../../imagens/images/img_17.png)

### 7.4 Regra no Listener

No listener, toda vez que a requisição chegar em **dev**, vai para o `tg-bia-dev`:

![img_18.png](../../imagens/images/img_18.png)

### 7.5 Alterações e push

Fiz alterações no código e dei push:

![img_19.png](../../imagens/images/img_19.png)

![img_20.png](../../imagens/images/img_20.png)

### 7.6 Listeners

![img_21.png](../../imagens/images/img_21.png)

Defini que, quando o host for **dev**, o tráfego vai para o `tg-bia-dev`:

![img_22.png](../../imagens/images/img_22.png)

![img_23.png](../../imagens/images/img_23.png)

Resultado: **dois Target Groups**, um para cada ambiente.

---

## 8. CloudFront (não expor o ALB)

Evolução da arquitetura: usar o **CloudFront** na frente para **não expor o ALB** diretamente.

![img_24.png](../../imagens/images/img_24.png)

![img_25.png](../../imagens/images/img_25.png)

![img_26.png](../../imagens/images/img_26.png)

![img_27.png](../../imagens/images/img_27.png)

![img_28.png](../../imagens/images/img_28.png)

Alterei o endpoint no `Dockerfile` e coloquei o **endpoint padrão**:

![img_29.png](../../imagens/images/img_29.png)

### 8.1 Buckets S3

Criei **outro bucket S3**, para cada ambiente ter seu próprio front (dev e prod; o de dev em inglês):

![img_30.png](../../imagens/images/img_30.png)

![img_31.png](../../imagens/images/img_31.png)

### 8.2 Fechando o ALB

> **Problema:** o ALB estava exposto, com conexões vindo de qualquer lugar, e podia sofrer ataques.
> **Solução:** deixá-lo **privado**, aceitando requisições **somente do CloudFront**.

Troquei para receber somente o tráfego da CDN:

![img_32.png](../../imagens/images/img_32.png)

E no ALB:

![img_33.png](../../imagens/images/img_33.png)


## Conclusão

A BIA agora roda na AWS com **ECS + ALB + RDS**, deploy automatizado via **CodePipeline**, ambientes separados (`bia` e `bia-dev`), HTTPS com domínio no **Route 53** e **CloudFront** protegendo o ALB, tudo com atenção ao equilíbrio entre **segurança e custo**.