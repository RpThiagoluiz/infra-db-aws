# Documentação do Projeto: Infraestrutura Database com Terraform

## 1\. Resumo

Este documento detalha a arquitetura e os procedimentos operacionais da infraestrutura para o provisionamento de um banco de dados RDS na AWS. O projeto foi desenvolvido utilizando a metodologia de Infraestrutura como Código (IaC) com a ferramenta Terraform.

O objetivo principal é criar uma base de nuvem segura, escalável e automatizada. A solução inclui, gestão de múltiplos ambientes (`dev`, `qa`, `main`), armazenamento seguro do estado da infraestrutura, gerenciamento de credenciais e uma pipeline de CI/CD para deploys automatizados.

## 2\. Arquitetura da Solução

A arquitetura foi projetada com foco em segurança e isolamento de recursos.

### 2.1 Banco de Dados (RDS)

A instância do Amazon RDS é o recurso principal desta infraestrutura. Sendo utilizado a Engine do Postgres.

### 2.2 Porque RDS - Postgres ?

Escalabilidade: É possível aumentar ou reduzir a capacidade do banco de acordo com a demanda, sem precisar reconfigurar servidores manualmente.

Alta Disponibilidade: O RDS oferece Multi-AZ e backups automáticos, garantindo que o banco esteja sempre disponível e com recuperação rápida em falhas.

Segurança: Integração nativa com VPC, IAM e criptografia em repouso e em trânsito, protegendo dados sensíveis de beneficiários.

Manutenção Automatizada: Atualizações de versão, backups e monitoramento são gerenciados pela AWS, reduzindo carga operacional.

### 2.3 Diagrama do Banco

![Diagrama do banco de dados do projeto](./assets/diagrama_banco.png)

https://www.drawdb.app/editor?shareId=7ec7e681b736c1ba1fa1110cb8e7ee86

## 3\. Estrutura e Práticas do Código

O projeto Terraform foi estruturado para ser robusto, reutilizável e seguro.

### 3.1 Gestão de Estado Remoto

Para permitir trabalho em equipe e automação, o estado do Terraform (`terraform.tfstate`) não é armazenado localmente.

  * **Bucket S3:** O arquivo de estado é salvo em um bucket S3 privado e centralizado.
  * **Tabela DynamoDB:** Garante o "state locking", prevenindo que múltiplas operações `apply` ocorram simultaneamente e corrompam o estado.

### 3.2 Gestão de Ambientes com Workspaces

Para gerenciar os diferentes estágios do ciclo de vida da aplicação (`dev`, `qa`, `main`), o projeto utiliza **Terraform Workspaces**. Cada workspace mantém um arquivo de estado separado, garantindo que as mudanças no ambiente de desenvolvimento não afetem o ambiente de produção.

### 3.3 Modularização

O código foi criado em módulos reutilizáveis para organizar a lógica e reduzir a duplicação:

  * **Módulo `rds`:** Responsável por criar a instância do banco de dados e seus componentes.


## 4\. Guia de Operações

Esta seção descreve os procedimentos para operar a infraestrutura localmente.

### 4.1 Pré-requisitos

  * Terraform CLI instalado.
  * AWS CLI instalado e autenticado (`aws configure`).
  * Arquivo tfvars criado com as seguintes variaveis: 
  ```
    project_name         = "teste"
    db_username          = "admin"
    db_password          = "123"
  ```

### 4.2 Execução Inicial do Projeto (Bootstrap)

Na primeira execução, um script de bootstrap prepara o ambiente de backend.

1.  **Tornar o script executável (apenas uma vez):**
    ```bash
    chmod +x bootstrap.sh
    ```
2.  **Executar o bootstrap para o primeiro ambiente:**
    ```bash
    ./bootstrap.sh dev
    ```
    Este comando cria o S3/DynamoDB (se necessário), inicializa o Terraform e prepara o workspace `dev`.

### 4.3 Fluxo de Trabalho Diário

Após a configuração inicial, a rotina para aplicar mudanças é:

1.  **Selecionar o Ambiente:**
    ```bash
    terraform workspace select <nome_do_ambiente>
    ```
2.  **Planejar e Revisar:**
    ```bash
    terraform plan
    ```
3.  **Aplicar as Mudanças:**
    ```bash
    terraform apply
    ```

## 5\. Automação (CI/CD) com GitHub Actions

Uma pipeline no arquivo `.github/workflows/terraform.yml` automatiza o deploy.

### 5.1 Fluxo em Pull Requests

Quando um Pull Request é aberto para as branches `dev`, `qa` ou `main`, a pipeline executa:

  * `terraform init`
  * `terraform validate`
  * `terraform plan`
  **Nenhuma alteração é aplicada neste estágio.**

### 5.2 Fluxo em Merges

Quando o Pull Request é aprovado e mergeado, a pipeline é acionada novamente para a branch de destino:

  * Seleciona o workspace correspondente (`dev`, `qa` ou `main`).
  * Executa `terraform apply -auto-approve` para aplicar as mudanças de forma automática no ambiente correto.
