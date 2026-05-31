# 🛠️ Troubleshooting & Dicas de Sufoco

Esta seção serve como um livro de bordo técnico contendo os diagnósticos, comandos de emergência e resoluções de problemas críticos enfrentados durante a sustentação do Homelab.

---

## 🔍 1. Canivete Suíço de Diagnóstico Docker (Comandos Úteis)

Abaixo estão os comandos avançados essenciais para depurar, auditar e validar o comportamento do ecossistema do servidor.

### 📦 1.1. Ciclo de Vida e Controle de Stacks (Docker Compose)
Comandos essenciais para inicializar, derrubar, atualizar e forçar a reconstrução das suas stacks de serviços de forma declarativa.

```bash
# Subir todos os serviços declarados no arquivo YML em segundo plano (background):
docker compose up -d

# Parar e remover completamente os contêineres, redes virtuais e volumes anônimos da stack:
docker compose down

# Apenas parar os contêineres ativos (mantém o estado e as redes intactas para uma subida rápida):
docker compose stop

# Reiniciar todos os serviços da stack de forma limpa:
docker compose restart

# Forçar a recriação absoluta de todos os contêineres, ignorando o cache do Docker (útil se alterar permissões ou o arquivo .env):
docker compose up -d --force-recreate

# Inicializar os serviços limpando contêineres "órfãos" (serviços antigos que foram deletados do arquivo docker-compose.yml):
docker compose up -d --remove-orphans
# Também pode ser aplicado ao derrubar a stack:
docker compose down --remove-orphans

# Baixar (pull) as versões mais recentes das imagens declaradas nas tags (ex: ":latest") sem derrubar o serviço atual:
docker compose pull

# Verificar o status específico apenas dos contêineres que pertencem a esta stack:
docker compose ps
```

### 🐳 1.2. Gerenciamento, Recursos e Logs de Contêineres
Comandos agrupados essenciais para verificar rapidamente o status, monitorar a carga de hardware em tempo real e auditar o histórico de eventos da sua stack.

```bash
# Listar apenas os contêineres ativos e em execução no momento:
docker ps

# Listar absolutamente todos os contêineres (incluindo os parados ou com falha):
docker container ls -a

# Exibir o painel interativo de estatísticas (uso de CPU, Memória RAM e I/O de Rede):
docker stats

# Exibir todo o histórico de logs exportados pela saída padrão de um contêiner:
docker logs <nome_do_container>

# Acompanhar os logs em tempo real (prende o terminal e exibe as novas linhas geradas):
docker logs -f <nome_do_container>
```


### 💾 1.3. Inspeção Estatística de Espaço em Disco
Análise profunda do armazenamento e limpeza do subsistema de contêineres:

```bash
# Analisar Uso das Partições e Porcentagem de Ocupação do Host:
df -h

# Mapear Tamanho das Pastas no Diretório Atual para Identificar Vilões:
du -sh *

# Verificar o Consumo Real de Espaço do Subsistema Docker:
docker system df

# Limpeza Profunda e Segura de Todo o Ecossistema Docker (Imagens e Volumes Órfãos):
docker system prune -a --volumes -y
```

### 💾 1.4. Diagnóstico Físico e Saúde do Armazenamento (S.M.A.R.T.)
Monitorizar os atributos de saúde física dos discos (HDs e SSDs) é crucial para prever falhas de hardware antes que ocorra corrupção de dados. Embora o **Scrutiny** ofereça essa interface gráfica, podes extrair relatórios diretamente do terminal do host.

```bash
# Identificar o nome lógico dos teus discos no Ubuntu
sudo fdisk -l | grep "Disk /dev/"

# Ou listar de forma compacta em árvore:
lsblk

# Instalar o utilitário de auditoria física no host
sudo apt install smartmontools -y

# Verificar a saúde geral de um disco específico (Exemplo com /dev/sda)
sudo smartctl -H /dev/sda
# Se o retorno for PASSED, o disco não possui falhas iminentes detetadas pelo firmware.

# Extrair a tabela completa de atributos críticos de hardware
sudo smartctl -A /dev/sda
# Monitoriza valores como 'Reallocated_Sector_Ct' (Setores defeituosos isolados) e 'Current_Pending_Sector'. Valores acima de zero nesses campos indicam desgaste físico.

# Iniciar um teste de autodiagnóstico curto em segundo plano (Short Test)
sudo smartctl -t short /dev/sda

# Acompanhar o progresso e o resultado do teste de saúde
sudo smartctl -l selftest /dev/sda
```

### 🌐 1.5. Diagnóstico de Redes Inter-Container (Problemas na `homelab-network`)
Quando o Homepage ou o Uptime Kuma não consegue se comunicar com o Jellyfin ou Nextcloud por DNS interno:

```bash
# Inspecionar a Malha de Rede Virtual e Listar IPs Internos:
docker network inspect homelab-network

# Testar Resolução de DNS Interno de dentro de um Container Ativo:
docker exec -it uptime-kuma ping nextcloud -c 4

# Rastrear Rota de Pacotes Interna para Identificar Bloqueios:
docker exec -it uptime-kuma traceroute nextcloud
```

### 📊 1.6. Monitoramento de I/O de Disco e Processos Altos
Identificar qual processo de dentro do container está causando picos de hardware:

```bash
# Listar Árvore de Processos Internos do Container:
docker top <nome_do_container>

# Auditar Eventos do Daemon do Docker em Tempo Real (Últimos 10 minutos):
docker events --since 10m

# Verificar Gargalos de Escrita e Leitura Física nos Volumes (I/O):
iostat -xz 1 5
```

### 🔍 1.7. Inspeção Avançada de Metadados e Parâmetros Complexos
Validar se as variáveis do `.env` ou volumes bind mounts foram assimilados corretamente pelo Docker:

```bash
# Exibir JSON Completo de Configuração e Status do Healthcheck:
docker inspect <nome_do_container>

# Isolar e Filtrar Apenas o IP Interno do Container:
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <nome_do_container>

# Isolar e Validar as Variáveis de Ambiente Ativas no Runtime:
docker inspect --format='{{range .Config.Env}}{{println .}}{{end}}' <nome_do_container>
```

### 🧪 1.8. Depuração e Validação de Sintaxe do Docker Compose
Validar a estrutura de indentação dos arquivos YAML e simular a aplicação das variáveis de ambiente antes de enviá-los para produção:

```bash
#Compilar, Interpola o .env e Aponta Erros de Sintaxe no Arquivo:
docker compose -f stacks/arr-stack/docker-compose.yml config
```

### 💾 1.9. Cópia Rápida de Arquivos entre Host e Container
Extração emergencial de logs ocultos ou inserção de arquivos de configuração sem remontar volumes:

```bash
# Extrair Arquivo de Dentro do Container para o Host:
docker cp <nome_do_container>:/caminho/interno/do/arquivo.log ./arquivo_extraido.log

# Injetar Arquivo do Host para Dentro do Container:**
docker cp ./config_corrigida.conf <nome_do_container>:/etc/aplicacao/config.conf
```

---

## 🔄 2. O Loop de Reinicialização Infinita (`State: Restarting`)

### O Problema
Um erro na sintaxe de um arquivo de configuração interno ou falha na comunicação com o banco de dados faz com que um contêiner caia imediatamente após o boot, entrando em um loop infinito de reinicialização devido à diretiva restart: `unless-stopped`. Isso dificulta a leitura dos logs estáveis.

### Como Resolver
Interrompa o ciclo de loop forçando a parada do processo e investigue o log da última execução antes da queda:

```bash
# Parar o contêiner problemático imediatamente para cessar o consumo de CPU
docker stop <nome_do_container>

# Inspecionar o log de erro do processo interno que causou o crash (últimas 50 linhas)
docker logs --tail 50 <nome_do_container>
```

---


## 📁 3. O Terror das Permissões POSIX (Jellyfin / Nextcloud / Arr)

### O Problema
Ao transferir arquivos de mídia ou documentos via SFTP, gerenciadores de arquivos (como o Dolphin) ou montagens de rede, é comum o usuário host (`pias:1000`) criar arquivos com máscaras que impedem os contêineres de ler ou gravar dados, quebrando os escaneamentos do Jellyfin ou uploads do Nextcloud.

### A Solução (Scripts de Correção Rápida)
Caso os serviços reportem erros de `Permission Denied` nos logs, execute a restauração de propriedade e permissões estritas no host:

```bash
# 1. Forçar o proprietário correto (Usuário 1000:1000) recursivamente nas mídias e stacks gerais
sudo chown -R 1000:1000 /mnt/dados/media/
sudo chown -R 1000:1000 /mnt/dados/homelab/{jellyfin,romm,homepage,scrutiny,portainer,uptime-kuma,arr-stack}

# 2. Garantir permissões de leitura/escrita para pastas (755) e arquivos (644)
sudo find /mnt/dados/media/ -type d -exec chmod 755 {} +
sudo find /mnt/dados/media/ -type f -exec chmod 644 {} +
```

> ⚠️ ATENÇÃO CRÍTICA (Nextcloud)
O Nextcloud opera internamente com o utilizador web padrão do ecossistema Linux (`www-data / UID 33`), forçar o `UID 1000` na pasta do Nextcloud causará um colapso na aplicação. 

```bash
#Corrija o Nextcloud isoladamente:
sudo chown -R 33:33 /mnt/dados/homelab/nextcloud/
```

---

## 🚫 4. Conflito de Portas Amarradas ao Host (`Bind for 0.0.0.0 failed`)

### O Problema
Ao subir um novo contêiner (como a mudança de portas do qBittorrent ou RomM), o Docker Compose falha com o erro:
`Error starting userland proxy: listen tcp4 0.0.0.0:XXXX: bind: address already in use`.

### Como Diagnosticar e Resolver
Não tente adivinhar o que está travando a porta. Use o `sockstat` ou `lsof` para descobrir o ID do processo (PID) que sequestrou a porta e mate-o:

```bash
# Descobrir qual aplicação ou contêiner antigo está travando a porta (Ex: porta 8080)
sudo lsof -i :8080

# Ou utilizando netstat/ss
sudo ss -lptn 'sport = :8080'

# Derrubar o processo travado para liberar a porta para o Docker Compose
sudo kill -9 <PID_ENCONTRADO>
```

---


## 🔑 5. Falha na Sincronização de Metadados e APIs (RomM / Prowlarr)

### O Problema
O painel do RomM falha ao baixar capas de jogos (SteamGridDB) ou puxar dados históricos (IGDB/Twitch), ou o Prowlarr não consegue buscar novos indexadores, resultando em requisições vazias ou erros de autenticação HTTP `401 Unauthorized` ou `403 Forbidden`.

### Como Resolver

1. **Audite os Clocks do Servidor:** APIs modernas que utilizam tokens JWT rejeitam requisições se o relógio do seu servidor host estiver dessincronizado com os servidores mundiais por mais de alguns segundos. Force o ajuste via NTP:

```bash
# Reiniciar o Sincronizador de Tempo do Ubuntu:
sudo systemctl restart systemd-timesyncd

# Verificar se o horário está sincronizado com a internet
timedatectl
```

2. **Valide os Tokens no `.env`:** Verifique se não há espaços em branco, aspas desnecessárias ou caracteres corrompidos nas strings das chaves inseridas.
    
---

## 🔄 Próximo Passo

Com os guias de sustentação documentados, a gerência operacional do Homelab está protegida contra incidentes comuns de permissão e infraestrutura.

* [Voltar para a Página Inicial](../README.md)

---
