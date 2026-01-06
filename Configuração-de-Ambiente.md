# Configuração de Ambiente de Desenvolvimento 🛠️

Para garantir a reprodutibilidade e isolar as dependências do projeto (Terraform, AWS CLI, Python), utilizamos uma **Toolbox Dockerizada**. Siga os passos abaixo para preparar sua máquina.

## 1. Pré-requisitos
* **Docker** e **Docker Compose** instalados e rodando.
* **Conta AWS** ativa.
* **Usuário IAM** criado com chaves de acesso (`Access Key ID` e `Secret Access Key`).

## 2. Configurando Credenciais AWS

A Toolbox precisa acessar suas credenciais da AWS para provisionar a infraestrutura. Ela lê essas credenciais diretamente do seu diretório home (`~/.aws/credentials`), mapeado via volume.

Você tem duas formas de criar esse arquivo:

### Opção A: Via AWS CLI (Recomendado se já instalado)
Se você já tem o `aws-cli` instalado no seu Linux/Ubuntu, basta rodar o comando abaixo e colar suas chaves quando solicitado. Ele criará os diretórios e arquivos automaticamente.

```bash
aws configure

```

### Opção B: Manualmente (Se não tiver AWS CLI)

Se você não quer instalar o AWS CLI na sua máquina local, deve criar o arquivo manualmente. **Atenção:** Se este arquivo não existir antes de subir o Docker, o mapeamento de volume falhará.

1. Crie o diretório (se não existir):
```bash
mkdir -p ~/.aws

```


2. Crie/Edite o arquivo de credenciais:
```bash
nano ~/.aws/credentials

```


3. Insira suas chaves no formato padrão:
```ini
[default]
aws_access_key_id = SUACHAVEAKIADEXEMPLO
aws_secret_access_key = suaChaveSecretaSuperLonga/Exemplo
region = us-east-2
```

## 3. Iniciando a Toolbox

Com as credenciais salvas, inicie o container de ferramentas. Na raiz do projeto, execute:

```bash
# Sobe o container e entra no shell interativo
docker compose run --rm toolbox

```

Se tudo der certo, seu terminal mudará para algo como `bash-5.2#`.

## 4. Validando a Configuração

Dentro da Toolbox, teste se o container consegue falar com a AWS usando suas credenciais:

```bash
aws sts get-caller-identity

```

Se retornar um JSON com seu `UserId` e `Account`, você está pronto para rodar o Terraform!

## 5. Estrutura de Pastas (Volumes)

* `/infra`: Mapeado para sua pasta local. Tudo que você edita no PyCharm/VSCode aparece aqui instantaneamente.
* `/root/.aws`: Mapeado para suas credenciais locais (somente leitura).