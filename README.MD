# Projeto Exemplo: Terraform

> Repositório educacional sobre conceitos fundamentais do Terraform.

## Sumário

1. [O que é o Terraform?](#1-o-que-é-o-terraform)
2. [Sintaxe declarativa](#2-sintaxe-declarativa)
3. [Tipos de valores e operações](#3-tipos-de-valores-e-operações)
4. [Nested Block Mapping](#4-nested-block-mapping)
5. [Tipos de blocos](#5-tipos-de-blocos)
   - [resource](#resource)
   - [provider](#provider)
   - [variable](#variable)
   - [output](#output)
   - [locals](#locals)
   - [module](#module)
   - [terraform](#terraform)
6. [Meta-argumentos](#6-meta-argumentos)
7. [Verificações customizadas de implantação](#7-verificações-customizadas-de-implantação)
8. [Arquivos e extensões](#8-arquivos-e-extensões)

---

## 1. O que é o Terraform?

Terraform é uma ferramenta de **IaC (Infrastructure as Code)** que permite criar, modificar e provisionar recursos de infraestrutura de forma segura utilizando código.

É uma ferramenta open source, criada pela HashiCorp, que se integra com inúmeros cloud providers (AWS, GCP, Azure e outros).

Com o Terraform é possível definir infraestrutura de maneira **declarativa**: você descreve o estado desejado da infraestrutura e o Terraform se encarrega de atingi-lo. Para isso, ele usa:

- Uma **linguagem própria** (HCL — HashiCorp Configuration Language) para escrever as configurações;
- Uma **CLI própria** para gerenciar a implementação, o estado e os plugins da infraestrutura.

---

## 2. Sintaxe declarativa

O objetivo principal da linguagem HCL é declarar recursos de infraestrutura, representados como objetos do cloud provider.

**Estrutura básica de um bloco:**

```terraform
resource "aws_vpc" "main" {
  cidr_block = var.base_cidr_block
}

<TIPO DO BLOCO> "<LABEL>" "<LABEL>" {
  # Corpo do bloco
  <IDENTIFICADOR> = <EXPRESSÃO> # Argumento
}
```

A linguagem do Terraform é composta por três elementos principais:

| Elemento | Descrição |
|---|---|
| **Blocos** | Estruturas que representam uma configuração de infraestrutura (ex.: VPC, subnets). Podem ter zero ou mais labels para identificação e reutilização. |
| **Identificadores** | Representam propriedades do recurso configurado no bloco (ex.: IP de subnet, role de IAM). |
| **Expressões** | São os valores atribuídos aos identificadores. |

> **Nota:** A ordem dos blocos **não interfere** no resultado final. O Terraform identifica as dependências entre blocos de forma implícita (por referências) ou explícita (com `depends_on`).

**Exemplo completo de configuração:**

```terraform
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 1.0.4"
    }
  }
}

variable "aws_region" {}

variable "base_cidr_block" {
  description = "Um range CIDR /16, como 10.1.0.0/16, que a VPC irá utilizar"
  default     = "10.1.0.0/16"
}

variable "availability_zones" {
  description = "Lista de zonas de disponibilidade onde as subnets serão criadas"
  type        = list(string)
}

provider "aws" {
  region = var.aws_region
}

resource "aws_vpc" "main" {
  # Referenciar a variável permite alterar o endereço de rede sem modificar a configuração.
  cidr_block = var.base_cidr_block
}

resource "aws_subnet" "az" {
  # Cria uma subnet para cada zona de disponibilidade informada.
  count = length(var.availability_zones)

  availability_zone = var.availability_zones[count.index]

  # Ao referenciar aws_vpc.main, o Terraform sabe que a subnet
  # só pode ser criada depois que a VPC for criada.
  vpc_id = aws_vpc.main.id

  # Calcula um prefixo /20 para cada subnet usando endereços consecutivos.
  cidr_block = cidrsubnet(aws_vpc.main.cidr_block, 4, count.index + 1)
}
```

---

## 3. Tipos de valores e operações

O Terraform suporta os seguintes tipos de valores:

| Tipo | Exemplo |
|---|---|
| `bool` | `true`, `false` |
| `number` | `42`, `3.14` |
| `string` | `"us-east-1"` |
| `list` | `["a", "b", "c"]` |
| `object` | `{ name = "foo", age = 42 }` |
| `null` | `null` |

Com esses tipos, é possível realizar operações como:

- Cláusulas condicionais;
- Contagem de itens de uma lista;
- Operações aritméticas;
- Concatenação de strings;
- Atribuição de valor `null`.

---

## 4. Nested Block Mapping

O Terraform interpreta estruturas aninhadas (*nested objects*) de forma simplificada, tornando a configuração mais legível.

**JSON verboso:**

```json
{
  "resource": {
    "aws_instance": {
      "example": {
        "lifecycle": {
          "create_before_destroy": true
        }
      }
    }
  }
}
```

**HCL equivalente:**

```terraform
resource "aws_instance" "example" {
  lifecycle {
    create_before_destroy = true
  }
}
```

---

## 5. Tipos de blocos

Blocos são as estruturas fundamentais da configuração do Terraform. Cada tipo tem uma responsabilidade específica.

### `resource`

Define um objeto de infraestrutura gerenciado pelo Terraform. Cada resource possui atributos que configuram o objeto correspondente no cloud provider.

```terraform
resource "aws_instance" "example" {
  provider = "aws.foo"
}
```

### `provider`

Configura o cloud provider a ser utilizado, incluindo credenciais e região.

**Configuração simples:**

```terraform
provider "aws" {
  region = "us-east-1"
}
```

**Múltiplos providers (com alias):**

```terraform
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "west"
  region = "us-west-2"
}
```

### `variable`

Define valores parametrizáveis que podem ser reutilizados entre arquivos de configuração.

```terraform
variable "example" {
  type        = string
  default     = "Hello"
  description = "Descrição da variável"
}
```

### `output`

Define valores de saída exibidos após a implantação, como IDs, endereços de rede e regras aplicadas.

```terraform
resource "aws_instance" "create" {
  instance_type = "t2.micro"
}

output "example" {
  value = aws_instance.create.id
}
```

### `locals`

Define valores locais reutilizáveis dentro de um mesmo arquivo de configuração.

```terraform
locals {
  instance_name = "${var.instance_name}_aws_instance"
}

resource "aws_instance" "create" {
  instance_type = "t2.micro"
  name          = local.instance_name
}
```

### `module`

Agrupa blocos de configuração em unidades reutilizáveis, podendo referenciar configurações de outras partes do projeto ou de registries externos.

```terraform
module "example" {
  source  = "hashicorp/consul/azurerm"
  version = "1.0.0"
}
```

### `terraform`

Configura o próprio Terraform: versão mínima exigida, providers necessários e o backend onde o `tfstate` é armazenado.

```terraform
terraform {
  required_version = ">=0.13.1"
  required_providers {
    aws   = ">=3.54.0"
    local = ">=2.1.0"
  }
  backend "s3" {
    bucket = "myfcbucket"
    key    = "terraform.tfstate"
    region = "us-east-1"
  }
}
```

---

## 6. Meta-argumentos

Meta-argumentos são argumentos especiais aceitos por qualquer bloco `resource`, independentemente do tipo. Eles controlam o comportamento do Terraform durante a execução.

| Meta-argumento | Descrição |
|---|---|
| [`depends_on`](https://www.terraform.io/language/meta-arguments/depends_on) | Especifica dependências ocultas entre recursos |
| [`count`](https://www.terraform.io/language/meta-arguments/count) | Cria múltiplas instâncias de um recurso com base em um número |
| [`for_each`](https://www.terraform.io/language/meta-arguments/for_each) | Cria múltiplas instâncias com base em um mapa ou conjunto de strings |
| [`provider`](https://www.terraform.io/language/meta-arguments/resource-provider) | Seleciona uma configuração de provider não padrão |
| [`lifecycle`](https://www.terraform.io/language/meta-arguments/lifecycle) | Personaliza o ciclo de vida do recurso |
| [`provisioner`](https://www.terraform.io/language/resources/provisioners/syntax) | Executa ações adicionais após a criação do recurso |

---

## 7. Verificações customizadas de implantação

É possível definir condições que devem ser atendidas antes ou depois da implantação de um recurso. Isso ajuda a garantir requisitos mínimos e facilita a manutenção futura.

```terraform
resource "aws_instance" "example" {
  instance_type = "t2.micro"
  ami           = "ami-abc123"

  lifecycle {
    precondition {
      condition     = data.aws_ami.example.architecture == "x86_64"
      error_message = "A AMI selecionada deve ser para a arquitetura x86_64."
    }
  }
}
```

### Timeouts

Para recursos que podem demorar mais do que o esperado, o Terraform permite definir um tempo máximo de execução para as operações `create`, `update` e `delete`.

```terraform
resource "aws_db_instance" "example" {
  timeouts {
    create = "60m"
    delete = "2h"
  }
}
```

---

## 8. Arquivos e extensões

O Terraform tem uma estrutura de arquivos bem definida:

| Extensão | Finalidade |
|---|---|
| `.tf` | Arquivos de configuração principal |
| `.tfvars` | Arquivos de variáveis |
| `.tfstate` | Estado atual da infraestrutura gerenciada |
| `.lock.hcl` | Lock file com versionamento de configurações e plugins |
