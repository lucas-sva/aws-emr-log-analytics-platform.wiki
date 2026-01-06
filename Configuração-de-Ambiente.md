# Configuração de Ambiente de Desenvolvimento 🛠️

Para garantir a reprodutibilidade e isolar as dependências do projeto (Terraform, AWS CLI, Python), utilizamos uma **Toolbox Dockerizada**. Siga os passos abaixo para preparar sua máquina.

## 1. Pré-requisitos
* **Docker** e **Docker Compose** instalados e rodando.
* **Conta AWS** ativa.
* **Usuário IAM** criado com chaves de acesso (`Access Key ID` e `Secret Access Key`).

## 2. Configurando Credenciais AWS

A Toolbox não possui credenciais "chumbadas" no código. Ela foi desenhada para ler as credenciais da sua máquina host (seu Linux/Ubuntu).

Se você nunca configurou a AWS na sua máquina, precisa criar o arquivo de credenciais manualmente:

1.  Crie a pasta `.aws` na raiz do seu usuário:
    ```bash
    mkdir -p ~/.aws
    ```
2.  Crie o arquivo `credentials` dentro dela:
    ```bash
    nano ~/.aws/credentials
    ```
3.  Cole suas chaves no formato abaixo:
    ```ini
    [default]
    aws_access_key_id = SUACHAVEAKIADEXEMPLO
    aws_secret_access_key = suaChaveSecretaSuperLonga/Exemplo
    region = us-east-2
    ```
4.  Salve o arquivo (`Ctrl+O`, `Enter`, `Ctrl+X`).

> **Nota:** O `docker-compose.yml` deste projeto monta o volume `~/.aws:/root/.aws:ro`. Isso significa que o container "enxerga" esse arquivo que você acabou de criar.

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