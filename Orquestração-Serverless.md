# Orquestração Serverless (Event-Driven) ⚡

Esta seção documenta a camada de automação do projeto. Substituímos a execução manual de jobs (via Console AWS) por uma arquitetura **Event-Driven** (Orientada a Eventos), onde a simples chegada de um dado aciona todo o pipeline.

## 🔄 Fluxo de Execução

O pipeline segue o padrão **S3-to-Lambda Trigger**:

1. **Ingestão:** Um arquivo de log (ex: `access_log_01.txt`) é carregado no Bucket **Raw** (prefixo `/logs`).
2. **Evento:** O S3 detecta a criação do objeto e envia uma notificação `s3:ObjectCreated:Put` para o AWS Lambda.
3. **Controller (Lambda):** A função `trigger_emr` acorda, lê os metadados do evento (nome do bucket e do arquivo) e monta os argumentos do job.
4. **Submissão:** O Lambda utiliza a API da AWS (Boto3) para enviar um comando `AddJobFlowSteps` ao Cluster EMR ativo.
5. **Processamento:** O EMR aceita o step e inicia o job Spark.

## 🧠 A Função Controller (`trigger_emr`)

A função não processa dados pesados. Ela atua apenas como um "Gerente", delegando o trabalho pesado para o "Operário" (EMR).

* **Runtime:** Python 3.12
* **Biblioteca:** `boto3` (AWS SDK for Python)
* **Timeout:** 30 segundos (Execução muito rápida, média de 200ms)

### Variáveis de Ambiente

Para manter o código agnóstico à infraestrutura (12-Factor App), injetamos as configurações via Terraform:

| Variável | Descrição | Exemplo |
| --- | --- | --- |
| `EMR_CLUSTER_ID` | ID do Cluster alvo | `j-2V5MK8GHCCPA2` |
| `PROCESSED_BUCKET` | Bucket de destino | `emr-analytics-dev-processed...` |

### Lógica de Disparo (Snippet)

O coração da função é o método `add_job_flow_steps`, que insere o comando `spark-submit` na fila do YARN:

```python
response = emr.add_job_flow_steps(
    JobFlowId=cluster_id,
    Steps=[{
        'Name': f'Process Log: {file_key}',
        'ActionOnFailure': 'CONTINUE',
        'HadoopJarStep': {
            'Jar': 'command-runner.jar',
            'Args': [
                'spark-submit',
                '--deploy-mode', 'cluster',
                path_to_pyspark_script, # Script no bucket admin
                input_uri,              # Arquivo que acabou de chegar
                output_uri              # Onde salvar o parquet
            ]
        }
    }]
)

```

## 🛡️ Infraestrutura e Segurança

Toda a configuração é gerenciada via Terraform no módulo `infra/modules/lambda`.

### Gatilhos e Filtros (S3 Notification)

Para evitar loops infinitos ou disparos acidentais, o gatilho é restrito:

* **Evento:** `s3:ObjectCreated:*`
* **Prefixo:** `logs/` (Apenas arquivos nesta pasta)
* **Sufixo:** `.txt` (Ignora outros formatos)

### Permissões IAM (Least Privilege)

A Role do Lambda possui apenas as permissões estritamente necessárias:

1. **Logs:** Escrever no CloudWatch Logs (`logs:CreateLogStream`, `logs:PutLogEvents`).
2. **S3:** Ler metadados dos buckets Raw e Admin (`s3:GetObject`).
3. **EMR:** Submeter novos passos (`elasticmapreduce:AddJobFlowSteps`).

## 🔍 Monitoramento e Troubleshooting

Como não há console visual para o Lambda rodando em background, utilizamos o **Amazon CloudWatch Logs**.

### Onde encontrar os logs?

1. Acesse o serviço **CloudWatch** > **Log groups**.
2. Busque pelo grupo: `/aws/lambda/emr-log-analytics-dev-trigger-emr`.

### Cenários de Erro Comuns

| Sintoma | Causa Provável | Solução |
| --- | --- | --- |
| **Lambda não dispara** | Filtro de nome incorreto | Verifique se o arquivo está na pasta `logs/` e termina em `.txt`. |
| **Erro "Access Denied"** | IAM Role incompleta | Verifique se o Lambda tem permissão `kms:Decrypt` se o bucket for criptografado. |
| **Step falha no EMR** | Cluster ID inválido | Verifique se a variável de ambiente `EMR_CLUSTER_ID` aponta para um cluster ativo (Waiting). |
| **Job Spark falha** | Caminho do script errado | Verifique se `process_logs.py` existe no bucket Administrative. |