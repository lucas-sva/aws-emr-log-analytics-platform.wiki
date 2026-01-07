# Projeto EMR Log Analytics 🚀

Bem-vindo à documentação oficial do projeto **EMR Log Analytics**. Este portal detalha a jornada de construção de uma plataforma de Big Data escalável, segura e totalmente automatizada na AWS.

## 🛠️ Tech Stack & Ferramentas

### Infraestrutura & DevOps
* **Terraform:** IaC modular para toda a stack.
* **Docker:** Ambiente de desenvolvimento padronizado.
* **GitHub Actions:** CI/CD para qualidade de código.

### Cloud (AWS)
* **Compute:** Amazon EMR 7.1.0 (Spark/YARN).
* **Serverless:** AWS Lambda (Orquestração de Eventos).
* **Storage:** Amazon S3 (Data Lake em camadas).
* **Networking:** VPC Privada, Endpoints e NAT Gateway.

### Engenharia de Dados
* **ETL:** PySpark (Batch Processing).
* **Formato:** Parquet (Otimizado para Analytics).
* **Pattern:** Event-Driven Architecture (S3 -> Lambda -> EMR).

## 📚 Navegação pela Documentação

1.  **[[Configuração de Ambiente]]:** Como rodar o projeto localmente.
2.  **[[Arquitetura de Networking]]:** Detalhes da VPC e Segurança.
3.  **[[Estratégia de Armazenamento]]:** Design do Data Lake.
4.  **[[Arquitetura de Processamento]]:** EMR e estratégia FinOps.
5.  **[[Orquestração Serverless]]:** Como o Lambda integra S3 e EMR.