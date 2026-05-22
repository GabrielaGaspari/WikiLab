# 🛡️ Network & Security Setup

Esta seção documenta a arquitetura de rede, o fluxo de tráfego de borda e os mecanismos de segurança implementados para expor os serviços locais sem comprometer a integridade da rede interna do Homelab.

---

## 🌐 1. Arquitetura de Borda: Cloudflare Tunnels (`cloudflared`)

A exposição de serviços na internet tradicionalmente exige a abertura de portas físicas no roteador (Port Forwarding) e o gerenciamento de DNS dinâmico (DDNS), expondo o IP público residencial a varreduras maliciosas e ataques de negação de serviço (DDoS).

Para mitigar este vetor de ataque, o Homelab utiliza o **Cloudflare Tunnel** por meio do serviço `cloudflared`. 

### Como Funciona o Fluxo de Tráfego

1. O contêiner `cloudflared` inicia uma conexão de saída persistente utilizando protocolos leves em direção aos datacenters da Cloudflare.
2. Nenhuma porta de entrada (Inbound Port) é aberta no roteador ou no firewall do Ubuntu Server.
3. As requisições externas chegam aos servidores proxy da Cloudflare, passam por filtragem de segurança (WAF), e são encapsuladas e enviadas de volta para o contêiner local através do túnel criptografado.

---

## 🔒 2. Mecanismo de Injeção de Tokens

O token que valida a legitimidade do túnel com a zona de DNS é completamente externalizado da arquitetura declarativa por motivos de portfólio e segurança. O contêiner consome o token de forma segura a partir do arquivo de ambiente local:

* Configuração declarativa no arquivo: `command: tunnel run --token ${CLOUDFLARE_TUNNEL_TOKEN}`
* Chave correspondente injetada via arquivo `.env` oculto.

---

## 🌐 3. Isolamento e Resolução de Nomes Interna

Como os módulos do Docker Compose foram desacoplados por contexto, a segurança de tráfego entre eles é mantida por meio da rede externa do tipo bridge compartilhada.

### Políticas de Segurança de Rede

* **DNS Embutido:** Contêineres dentro da `homelab-network` comunicam-se entre si apenas referenciando o nome do serviço (ex: `http://nextcloud-db`). O tráfego permanece isolado na camada virtual do Docker, sem trafegar pela interface de rede física do host.
* **Bloqueio de Exposição:** Portas administrativas ou de bancos de dados (como a porta `3306` ou `5432` do MariaDB) não são mapeadas na seção `ports:` dos arquivos Compose, impedindo que dispositivos da rede local física (LAN) tentem realizar conexões diretas nos bancos.

---

## 🔄 Próximo Passo

Com a camada de segurança de borda estabelecida, o próximo passo é consolidar os procedimentos operacionais e comandos úteis de suporte.

* [Voltar para a Página Inicial](../README.md)

* [Avançar para o Capítulo 04: Troubleshooting & Dicas de Sufoco](04_troubleshooting.md)

---
