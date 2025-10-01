
## 1. Introdução

Esta documentação técnica aborda os principais aspectos do troubleshooting em ambiente Linux, com foco em identificação, análise e resolução de falhas comuns em sistemas operacionais baseados em Linux.
Há uma distinção em comandos a depender da distribuição Linux que está utilizado. Nessa documentação será abordado comandos levando em consideração essas distinções de forma básica, mas essencial. Necessário verificar a distribuição para realizar o troubleshooting de forma correta e eficiente.

---

## 2. Metodologia de Troubleshooting

O processo de troubleshooting deve seguir uma abordagem sistemática para garantir eficiência e precisão:

### 2.1. Etapas do Processo

1. **Identificação do Problema**  
   - Coletar informações do usuário ou sistema.
   - Verificar sintomas: lentidão, falhas de serviço, erros de boot, etc.

2. **Reprodução do Problema**  
   - Tentar reproduzir o erro em um ambiente controlado, certificando que não irá comprometer o servidor.

3. **Coleta de Dados**  
   - Analisar logs, uso de recursos, configurações e estado dos serviços. Deve ser realizado com cautela e atenção.

4. **Análise e Diagnóstico**  
   - Identificar a causa raiz com base nos dados coletados.

5. **Aplicação da Solução**  
   - Implementar correções (ajustes de configuração, reinício de serviços, atualizações, etc.).

6. **Verificação e Monitoramento**  
   - Confirmar que o problema foi resolvido e monitorar o sistema por alguns minutos para garantir solução.

7. **Documentação**  
   - Registrar o problema, causas e solução para futuras referências, principalmente se o problema for atípico.

---

## 3. Ferramentas de Diagnóstico Comuns

### 3.1. Monitoramento de Sistema

| Comando | Descrição |
|--------|----------|
| `top` / `htop` | Monitora uso de CPU, memória e processos em tempo real. |
| `free -h` | Mostra uso de memória RAM e swap. |
| `df -h` | Exibe uso de disco por partição. |
| `du -sh <diretório>` | Mostra o tamanho de um diretório. |
| `iostat` | Monitora uso de I/O de disco (parte do pacote `sysstat`). |
| `vmstat` | Mostra estatísticas de memória, CPU e processos. |
| `sar` | Relatórios de desempenho do sistema (requer `sysstat`). |

### 3.2. Análise de Logs

Os logs são fundamentais para diagnóstico. Localizações comuns (confirmar se estão nesse caminho):

- `/var/log/syslog` – Log geral do sistema (Debian/Ubuntu).
- `/var/log/messages` – Mensagens do sistema (RHEL/CentOS).
- `/var/log/auth.log` – Eventos de autenticação (Debian/Ubuntu).
- `/var/log/secure` – Autenticação (RHEL/CentOS).
- `/var/log/dmesg` – Mensagens do kernel (também acessível via `dmesg`).
- `journalctl` – Interface do `systemd` para logs (sistema moderno).


**Exemplos:**

```bash
# Ver logs do sistema em tempo real
journalctl -f

# Ver erros críticos nas últimas 24h
journalctl --since "24 hours ago" | grep -i "error\|fail\|critical"

# Ver logs do serviço SSH
journalctl -u ssh.service

````
Observação: O comando grep serve para localizar termos específicos, facilitando a busca de algum log específico.

## 4. Problemas Comuns e Soluções

### 4.1. Sistema Lento ou Congestionado

**Sintomas:** Alta latência, resposta lenta, uso elevado de recursos.

**Diagnóstico:**
```bash
top
htop
iostat -x 1
````

Causas comuns: 

    Processos consumindo CPU ou memória.
    Falta de swap ou memória insuficiente.
    Alto uso de I/O no disco.
     

Soluções: 

    Matar processos problemáticos com kill <PID> ou killall <nome>. Verificar quais processos estão em andamento que são importantes para o funcionamento do sistema.
    Aumentar swap (extensão da memória RAM movida pelo kernel para liberar a memória RAM para processos ativos) ou memória RAM. 
    Otimizar aplicações ou agendar tarefas pesadas para horários de menor carga através do cron (também utilizado para rodar scripts em horários determinados)
     
 
### 4.2. Falha de Boot 

Sintomas: Sistema não inicia, erro no GRUB, kernel panic. 

Diagnóstico: 

    Verificar mensagens do dmesg ou logs do boot.
    Usar modo de recuperação (recovery mode) ou live USB.
    Em ambientes virtualizados, verificar funcionamento da VM no hypervisor.

Observação: Se possível, garantir o backup antes de qualquer outra alteração que possa influenciar na quebra ou perda de dados. 


Causas comuns: 

    Corrupção do sistema de arquivos.
    Configuração incorreta do GRUB.
    Kernel danificado ou módulos ausentes.
     

Soluções: 

````
# Reinstalar GRUB (exemplo em Debian/Ubuntu)
sudo grub-install /dev/sda
sudo update-grub

# Verificar e reparar sistema de arquivos
fsck /dev/sda1

# Remontar sistema de arquivos em modo de leitura/escrita
mount -o remount,rw 
````

### 4.3. Serviços Não Iniciam 

Sintomas: Serviço não responde, erro ao iniciar. 

Diagnóstico: 

````
systemctl status <nome-servico>
journalctl -u <nome-servico>
````
Através dos logs, conseguirá ver qual o erro exato que está impedindo a inicialização do sistema e, assim, corrigir diretamente no arquivo, instalar dependências ou alterar permissões.

Causas comuns: 

    Porta já em uso.
    Falta de permissões.
    Arquivo de configuração incorreto.
    Dependência não satisfeita.
     

Soluções: 

````
# Reiniciar serviço
sudo systemctl restart <servico>

# Habilitar no boot
sudo systemctl enable <servico>

# Reler as configurações sem parar o serviço
sudo systemctl reload <serviço>

# Verificar portas ocupadas
sudo netstat -tulnp | grep :80 (porta que está analisando)
sudo ss -tulnp | grep :80 (porta que está analisando)
````
Para utilizar o *netstat*, é necessário instalar a distribuíção:

````
sudo apt install net-tools -y

````

### 4.4. Problemas de Rede 

Sintomas: Sem conexão, lentidão, ping falhando. 

Diagnóstico: 

````
ip a                  # Verificar interfaces
ping google.com       # Testar conectividade
traceroute google.com # Rastrear rota
nslookup google.com   # Testar DNS
dig google.com        # Consulta DNS detalhada
netstat -tuln         # Ver portas abertas
````
Causas comuns: 

    Configuração incorreta de IP.
    DNS mal configurado.
    Firewall bloqueando tráfego.
    Interface desativada.
     

Soluções: 

````
# Ativar interface
sudo ip link set eth0 up

# Configurar IP manualmente (exemplo)
sudo ip addr add 192.168.1.100/24 dev eth0

# Reiniciar serviço de rede
sudo systemctl restart NetworkManager
# ou
sudo systemctl restart networking.service
# ou (Ubuntu)
sudo netplan apply
````

## 4. Problemas Comuns e Soluções

### 4.1. Sistema Lento ou Congestionado

**Sintomas:** Alta latência, resposta lenta, uso elevado de recursos.

**Diagnóstico:**

````
top
htop
iostat -x 1 # monitorar estatísticas de CPU e I/O de discos com estatísticas estendidas (-x) a cada 1s (1). Alterar conforme necessidade

````

Causas comuns: 

    Processos consumindo CPU ou memória.
    Falta de swap ou memória insuficiente.
    Alto uso de I/O no disco.
     

Soluções: 

    Matar processos problemáticos com kill <PID> ou killall <nome>.
    Aumentar swap ou memória física.
    Otimizar aplicações ou agendar tarefas pesadas para horários de menor carga.
     

 
### 4.2. Falha de Boot 

Sintomas: Sistema não inicia, erro no GRUB, kernel panic. 

Diagnóstico: 

    Verificar mensagens do dmesg ou logs do boot.
    Usar modo de recuperação (recovery mode) ou live USB.
     

Causas comuns: 

    Corrupção do sistema de arquivos.
    Configuração incorreta do GRUB.
    Kernel danificado ou módulos ausentes.
     

Soluções: 

````
# Reinstalar GRUB (exemplo em Debian/Ubuntu)
sudo grub-install /dev/sda
sudo update-grub

# Verificar e reparar sistema de arquivos
fsck /dev/sda1

# Remontar sistema de arquivos em modo de leitura/escrita
mount -o remount,rw /
````
 
 
### 4.3. Serviços Não Iniciam 

Sintomas: Serviço não responde, erro ao iniciar. 

Diagnóstico: 

````
systemctl status <nome-servico>
journalctl -u <nome-servico>
```` 
 
Causas comuns: 

    Porta já em uso.
    Falta de permissões.
    Arquivo de configuração incorreto.
    Dependência não satisfeita.
     

Soluções: 

````
# Reiniciar serviço
sudo systemctl restart <servico>

# Habilitar no boot
sudo systemctl enable <servico>

# Verificar portas ocupadas
sudo netstat -tulnp | grep :80
sudo ss -tulnp | grep :80
 
```` 
 
### 4.4. Problemas de Rede 

Sintomas: Sem conexão, lentidão, ping falhando. 

Diagnóstico: 
````
ip a                  # Verificar interfaces
ping google.com       # Testar conectividade
traceroute google.com # Rastrear rota
nslookup google.com   # Testar DNS
dig google.com        # Consulta DNS detalhada
netstat -tuln         # Ver portas abertas
````
 

Causas comuns: 

    Configuração incorreta de IP.
    DNS mal configurado.
    Firewall bloqueando tráfego.
    Interface desativada.
     

Soluções: 
````
# Ativar interface
sudo ip link set eth0 up

# Configurar IP manualmente (exemplo)
sudo ip addr add 192.168.1.100/24 dev eth0

# Reiniciar serviço de rede
sudo systemctl restart NetworkManager
# ou
sudo systemctl restart networking
````
 
 
4.5. Permissões e Acesso Negado 

Sintomas: "Permission denied", usuário não pode acessar arquivo. 

Diagnóstico: 

````
ls -l <arquivo>
id <usuario>
groups <usuario>
````

Causas comuns: 

    Permissões inadequadas (chmod).
    Dono incorreto (chown).
    SELinux ou AppArmor bloqueando acesso.
     

Soluções: 

````
# Alterar permissões
chmod 644 arquivo.txt
chmod +x script.sh

# Alterar dono
chown usuario:grupo arquivo.txt

# Verificar status do SELinux
getenforce
sestatus

# Desativar temporariamente SELinux (não recomendado em produção)
sudo setenforce 0
````
4.6. Disco Cheio 

Sintomas: Erros de escrita, serviços parando. 

Diagnóstico: 
````
df -h
du -sh /var/* | sort -hr | head -10
````
Soluções: 

    Limpar logs antigos em /var/log (ex: usar logrotate ou remover manualmente).
    Remover pacotes desnecessários:

````
sudo apt autoremove    # Debian/Ubuntu
sudo yum autoremove    # RHEL/CentOS (versões recentes)
````

    Expandir partição (se possível via LVM ou redimensionamento de disco).
    Mover arquivos grandes para outro disco ou sistema de armazenamento.
     

 
## 5. Boas Práticas de Troubleshooting 

    Sempre faça backup antes de alterar configurações.
    Use ambientes de teste para simular correções.
    Documente cada etapa do processo.
    Utilize ferramentas de monitoramento contínuo (ex: Nagios, Zabbix, Prometheus).
    Mantenha o sistema atualizado com apt upgrade, yum update, etc.
    Evite reiniciar o sistema como primeira solução — entenda a causa.
     

 
## 6. Conclusão 

O troubleshooting em Linux exige conhecimento técnico, paciência e uma abordagem metódica. Com o uso adequado das ferramentas nativas do sistema, análise de logs e compreensão dos serviços e componentes envolvidos, é possível diagnosticar e resolver a maioria dos problemas de forma eficiente. Portanto, oriento que realize cada passo a passo com muita cautela e atenção.
 
## 7. Referências 

    man pages: man systemctl, man journalctl, man dmesg
    Documentação oficial do systemd: [https://www.freedesktop.org/wiki/Software/systemd/ ](https://www.freedesktop.org/wiki/Software/systemd/)
    Guia do sysstat: [https://github.com/sysstat/sysstat ](https://github.com/sysstat/sysstat)
    Linux Documentation Project (tldp.org)
