# Gerenciamento de Instancias EC2 na AWS

## Sobre o Projeto

Este repositorio documenta os aprendizados e insights adquiridos durante o laboratorio pratico de **Gerenciamento de Instancias EC2 na AWS**, parte do Bootcamp **TQI - Modernizacao com GenAI** na plataforma DIO.

## Objetivos

- Consolidar conhecimentos em gerenciamento de instancias EC2
- Documentar processos tecnicos de forma clara e estruturada
- Aplicar conceitos de AMI, EBS Snapshots e otimizacao de recursos

## Conteudos Abordados

### 1. Criacao e Uso de Imagens AMI (Amazon Machine Image)

- **AMI** e um template que contem a configuracao de software (SO, servidor de aplicacao e aplicacoes)
- Permite criar instancias EC2 pre-configuradas para implantacao rapida
- Tipos: AMIs publicas (AWS Marketplace), privadas e compartilhadas
- Processo: Selecionar instancia base > Configurar > Criar AMI > Lançar novas instancias
- Boas praticas: manter AMIs atualizadas, usar tags para organizacao

### 2. Snapshots EBS (Elastic Block Store)

- **Snapshots** sao backups point-in-time de volumes EBS
- Armazenados no Amazon S3 de forma incremental
- Podem ser copiados entre regioes para disaster recovery
- Permitem criar novos volumes EBS a partir de snapshots
- Automatizacao com Amazon Data Lifecycle Manager (DLM)
- Boas praticas: snapshots regulares, politicas de retencao, criptografia

### 3. Desafio - Instancias EC2

- **Tipos de instancias**: General Purpose (T3, M5), Compute Optimized (C5), Memory Optimized (R5)
- **Modelos de compra**: On-Demand, Reserved, Spot, Savings Plans
- **Grupos de seguranca**: firewall virtual para controle de trafego
- **Key Pairs**: autenticacao SSH para acesso seguro
- **Elastic IP**: enderecos IP estaticos para instancias
- **Auto Scaling**: escalabilidade automatica baseada em metricas

## Arquitetura de Referencia

```
+-------------------+
|   AWS Cloud       |
|  +-------------+  |
|  |   VPC       |  |
|  | +---------+ |  |
|  | |  EC2    | |  |
|  | |Instance | |  |
|  | +---------+ |  |
|  |   |  EBS    |  |
|  |   | Volume  |  |
|  +---|---------+  |
|      |            |
|  +---v---------+  |
|  | S3 Bucket   |  |
|  | (Snapshots) |  |
|  +-------------+  |
+-------------------+
```

## Tecnologias Utilizadas

- Amazon EC2 (Elastic Compute Cloud)
- Amazon EBS (Elastic Block Store)
- Amazon S3 (Simple Storage Service)
- AWS IAM (Identity and Access Management)
- AWS CLI (Command Line Interface)

## Comandos Uteis AWS CLI

```bash
# Listar instancias EC2
aws ec2 describe-instances

# Criar snapshot de um volume EBS
aws ec2 create-snapshot --volume-id vol-xxxxx --description "Backup"

# Criar AMI a partir de uma instancia
aws ec2 create-image --instance-id i-xxxxx --name "Minha-AMI"

# Listar AMIs proprias
aws ec2 describe-images --owners self
```

## Licenca

Este projeto esta sob a licenca MIT.

## Autor

Desenvolvido como parte do Bootcamp DIO - TQI Modernizacao com GenAI.
