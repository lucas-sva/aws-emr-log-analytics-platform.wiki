# Projeto EMR Log Analytics 🚀

Este portal de documentação detalha a implementação de uma plataforma de análise de logs escalável, utilizando as melhores práticas de Engenharia de Dados e Infraestrutura como Código (IaC).

## 🏗️ Estrutura da Plataforma
A arquitetura é dividida em pilares fundamentais:

* **[[Configuração de Ambiente]]:** Guia para rodar o projeto localmente com Docker.
* **[[Arquitetura de Networking]]:** Detalhes da VPC, Subnets Privadas e Segurança.
* **[[Estratégia de Armazenamento]]:** Organização do Data Lake (Raw, Processed, Admin).
* **[[Arquitetura de Processamento]]:** Detalhes do Cluster EMR, estratégia Spot e FinOps.

## 🛠️ Stack Tecnológica
* **Infra:** Terraform 1.14.x (Modular)
* **Cloud:** AWS (S3, VPC, EMR)
* **CI/CD:** GitHub Actions

---
*Para entender as decisões do projeto, como a escolha de cada recurso, consulte as [ADRs (Architecture Decision Records)](../../aws-emr-log-analytics-platform/tree/main/docs/adr).*