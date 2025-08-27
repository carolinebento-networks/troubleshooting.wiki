
## 1. Introdução  

A execução de um processo de diagnóstico detalhado permite identificar rapidamente a origem da falha, seja ela **física, lógica, de configuração ou relacionada à segurança**.  
Além disso, contribui para a **prevenção de problemas recorrentes** e para a **estabilidade da infraestrutura de rede**.  

---

## 2. Implementação  

Este procedimento aplica-se a **servidores Windows físicos e virtuais**, em ambientes locais (on-premises) ou híbridos, que apresentem:  

- Problemas de conectividade.  
- Lentidão na rede.  
- Perda de pacotes.  
- Falhas em serviços de rede.  

---

## 3. Requisitos  

- Acesso ao servidor com **usuário administrador**.  
- Ferramentas:  
  - **WinMTR**  
  - **CMD**  
  - **PowerShell**  
- IPs relevantes:  
  - Gateway  
  - DNS  
  - IP do servidor  
  - IPs de destino  

---

## 4. Indicativos de Problemas de Rede  

- Perda de conectividade com a Internet ou rede local.  
- Lentidão no acesso a arquivos ou sistemas remotos.  
- Falhas no login remoto (**RDP, SSH**).  
- Resolução de nomes DNS não funcional.  
- Serviços de rede intermitentes (**SQL Server, AD, IIS**).  
- Alto tempo de resposta (latência) ou perda de pacotes.  

---

## 5. Troubleshooting  

A análise deve ser feita **do básico ao mais complexo**. Nem sempre todas as etapas são necessárias, mas devem ser executadas até a solução do problema.  

### 🔹 5.1 Configuração de Rede  

Verificar **IP, Máscara de Sub-rede, Gateway, DNS e DHCP**:  

```bash
ipconfig /all

```
Atenção: se o IP estiver no formato 169.XXX.XXX.XXX, significa que não obteve IP válido do DHCP.


### 🔹 5.2 Conectividade Básica

Testar comunicação com dispositivos locais e externos:

````
ping <gateway>
ping 8.8.8.8
ping <host interno>
ping <host de destino>
````
Use o parâmetro -t para ping contínuo.

### 🔹 5.3 Teste com MTU

Verificar fragmentação de pacotes (padrão: 1472 bytes + 28 bytes de cabeçalho):

````
ping -f -l 1472 8.8.8.8
````
Ajustar valor até encontrar o MTU ideal, ou seja, não haver perda de pacotes em excesso ou padronizada.

### 🔹 5.4 MTR Bidirecional (WinMTR)
Download aqui: https://winmtr.net/?utm_source=chatgpt.com
Executar no mínimo 5 minutos em ambos os sentidos (ida e volta).
Identifica perda de pacotes e latência por salto.

Interpretação:

Perda na ida → pode estar no servidor local, rede interna ou salto intermediário. 
Deve se observar se chega 100% no destino (último salto) ou se apresenta time out em algum IP específico durante a rota.

Perda na volta → pode estar no destino ou em firewalls intermediários.

Realizando ambas verificações, verá se a perda está em saltos identicos, se apenas em uma direção está perdendo pacote por fazerem rotas distintas de ida e volta ou se o pacote não está saindo da rede interna.

### 🔹 5.5 Teste Comparativo (MTR para outro IP)

Executar em outro IP confiável para comparação:

8.8.8.8 – Google DNS

1.1.1.1 – Cloudflare DNS

Outro servidor interno (fora da sub-rede envolvida).

### 🔹 5.6 PathPing – Análise de Perda por Salto

Etapa paralela ou conjunta ao MTR, por fazerem a mesma função, na teoria. É recomendado realizar, para caso ocorra alguma discrepância nos resultados, consiga enxergar onde está. 

Combina ping + tracert para medir perda em cada salto:

````
pathping 8.8.8.8
pathping <destino>
````

Aqui, terá a comparação clara entre o DNS público da google e o IP de destino. Assim, poderá ver se pode estar somente na rota até o IP específico.

### 🔹 5.7 TCPing – Verificação de Portas
Ferramenta externa para testar portas específicas, deve baixar no servidor/pc para realizar os comandos:

````
tcping <destino> 80        :: Testa conectividade HTTP
tcping <destino> 3389      :: Testa RDP
tcping 8.8.8.8 53          :: Testa DNS Google
tcping <gateway> 443       :: Testa HTTPS no roteador
````

### 🔹 5.8 Test-NetConnection (PowerShell)
Comando nativo para teste de portas no Windows, substituindo a necessidade de ferramenta externa, como o tcping:

````
Test-NetConnection -ComputerName google.com -Port 443
Test-NetConnection -ComputerName 192.168.0.10 -Port 3389
````
TcpTestSucceeded : True → Porta acessível

TcpTestSucceeded : False → Porta bloqueada ou serviço inativo

### 🔹 5.9 Tracert – Teste de Roteamento

Exibe o caminho até o destino:

````
tracert www.google.com
tracert 8.8.8.8
````

Recomenda-se usar junto com ping, MTR e tcping para validar se o problema está na rota ou no serviço.

### 🔹 5.10 Diagnóstico DNS

Nslookup

Verificar resolução de nomes:

````
nslookup www.google.com
nslookup masterdaweb.com
````

FlushDNS

Limpar cache DNS:

````
ipconfig /flushdns
````

### 🔹 5.11 Status e Driver da Placa de Rede
Verificar adaptador de rede no PowerShell:

````
Get-NetAdapter | Select Name, Status, DriverInformation, LinkSpeed
````

Atualize drivers caso estejam desatualizados ou com falhas.

## 6. Conclusão

A aplicação deste fluxo de troubleshooting em Windows permite:

Identificar falhas de conectividade.

Detectar problemas de configuração ou DNS.

Verificar latência, perda de pacotes e bloqueios de portas.

Isolar problemas relacionados a firewall ou drivers.

Seguindo as etapas em ordem crescente de complexidade, garante-se uma análise estruturada e uma resolução eficiente dos problemas de rede em servidores Windows.