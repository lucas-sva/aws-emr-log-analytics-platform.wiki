# Arquitetura de Rede (VPC) 🌐

A base da plataforma é uma **Virtual Private Cloud (VPC)** desenhada para garantir isolamento e segurança, seguindo o padrão de "Zero Trust".

## Topologia de Rede
* **CIDR Principal:** `10.0.0.0/16` (Permite até 65k IPs, garantindo escalabilidade).
* **Região:** `us-east-2` (Ohio) - Escolhida pelo menor custo relativo.

### Segmentação de Subnets
A rede é dividida em camadas lógicas:
1.  **Public Subnets:** Apenas para recursos que precisam falar com a internet externa (NAT Gateways, Load Balancers).
2.  **Private Subnets:** Onde reside a carga de trabalho real (Cluster EMR, Lambdas). **Não há acesso direto de entrada vindo da internet.**

## Conectividade
* **NAT Gateway:** Permite que os recursos privados baixem atualizações/pacotes da internet, sem expor portas de entrada.
* **VPC Endpoints (S3):** Garante que o tráfego entre o EMR e o Data Lake (S3) trafegue exclusivamente pela rede interna da AWS, sem passar pela internet pública (reduz custo e aumenta segurança).