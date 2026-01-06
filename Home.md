# Projeto EMR Log Analytics 🚀

Bem-vindo à documentação oficial do projeto **EMR Log Analytics**. Este portal detalha a jornada de construção de uma plataforma de Big Data escalável, segura e orientada a custos na AWS.

O objetivo é processar logs de aplicações web, transformando dados brutos em insights estruturados, utilizando Infraestrutura como Código (IaC) moderna.

## 🛠️ Tech Stack & Ferramentas

A solução utiliza uma abordagem "Best of Breed" para Engenharia de Dados:

### Infraestrutura & DevOps
* **Terraform:** Gerenciamento de todo o ciclo de vida da infraestrutura (VPC, EMR, S3, IAM).
* **Docker & Docker Compose:** Padronização do ambiente de desenvolvimento (Toolbox).
* **GitHub Actions:** Pipeline de CI para validação de código (fmt/validate).
* **Bash:** Automação de Bootstrap scripts para inicialização de clusters.

### Cloud (AWS)
* **Compute:** Amazon EMR 7.1.0 (Hadoop/YARN).
* **Storage:** Amazon S3 (Camadas Raw, Processed, Administrative).
* **Networking:** VPC, Private Subnets, Public Subnets, NAT Gateway, VPC Endpoints.
* **Security:** IAM Roles, Security Groups, Policies.

### Engenharia de Dados
* **Linguagem:** Python 3.x.
* **Framework:** Apache Spark (PySpark) para processamento distribuído.
* **Formato de Dados:** Parquet (Snappy compression) para a camada de consumo.

## 📚 Navegação pela Documentação

A documentação está estruturada para guiar desde o setup até a arquitetura profunda:

1.  **[[Configuração de Ambiente]]:** Comece aqui! Como configurar Docker e Credenciais AWS.
2.  **[[Arquitetura de Networking]]:** Detalhes da VPC, isolamento de subnets e fluxo de tráfego.
3.  **[[Estratégia de Armazenamento]]:** Design dos Buckets S3 e ciclo de vida dos dados.
4.  **[[Arquitetura de Processamento]]:** Configuração do Cluster EMR, Instance Fleets (Spot vs On-Demand) e Bootstrap Actions.
5.  **[[Pipelines ETL]]:** (Em construção) Detalhes dos Jobs PySpark e transformação de logs.

---
*Projeto desenvolvido como parte do portfólio de Engenharia de Dados.*