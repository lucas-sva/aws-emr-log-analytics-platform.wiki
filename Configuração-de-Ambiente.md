# Configuração de Ambiente de Desenvolvimento 🛠️

Para garantir a padronização e evitar o "na minha máquina funciona", utilizamos uma **Toolbox customizada** via Docker Compose.

## 1. Pré-requisitos
* **Docker** e **Docker Compose** instalados.
* **Git** configurado.

## 2. Subindo a Toolbox
Não é necessário configurar o AWS CLI manualmente toda vez, pois mapeamos suas credenciais locais para dentro do container.

Para iniciar o ambiente, na raiz do projeto, execute:
```bash
docker-compose up -d
docker-compose exec toolbox bash

```

## 3. Estrutura de Volumes

O ambiente está configurado para refletir as mudanças em tempo real:

* **Código:** O diretório local está mapeado para `/infra` dentro do container.
* **AWS:** Suas credenciais em `~/.aws` são compartilhadas com o container automaticamente.

## 4. Comandos Essenciais

Sempre execute as operações de infraestrutura de dentro da Toolbox para garantir o uso do **Terraform 1.14.x**:

* **Formatação:** `terraform fmt -recursive /infra`
* **Inicialização:** `terraform init`
* **Validação:** `terraform validate`