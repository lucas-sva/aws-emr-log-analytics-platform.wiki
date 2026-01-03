# Estratégia de Armazenamento (Data Lake) 🗄️

Adotei uma abordagem de **Data Lakehouse** utilizando o Amazon S3 como camada de persistência. A separação entre *Compute* (EMR) e *Storage* (S3) permite escalar as camadas independentemente.

## Camadas de Dados (Buckets)
Utilizei uma nomenclatura lógica para segregar os dados por estágio de maturidade:

| Bucket | Função | Acesso |
| :--- | :--- | :--- |
| **Raw** | Armazena logs brutos (ingestão). Dados imutáveis. | Leitura/Escrita (Lambda/EMR) |
| **Processed** | Dados tratados, enriquecidos e agregados pelo Flink/Spark. | Leitura/Escrita (EMR) |
| **Administrative** | Scripts de bootstrap, JARs de aplicações e Logs do Cluster. | Leitura (EMR) |

## Segurança e Compliance
* **Criptografia:** Todos os objetos são criptografados em repouso (SSE-S3).
* **Bloqueio Público:** Todos os buckets têm "Block Public Access" ativado globalmente.
* **Ciclo de Vida:** O bucket administrativo possui versionamento ativado para proteger o código da infraestrutura.