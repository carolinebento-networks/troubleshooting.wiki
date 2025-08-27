## 📖 Introdução
Conectividade é a capacidade de dispositivos e sistemas de se comunicarem entre si em uma rede, seja local (LAN) ou remota (WAN/Internet).  
Garantir uma boa conectividade envolve verificar **configurações de rede, protocolos, serviços e infraestrutura**.

---

## 🛠️ Conceitos Fundamentais

### 1. Endereçamento IP
- **IPv4**: 32 bits (ex.: `192.168.0.10`)  
- **IPv6**: 128 bits (ex.: `2001:0db8::1`)  
- Máscara de Sub-rede define a faixa de IPs válidos.  
- Gateway padrão permite comunicação com redes externas.  

### 2. DNS (Domain Name System)
- Tradução de nomes de domínio em endereços IP.  
- Exemplo: `ping google.com` → retorna `142.250.217.46`  

### 3. Protocolos de Rede
- **TCP (Transmission Control Protocol)**: Confiável, orientado à conexão.  
- **UDP (User Datagram Protocol)**: Rápido, não orientado à conexão.  
- **ICMP (Internet Control Message Protocol)**: Usado em ferramentas como `ping` e `traceroute`.  

### 4. Camadas OSI Relevantes
- **Camada 1 - Física**: Cabos, Wi-Fi, hardware.  
- **Camada 2 - Enlace**: Endereços MAC, switches.  
- **Camada 3 - Rede**: Roteamento, IP.  
- **Camada 4 - Transporte**: TCP/UDP.  

---

## 🔍 Procedimentos de Diagnóstico

### Siga a documentação [clicando aqui](https://github.com/carolinebento-networks/troubleshooting/wiki/Documenta%C3%A7%C3%A3o-de-Troubleshooting) 

---

## 🚨 Problemas Comuns e Soluções

| Problema                        | Causa Provável                       | Solução                                               |
|---------------------------------|---------------------------------------|------------------------------------------------------|
| 🚫 Sem acesso à Internet        | 🔌 Cabo desconectado / 📶 Wi-Fi fora de alcance | 🔎 Verificar conexões físicas e SSID                     |
| ⚠️ IP inválido (169.254.x.x)    | 🖥️ Falha no DHCP                       | 🔄 Reiniciar interface ou configurar IP manual           |
| 🌐 DNS não responde             | 🛑 Servidor DNS indisponível           | 📝 Alterar para DNS público (ex.: `8.8.8.8`, `1.1.1.1`) |
| ⏱️ Alta latência                | 📈 Congestionamento de rede            | ⚙️ Verificar tráfego e configurar QoS no roteador        |
| 📉 Pacotes perdidos             | 🔧 Problemas físicos ou de provedor    | 🛰️ Testar em diferentes pontos e contatar ISP            |


---


## 📌 Boas Práticas

- 🧪 Sempre testar conectividade **local antes da externa**.  
- 🖥️ Utilizar **endereços IP fixos** para servidores críticos.  
- 📊 Monitorar rede com ferramentas como **Nagios, Zabbix ou PRTG**.  
- 📝 Documentar mudanças na **infraestrutura de rede**.  

---

## 📚 Referências

- 📖 [RFC 791 - Internet Protocol](https://datatracker.ietf.org/doc/html/rfc791)  
- 🌐 [RFC 1035 - Domain Names](https://datatracker.ietf.org/doc/html/rfc1035)  
- 🔎 [Documentação](https://github.com/carolinebento-networks/troubleshooting/wiki/Documenta%C3%A7%C3%A3o-de-Troubleshooting)  

