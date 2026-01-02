# Projeto EMR Log Analytics 🚀

Este portal de documentação detalha a implementação de uma plataforma de análise de logs escalável, utilizando as melhores práticas de Engenharia de Dados e Infraestrutura como Código (IaC).

O projeto foi concebido como material de estudo e referência para a pós-graduação em Engenharia de Dados, focando em automação, segurança e custo-eficiência na AWS.

## 🏗️ Estrutura da Plataforma
A arquitetura é dividida em pilares fundamentais, cada um documentado detalhadamente:

* **[[Configuração de Ambiente]]:** Guia passo a passo para preparar o ambiente local (Docker Toolbox), credenciais AWS e Git.
* **[[Arquitetura de Networking]]:** Detalhamento da VPC, isolamento de subnets e conectividade segura.
* **[[Estratégia de Armazenamento]]:** Organização do Data Lake em camadas (Raw, Processed, Administrative) e padrões de criptografia.
* **[[CI-CD e Qualidade de Código]]:** Como utilizamos o GitHub Actions para garantir a integridade da infraestrutura.

## 🛠️ Stack Tecnológica
* **Infraestrutura:** Terraform 1.14.x (Arquitetura Modular).
* **Cloud Provider:** Amazon Web Services (AWS).
* **Automação:** GitHub Actions.
* **Ambiente de Dev:** Containerized Toolbox (Docker).

---
*Para decisões específicas sobre "por que" determinada tecnologia foi escolhida, consulte nossas [ADRs (Architecture Decision Records)](../../aws-emr-log-analytics-platform/tree/main/docs/adr).*