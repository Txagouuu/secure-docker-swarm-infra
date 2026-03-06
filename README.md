# 🛡️ secure-docker-infra

![Docker
Swarm](https://img.shields.io/badge/Orchestration-Docker%20Swarm-blue?logo=docker)
![Traefik](https://img.shields.io/badge/Proxy-Traefik-orange?logo=traefik)
![Security](https://img.shields.io/badge/Security-CNJ%20213%20Compliant-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

> Infraestrutura como Código (**IaC**) para ambientes de **alta
> disponibilidade**, focada em **segurança da informação**, **proteção
> de dados (LGPD)** e **conformidade com normas extrajudiciais
> (Provimento CNJ 213)**.

------------------------------------------------------------------------

# 📖 Sobre o Projeto

Este repositório contém a **documentação e os scripts de automação**
para implantar uma infraestrutura de **microsserviços segura utilizando
Docker Swarm**.

O projeto foi desenhado para hospedar ferramentas de atendimento e
automação, garantindo que **dados sensíveis sejam processados com
criptografia, segregação de redes e gestão segura de credenciais**.

Ferramentas principais hospedadas:

-   **Chatwoot** → Plataforma Omnichannel Open Source\
-   **n8n** → Automação de fluxos de trabalho

------------------------------------------------------------------------

# 🏗️ Arquitetura e Tecnologias

### 🔧 Orquestração

-   **Docker Swarm**
    -   Self-healing
    -   Auto scaling
    -   Deploy declarativo

### 🌐 Edge (Borda)

-   **Traefik**
    -   Proxy reverso
    -   Gestão automática de certificados SSL via Let's Encrypt
-   **Cloudflare**
    -   Integração com **WAF (Web Application Firewall)**

### ⚙️ Aplicação

-   **Chatwoot** → Plataforma Omnichannel Open Source
-   **n8n** → Automação de workflows

### 💾 Dados (Persistência)

-   **PostgreSQL**
    -   Banco relacional
    -   Isolado em rede privada `overlay`
-   **Redis**
    -   Cache
    -   Gerenciamento de filas

### 🖥️ Gestão

-   **Portainer**
    -   Interface gráfica para gerenciamento de stacks Docker

------------------------------------------------------------------------

# 🛡️ Segurança e Conformidade

Este projeto implementa diversos controles de segurança:

### 1️⃣ Docker Secrets

Nenhuma credencial é armazenada em **texto plano nos arquivos YAML**.\
As senhas são:

-   criptografadas em repouso
-   montadas apenas na **memória RAM dos containers**

------------------------------------------------------------------------

### 2️⃣ Isolamento de Rede

O banco de dados opera em **rede interna do Docker**, sem exposição para
a internet.

------------------------------------------------------------------------

### 3️⃣ Proteção Perimetral

Apenas as seguintes portas ficam expostas:

  Porta   Uso
  ------- -------
  80      HTTP
  443     HTTPS
  22      SSH

------------------------------------------------------------------------

### 4️⃣ Hardening

Configurações voltadas para **ambiente de produção**, incluindo:

-   isolamento de serviços
-   redução de superfície de ataque
-   gestão segura de segredos

------------------------------------------------------------------------

# 🚀 Como Implantar (Disaster Recovery)

A instalação segue um modelo híbrido:

**Bootstrap via CLI + Deploy via Portainer**

------------------------------------------------------------------------

# ⚙️ Pré-requisitos

-   VPS com **Ubuntu 22.04+** ou **Debian 11+**
-   Domínio configurado
-   Acesso **SSH**

------------------------------------------------------------------------

# 🖥️ Passo 1 --- Preparação do Servidor (CLI)

Acesse o servidor via SSH e execute:

``` bash
# Clone o repositório
git clone https://github.com/Txagouuu/secure-docker-infra.git

# Entre no diretório
cd secure-docker-infra
```

------------------------------------------------------------------------

# 🔐 Gestão do Cofre de Senhas (Docker Secrets)

Este projeto utiliza **Docker Swarm Secrets** para proteger credenciais.

Diferente de variáveis de ambiente (`.env`), as **Secrets**:

-   são criptografadas em repouso
-   são montadas **apenas em memória RAM**
-   não aparecem em logs ou inspeções de containers

------------------------------------------------------------------------

# ⚠️ Pré-requisitos para Secrets

1.  Acesso SSH ao **nó Manager do Swarm**
2.  Swarm iniciado:

``` bash
docker swarm init
```

3.  **Nunca comite senhas reais neste repositório**

------------------------------------------------------------------------

# 🛠️ Gerando as Senhas (Passo a Passo)

Execute os comandos abaixo no servidor.

------------------------------------------------------------------------

# 🔑 Secrets de Infraestrutura

### Senha do PostgreSQL

``` bash
printf "SuaSenhaSuperSeguraDoBanco123" | docker secret create db_password -
```

### Senha do Redis

``` bash
printf "SuaSenhaSuperSeguraDoRedis123" | docker secret create redis_password -
```

### Chave Mestra do Chatwoot (Rails)

``` bash
printf "UmaFraseMuitoLongaOuHashAleatorioParaCriptografarSessoes" | docker secret create chatwoot_secret_key -
```

### URL de Conexão do Banco

⚠️ **A senha deve ser exatamente a mesma usada em `db_password`**

Formato:

    postgres://USUARIO:SENHA@HOST:PORTA/NOME_DO_BANCO

Exemplo:

``` bash
printf "postgres://postgres:SuaSenhaSuperSeguraDoBanco123@postgres:5432/chatwoot_production?pool=25" | docker secret create chatwoot_db_url -
```

### Senha SMTP (Email)

``` bash
printf "SuaSenhaDeAplicativoDoGmail" | docker secret create smtp_pass -
```

### Chave de Criptografia do n8n

⚠️ **Guarde esta chave. Se perder, perderá os fluxos.**

``` bash
printf "ChaveAleatoriaParaProtegerCredenciaisN8N" | docker secret create n8n_enc_key -
```

------------------------------------------------------------------------

# ❌ Removendo um Secret

Caso tenha criado um secret com erro:

``` bash
docker secret rm nome_da_secret
```

------------------------------------------------------------------------

# 📜 Licença

Este projeto está sob a licença **MIT**.