# 🏠 WikiLab

Bem-vindo à documentação oficial do meu Homelab pessoal. Este repositório funciona como **Infrastructure as Code (IaC)** e centraliza a configuração de um servidor focado em streaming de mídia, nuvem privada, automação de downloads e monitoramento.

Toda a infraestrutura foi projetada para ser portátil, resiliente e segura, rodando sobre o **Ubuntu Server** utilizando **Docker** e **Docker Compose** de forma totalmente desacoplada e modular.

---

## 📖 Menu de Navegação (Documentation Index)

Navegue pelas seções da documentação para entender a arquitetura ou replicar o laboratório:

* [🏠 Introduction](./README.md)
* [🚀 Getting Started](./docs/01_getting_started.md)
    * *Instalação do Docker, setup do Ubuntu Server, rede externa e árvore de diretórios.*
* [📦 Services & Apps Stack](./docs/02_services_stack.md)
    * *Visão detalhada e modular de cada serviço, automações e governança.*
* [🛡️ Network & Security Setup](./docs/03_network_security.md)
    * *Configuração do Cloudflared (Tunnels) e isolamento de redes virtuais Docker.*
* [🛠️ Troubleshooting & Dicas de Sufoco](./docs/04_troubleshooting.md)
    * *Central de diagnósticos, scripts de emergência e correções de permissões POSIX no Linux.*
    
---

## 🖼️ Visão Geral do Ecossistema

Os arquivos declarativos de configuração estão divididos por contexto dentro do diretório `stacks/`. Os volumes de persistência de dados estão mapeados diretamente no sistema de arquivos do host (`/mnt/dados/homelab/` e `~/.config/`). 

Esta gerência modular garante que serviços independentes possam ser atualizados, reiniciados ou reconstruídos sem gerar downtime no restante do ecossistema do servidor.

---
*Documentação desenvolvida por Gabriela Gaspari e Lucas Soares como projeto de Portfólio de Infraestrutura, Redes e DevOps.*
