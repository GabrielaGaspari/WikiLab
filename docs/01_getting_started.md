# 🚀 Getting Started

Esta seção documenta o passo a passo para a preparação do sistema operacional host, estruturação do sistema de arquivos para persistência de dados e a instalação dos runtimes necessários para levantar a stack de serviços do Homelab.

---

## 🖥️ 1. Preparação do OS Host (Ubuntu Server)

O servidor utiliza a distribuição **Ubuntu Server LTS**, escolhida pela sua estabilidade a longo prazo, suporte robusto a contêineres e compatibilidade nativa com o subsistema de armazenamento do Docker.

### Atualização Inicial do Sistema
Antes de instalar qualquer dependência, é imperativo garantir que o kernel e os pacotes de segurança do Ubuntu estão na sua versão mais estável:

```bash
sudo apt update && sudo apt upgrade -y
```

### Otimizações do Sistema (Prevenção de Suspensão)
Para evitar que o servidor entre em suspensão ou desligue interfaces de rede por gestão de energia (comum se estiver reutilizando um hardware antigo ou computador portátil):

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

---

## 📂 2. Arquitetura de Armazenamento & Volumes Persistentes

Um dos pilares da Infraestrutura como Código (IaC) é a separação total entre o ciclo de vida do contêiner (efêmero) e os dados da aplicação (persistentes). No nosso setup, centralizamos todos os dados persistentes no caminho `/mnt/dados/homelab/`.

### 💾 Preparação e Montagem do Volume Lógico (LVM)
Antes de estruturar os diretórios, é crucial garantir que o volume de armazenamento gerenciado via LVM esteja corretamente mapeado e montado de forma persistente. Isso garante que o sistema de arquivos host não seja inundado com dados caso o disco desmonte acidentalmente.

1. Identificação do Volume e UUID
Descubra o caminho do seu volume lógico (ex: /dev/mapper/vg_dados-lv_homelab) e anote o seu respectivo UUID para uma montagem segura:

```bash
# Listar os volumes lógicos ativos
sudo lvdisplay

# Capturar o UUID da partição
sudo blkid
```

2. Formatação do Sistema de Arquivos (Apenas para volumes novos)
Se o volume LVM acabou de ser criado e está cru, formate-o utilizando ext4 (padrão sólido) ou xfs:

```bash
# CUIDADO: Execute apenas se o disco for novo e não contiver dados
sudo mkfs.ext4 /dev/mapper/vg_dados-lv_homelab
```

3. Montagem Persistente no FSTAB
Para garantir que o disco seja montado automaticamente sempre que o servidor for reiniciado, registre-o no arquivo de controle de montagem do sistema:

```bash
# Criar o ponto de montagem raiz
sudo mkdir -p /mnt/dados

# Editar o arquivo fstab
sudo nano /etc/fstab
```

Adicione a seguinte linha ao final do arquivo (substituindo o UUID pelo valor que você capturou no passo 1):

```plaintext
# Montagem do disco de dados do Homelab (LVM)
UUID=12345678-abcd-1234-abcd-1234567890ab    /mnt/dados    ext4    defaults    0    2
```

4. Validação da Montagem
Nunca reinicie o servidor sem antes testar a sintaxe do fstab. Recarregue as montagens e verifique se o volume foi atrelado ao diretório corretamente:

```bash
# Tentar montar tudo o que está declarado no fstab
sudo mount -a

# Confirmar se o disco aparece montado em /mnt/dados com o tamanho correto
df -h | grep /mnt/dados
```

### Criação da Árvore de Diretórios
Para garantir que as montagens do Docker (Bind Mounts) funcionam corretamente e os contêineres conseguem ler e escrever as suas configurações desde o primeiro segundo, execute a criação da estrutura base:

```bash
# Diretório raiz da infraestrutura de dados no disco de armazenamento
sudo mkdir -p /mnt/dados/media
sudo mkdir -p /mnt/dados/homelab/jellyfin/{config,cache}
sudo mkdir -p /mnt/dados/homelab/nextcloud/{app,data,db}
sudo mkdir -p /mnt/dados/homelab/romm/{config,library,assets}
sudo mkdir -p /mnt/dados/homelab/homepage/config
sudo mkdir -p /mnt/dados/homelab/scrutiny
sudo mkdir -p /mnt/dados/homelab/portainer
sudo mkdir -p /mnt/dados/homelab/uptime-kuma/data

# Criação das pastas de configuração da Stack Arr centralizadas no LVM
sudo mkdir -p /mnt/dados/homelab/arr-stack/{prowlarr,radarr,sonarr,qbittorrent}
```

---

## 🐳 3. Instalação e Configuração do Docker Engine

Não utilizamos a versão do Docker empacotada no `snap` por limitações de permissões em partições montadas fora da `/home`. Instalamos o motor oficial do Docker diretamente através do repositório upstream.

### Instalação do Runtime e Plugins
Instale o motor principal e o plugin moderno do Compose (que substituiu o antigo comando binário isolado `docker-compose` pelo comando integrado `docker compose`):

```bash
sudo apt install docker.io docker-compose-plugin -y
```

## Gestão de Permissões POSIX (Segurança do Administrador)
Por padrão, o daemon do Docker corre com privilégios de `root`. Para que possa gerir os seus containers, inspecionar logs e levantar a stack sem precisar de digitar `sudo` a toda a hora, adicione o seu utilizador local ao grupo do Docker:

```bash
sudo usermod -aG docker $USER
```

⚠️ ***IMPORTANTE:*** Para que o Ubuntu aplique esta nova regra de grupo ao seu terminal atual, é necessário terminar a sessão SSH/Consola e voltar a entrar, ou forçar o recarregamento com o comando: `newgrp docker`.

##  Criação da Rede Unificada Inter-Docker
Como optamos pela arquitetura avançada de **Docker Compose Separados**, precisamos de uma ponte (bridge) externa isolada do sistema para que os contêineres de subpastas diferentes consigam se comunicar via DNS interno. Crie a rede executando:

```bash
docker network create homelab-network
```

---

## 🔑 4. Segurança do Ambiente e o Ficheiro `.env`

Para publicar este projeto de forma segura no GitHub como portfólio, as credenciais confidenciais (chaves de API, tokens de túnel e palavras-passe de bases de dados) são externalizadas da infraestrutura declarativa.

O repositório disponibiliza um arquivo modelo chamado `.env.example` na raiz do projeto. Para colocar o ambiente em produção, copie o modelo para o arquivo real e configure seus valores privados:

```bash
# Copiar o modelo de exemplo para o arquivo que o Docker Compose lerá
cp .env.example .env

# Editar as variáveis com suas chaves e senhas reais
nano .env
```

---

## 🔄 Próximo Passo

Com o sistema operacional limpo, armazenamento mapeado, rede criada e as variáveis de ambiente blindadas, a fundação está concluída.

* [Voltar para a Página Inicial](./README.md)

* [Avançar para o Capítulo 02:](./docs/02_services_stack.md) 
    * *Detalhes da Stack de Serviços para analisar o mapeamento do Docker Compose para cada aplicação.*

---
