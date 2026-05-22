# Documentação de Infraestrutura: Sistema de Mensageria e Automação

**Responsável Técnico:** Tiago Andrei de Almeida Mendonça  
**Status de Compliance:** Adequação ao Provimento 213/2026 - CNJ  

---

## 1. Visão Geral do Projeto
Este documento detalha a arquitetura, o fluxo de dados e as políticas de segurança do sistema de atendimento digital do Tabelionato. A infraestrutura é 100% conteinerizada, projetada para alta disponibilidade e em estrita conformidade com as exigências de segurança da informação do CNJ. 

O núcleo do sistema é composto pelo **Chatwoot** (gestão de atendimento omnichannel) e **n8n** (automação e roteamento de fluxos lógicos), operando sob um cluster de contêineres hospedado em servidor VPS.

---

## 2. Topologia de Rede e Fluxo de Dados
O tráfego de qualquer cliente ou funcionário segue um caminho rigoroso e blindado até chegar à aplicação:

1. **O Usuário / Cliente:** Envia uma mensagem via WhatsApp ou acessa o painel web.
2. **Camada de Borda (Cloudflare):** Intercepta o tráfego, aplica regras de WAF (Web Application Firewall) e garante a conexão segura.
3. **Servidor Host (VPS):** Recebe o tráfego limpo na porta 443.
4. **Proxy Reverso (Traefik):** Lê o domínio requisitado e roteia o pacote para o container correto dentro da rede interna.
5. **Aplicação (Chatwoot / n8n):** Processa a regra de negócio.
6. **Banco de Dados (PostgreSQL / Redis):** Grava ou consulta a informação de forma persistente.

---

## 3. Camadas da Infraestrutura

### 3.1. Camada de Segurança de Borda (Cloudflare)
Atua como a primeira linha de defesa antes que qualquer pacote de dados atinja o servidor físico.
* **DNS Reverso (Nuvem Laranja):** Oculta o IP real da VPS, mitigando ataques diretos de DDoS.
* **Criptografia em Trânsito:** Imposição de **TLS 1.2 ou superior** em todas as conexões, cumprindo o requisito de segurança em movimento do CNJ.
* **WAF (Web Application Firewall):** Bloqueio automático de tráfego malicioso, bots de varredura e tentativas de exploração de vulnerabilidades.

### 3.2. Camada de Orquestração e Roteamento
O ambiente opera sob o **Docker Swarm**, permitindo atualizações contínuas (rolling updates) sem tempo de inatividade.
* **Traefik (Proxy Reverso):** Responsável por ler as *labels* dos contêineres e criar rotas dinâmicas. Gerencia os certificados SSL locais e roteia requisições HTTP e WebSockets.
* **Portainer:** Painel de controle (Cérebro e Agente) utilizado para o monitoramento visual do cluster, gestão de volumes e inspeção de logs em tempo real, isolado da rede pública.

### 3.3. Camada de Aplicação (O Core do Sistema)
* **Chatwoot (Web & Worker):** Aplicação construída em Ruby on Rails. O container `web` lida com a interface dos atendentes, enquanto o `worker` (via Sidekiq) processa filas em segundo plano, como disparo de mensagens, sincronização de contatos e automações.
* **n8n:** Motor de automação baseado em nós. Atua como o "middleware" lógico, recebendo webhooks da API do WhatsApp e disparando ações no Chatwoot ou em APIs externas de forma visual.

### 3.4. Camada de Persistência e Dados
* **PostgreSQL:** Banco de dados relacional principal. Armazena usuários, contatos, histórico de conversas e configurações do sistema.
* **Redis:** Banco de dados em memória. Utilizado para gerenciar a fila de processamento rápido dos workers e manter as sessões dos usuários ativas.
* **Criptografia em Repouso (Compliance CNJ):** Os volumes do banco de dados e arquivos de mídia operam sob criptografia **AES-256** no disco, garantindo que o acervo esteja protegido contra vazamentos caso o servidor físico seja comprometido.

---

## 4. Auditoria e Conformidade (Logs WORM)
Para garantir a irretratabilidade jurídica exigida em auditorias do Provimento 213/2026, o sistema possui uma arquitetura de logs de duas camadas:

* **Trincheira Local (Append-Only):** Os logs de acesso do Traefik, autenticações do Chatwoot e execuções do n8n são gravados no disco Linux (em `/var/log/cartorio_auditoria`) com o atributo imutável `chattr +a`. Isso impede que usuários com privilégios (mesmo o root) modifiquem ou apaguem os históricos em gravação.
* **Cofre Externo (Object Lock):** Scripts de rotina compactam, criptografam e enviam os logs para um Object Storage externo configurado em modo *Compliance* (WORM - Write Once, Read Many), retendo os dados de forma inalterável pelo prazo legal exigido de **5 anos**.

---

## 5. Política de Backup e Recuperação de Desastres (Disaster Recovery)
A resiliência dos dados e a continuidade do negócio baseiam-se em uma estratégia de redundância dupla, dividida entre uma automação de rotina e um script de contingência extrema.

### 5.1. Automação Contínua (Stack de Backup)
O cluster possui uma Stack dedicada que roda de forma nativa e em segundo plano no Docker Swarm.
* **Mecanismo:** Executa rotinas automáticas de dump do banco de dados relacional (PostgreSQL) e sincronização dos volumes persistentes de mídia.
* **Isolamento:** Os dados são extraídos diretamente dos contêineres sem necessidade de paradas no sistema de atendimento, garantindo RPO (Recovery Point Objective) reduzido.

### 5.2. O Script Mestre: `Backup Chatwoot V3`
Para contingência total, migrações de servidor ou restauração completa em caso de desastre crítico (Bare Metal Recovery), o ecossistema conta com o script unificado `Backup Chatwoot V3`.
* **Abatimento Completo do Sistema:** O script realiza a varredura e cópia de toda a estrutura lógica da aplicação, incluindo arquivos de configuração, definições de Stacks (`docker-compose.yml`).
* **Bancos de Dados e Anexos:** Realiza o hot-backup do PostgreSQL e congela o estado do Redis, além de compactar toda a pasta de mídias e uploads dos clientes.
* **Inclusão de Logs de Auditoria:** O script captura os históricos estruturados na pasta blindada de auditoria, consolidando toda a trilha legal no mesmo pacote.
* **Criptografia e Destino:** O resultado final é um arquivo único compactado, criptografado via AES-256 e preparado para o upload direto ao armazenamento em nuvem imutável (Object Storage).

---

## 6. Manutenção e Boas Práticas
* **Atualizações de Stack:** As atualizações de versão de contêineres devem ser realizadas primariamente via terminal (`docker service update --image ...`) e, logo em seguida, consolidadas na aba Editor do painel do Portainer (`Update the stack`) para refletir o novo status e evitar downgrades acidentais em deploy futuros.
* **Proxy Traefik:** Atualizações de versão principal do Traefik (ex: v2 para v3) exigem revisão estrita de sintaxe nas *labels* declaradas, para evitar indisponibilidade do roteamento.

---

## 7. Roadmap e Próximas Etapas (Evolução da Arquitetura)

Para garantir que o ecossistema continue escalável e performático, as seguintes atualizações estruturais estão mapeadas para o futuro da infraestrutura:

### 7.1. Implementação da EvolutionAPI como Gateway Primário
A arquitetura passará por uma refatoração para introduzir a **EvolutionAPI** como a camada principal de conexão com o WhatsApp, operando à frente do Chatwoot e do n8n.
* **Fluxo de Dados Mais Limpo:** A EvolutionAPI atuará como um *broker* dedicado. Ela segurará a sessão do WhatsApp e despachará webhooks organizados para o n8n (para triagem/bots) e para o Chatwoot (para atendimento humano), evitando sobrecarga direta no CRM.
* **Desbloqueio de Funcionalidades Nativas:** Essa mudança permitirá o uso de recursos críticos do WhatsApp que não são nativos do Chatwoot, como **apagar mensagens enviadas** (Delete for Everyone), visualização de reações, download imediato de mídias pesadas e melhor gestão de áudios em formato nativo (PTT).
* **Maior Estabilidade:** Desacopla a conexão do WhatsApp do núcleo de atendimento; caso o Chatwoot precise ser reiniciado, a EvolutionAPI continua recebendo as mensagens e as enfileira, evitando perda de dados dos clientes.

### 7.2. Otimização e Escalabilidade de Backups a Longo Prazo
**O Desafio:** Com o grande fluxo de documentos e imagens trocados diariamente pelo cartório, somado à exigência de retenção de 5 anos, o pacote gerado pelo `Backup Chatwoot V3` (Full Backup) se tornará excessivamente pesado, consumindo demasiada banda e espaço no armazenamento em nuvem.

**Plano de Mitigação:**
* **Transição para Backups Incrementais:** Implementação de uma rotina no PostgreSQL (via WAL - Write-Ahead Logging) onde o backup diário transfere apenas os dados gerados ou modificados naquele dia, em vez de copiar o banco de dados inteiro repetidamente.
* **Desacoplamento e Archiving de Mídia (Cold Storage):** Os arquivos de mídia (PDFs, áudios e imagens recebidas dos clientes) serão separados do backup estrutural. Arquivos mais antigos serão transferidos para uma camada de armazenamento mais barata (ex: AWS S3 Glacier ou Backblaze B2), aliviando o disco da VPS principal e mantendo o arquivo de backup de contingência rápido e leve.
* **Rotinas de Vacuum:** Agendamento de limpezas profundas no banco de dados para expurgar sessões mortas e tabelas temporárias, impedindo que o banco inche desnecessariamente com lixo digital.
