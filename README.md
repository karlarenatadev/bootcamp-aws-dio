# 🧠 Análise de Reviews com IA na AWS

Este projeto apresenta uma arquitetura de dados para análise de textos (reviews e feedbacks), utilizando serviços da AWS para ingestão, processamento, análise com inteligência artificial e visualização de dados.

![Arquitetura do Projeto](./arquitetura-aws-dio.png)

---

## 🎯 Objetivo

Construir um pipeline escalável capaz de:

- Receber dados não estruturados (texto)
- Processar e limpar os dados
- Aplicar análise de sentimento e extração de informações
- Gerar insights para tomada de decisão

---

## 🏗️ Arquitetura

Fluxo da solução:

1. Upload de arquivos no Amazon S3 (camada RAW)  
2. Disparo de evento que aciona AWS Lambda  
3. Lambda orquestra o envio para processamento em EC2  
4. EC2 realiza pré-processamento dos dados com suporte do EBS  
5. Os dados são enviados ao Amazon Comprehend para análise de IA  
6. Resultados são armazenados no S3 (camada CURATED)  
7. Amazon QuickSight consome os dados e gera dashboards  

---

## ⚙️ Serviços Utilizados

- **Amazon S3** → Armazenamento de dados (RAW e CURATED)
- **AWS Lambda** → Orquestração baseada em eventos
- **Amazon EC2** → Processamento de dados mais pesado
- **Amazon EBS** → Armazenamento de alta performance para EC2
- **Amazon Comprehend** → Análise de texto com IA
- **Amazon QuickSight** → Visualização e dashboards
- **AWS CloudWatch** → Monitoramento e logs
- **IAM (Identity and Access Management)** → Controle de acesso e permissões

---

## 🔁 Fluxo de Dados

```text
Usuário → S3 (RAW)
        → Lambda (trigger)
        → EC2 + EBS (processamento)
        → Comprehend (IA)
        → S3 (CURATED)
        → QuickSight (dashboard)
```

## 💡 Decisões de Arquitetura

### Por que usar AWS Lambda?

Utilizado para orquestração baseada em eventos, reduzindo custo e eliminando a necessidade de manter servidores ativos continuamente.

### Por que usar EC2?

Necessário para lidar com processamento mais pesado e uso de bibliotecas que não são ideais em ambientes serverless.

### Por que usar EBS?

Fornece armazenamento de baixa latência para leitura e escrita durante o processamento na EC2.

### Por que usar S3?

Alta durabilidade, escalabilidade e baixo custo, ideal para construção de Data Lake.

---

## 📊 Insights Gerados

- Análise de sentimento (positivo, negativo, neutro)
- Identificação de palavras-chave
- Extração de entidades (nomes, locais, produtos)
- Tendências em feedbacks de usuários

---

## 🚀 Melhorias Futuras

- Implementação de streaming com Amazon Kinesis
- Orquestração com AWS Step Functions
- Criação de API para ingestão de dados
- Uso de DynamoDB para consultas em tempo real

---

## 🔐 Segurança

- Uso de IAM Roles com princípio de menor privilégio
- Criptografia de dados em repouso (S3 e EBS)
- Criptografia em trânsito (HTTPS)

---

## 📈 Benefícios

- Arquitetura escalável
- Processamento assíncrono
- Integração com serviços de IA
- Baixo custo operacional
- Separação clara de responsabilidades

---

## 👩‍💻 Autora

**Karla Renata**  
Estudante de Ciência da Computação | Data Analytics  

---

## 📌 Observação

Este projeto foi desenvolvido como parte de um desafio prático de arquitetura em AWS, com foco em demonstrar conhecimento em serviços cloud, pipelines de dados e aplicação de inteligência artificial.