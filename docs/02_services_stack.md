# 📦 Services & Apps Stack

Esta seção detalha a arquitetura lógica e os módulos de serviços que compõem o ecossistema do Homelab. Toda a infraestrutura foi desacoplada utilizando arquivos independentes de **Docker Compose** por contexto, garantindo o isolamento do ciclo de vida das aplicações e alta manutenibilidade.

---

## 🌐 1. Infraestrutura de Rede Unificada

Para permitir que contêineres declarados em arquivos de configuração completamente diferentes se comuniquem de forma nativa via DNS interno do Docker (utilizando o nome do serviço), os módulos utilizam uma rede do tipo *bridge* externa criada no host chamada `homelab-network`.

Esta abordagem elimina a necessidade de expor todas as portas diretamente no host, mantendo a comunicação isolada, segura e centralizada.

---

## 📂 2. Módulos de Configuração (Estrutura Declarativa)

Os arquivos declarativos reais estão armazenados de forma organizada no diretório `stacks/` deste repositório. Cada subpasta contém o seu respectivo `docker-compose.yml` parametrizado com variáveis de ambiente para fácil replicação:

### ☁️ A. Armazenamento & Nuvem Privada (`stacks/nextcloud/`)
* **Serviços:** `nextcloud`, `nextcloud-db` (MariaDB 10.11)
* **Objetivo:** Centralização de arquivos, sincronização e backup em nuvem privada.
* **Diferencial Técnico:** O banco de dados MariaDB é inicializado com otimizações rígidas de concorrência (`--transaction-isolation=READ-COMMITTED`) e geração de logs binários em formato de linha (`--binlog-format=ROW`) para prevenir deadlocks sob uso intenso.

### 🎬 B. Streaming Multimídia (`stacks/jellyfin/`)
* **Serviços:** `jellyfin`
* **Objetivo:** Servidor de mídia focado na renderização e streaming de bibliotecas locais de mídias.
* **Diferencial Técnico:** Configurado para rodar sob o mapeamento do usuário POSIX do host (`user: 1000:1000`), mitigando quaisquer conflitos de permissão de leitura/escrita na partição de dados em `/mnt/dados/media`.

### 🤖 C. Automação & Indexação (`stacks/arr-stack/`)
* **Serviços:** `prowlarr`, `radarr`, `sonarr`, `qbittorrent`, `flaresolverr`
* **Objetivo:** Pipeline automatizada de monitoramento, busca, download e organização de mídias.
* **Diferencial Técnico:** Acoplamento do proxy **Flaresolverr** para contornar desafios de segurança web (Cloudflare DDoS Protection) em indexadores públicos, alimentando o mecanismo de indexação via API integrada do Prowlarr de forma 100% transparente.

### 🎮 D. Preservação de Jogos Retrô (`stacks/romm/`)
* **Serviços:** `romm`, `romm-db` (MariaDB)
* **Objetivo:** Gerenciamento de acervos de ROMs e emulação via interface WebAssembly.
* **Diferencial Técnico:** Implementação de uma barreira de integridade (*Healthcheck*) no contêiner do banco de dados relacional. O serviço principal do `romm` só inicia o seu runtime após o MariaDB reportar estado saudável (`service_healthy`), evitando falhas de comunicação no boot.

### 🛡️ E. Rede & Proxy Reverso (`stacks/cloudflared/`)
* **Serviços:** `cloudflared`
* **Objetivo:** Criação do túnel criptografado reverso com as bordas da Cloudflare.
* **Diferencial Técnico:** Camada de segurança em nível de processo que elimina completamente a necessidade de abertura de portas físicas (Port Forwarding) no roteador da rede local.

### 📊 F. Monitoramento & Governança (`stacks/management/`)
* **Serviços:** `homepage`, `portainer`, `scrutiny`, `uptime-kuma`
* **Objetivo:** Monitoramento de hardware, auditoria de contêineres e dashboard centralizador.
* **Diferencial Técnico:** O **Homepage** monta o soquete do Docker em modo estrito de leitura (`ro`) e restringe acessos via cabeçalhos controlados por ambiente (`HOMEPAGE_ALLOWED_HOSTS`). O **Portainer** atua com a diretiva `no-new-privileges:true`, enquanto o **Scrutiny** acessa diretamente o subsistema `/run/udev` em modo privilegiado para auditar atributos S.M.A.R.T. dos discos físicos.

---

### 🚀 3. Como Inicializar os Serviços

Graças ao desacoplamento da arquitetura, você pode gerenciar, atualizar ou derrubar qualquer stack de forma independente.

Navegue até a raiz do repositório, garanta que seu arquivo `.env` de produção está configurado e execute o comando mapeando o caminho do módulo desejado:

```bash
# Exemplo: Inicializar apenas a stack de automação (Arr Stack)
docker compose --env-file .env -f stacks/arr-stack/docker-compose.yml up -d

# Exemplo: Reiniciar ou atualizar a nuvem privada (Nextcloud)
docker compose --env-file .env -f stacks/nextcloud/docker-compose.yml down
docker compose --env-file .env -f stacks/nextcloud/docker-compose.yml up -d

# Exemplo: Verificar logs em tempo real do túnel de rede
docker compose --env-file .env -f stacks/cloudflared/docker-compose.yml logs -f
```

---

### 🔄 Próximo Passo

Com os módulos de serviços mapeados e isolados logicamente, o próximo desafio é documentar o fluxo de tráfego externo e os critérios de segurança da camada de proxy reverso.

* [Voltar para a Página Inicial](../README.md)

* [Avançar para o Capítulo 03:](./03_network_security.md) 
    * *Segurança de Rede & Cloudflare Tunnels*
