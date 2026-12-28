# Guia de montagem

## 1. Equipamentos e cabos

| Origem | Destino |
|---|---|
| R-ISP Gi0/0 | FW-ASA Gi1/1 |
| R-ISP Gi0/1 | Servidor de teste 198.51.100.10/24 |
| FW-ASA Gi1/2 | R-EDGE Gi0/2 |
| FW-ASA Gi1/3 | SW-DMZ Gi0/1 |
| R-EDGE Gi0/0 | SW-CORE-01 Gi1/0/24 |
| R-EDGE Gi0/1 | SW-CORE-02 Gi1/0/24 |
| SW-CORE-01 Gi1/0/21-22 | SW-CORE-02 Gi1/0/21-22 |
| SW-ACC-0N Gi0/1 | SW-CORE-01 Gi1/0/N |
| SW-ACC-0N Gi0/2 | SW-CORE-02 Gi1/0/N |
| SW-SRV Gi0/1 e Gi0/2 | Gi1/0/9 de SW-CORE-01 e SW-CORE-02 |
| SW-SRV Fa0/7 | R-VOZ Fa0/0 |

Modelos: R-ISP e R-EDGE 2911, R-VOZ 2811, FW-ASA 5506-X, cores 3650-24PS, demais switches 2960-24TT.

- No 3650, instale a fonte de alimentação na aba Physical.
- O 2960-24TT não fornece PoE: ligue o adaptador de energia dos telefones.
- Use PVST em todos os switches da rede interna. Depois de configurar os links redundantes, salve com `write memory` e reinicie os switches, um por vez. Sem isso, o Packet Tracer pode não bloquear os caminhos duplicados.

## 2. Ordem

1. Cores, SW-SRV e servidores
2. SW-ACC-01 com um PC, um telefone, uma impressora e uma câmera
3. R-EDGE, R-VOZ, FW-ASA, R-ISP e DMZ
4. Testes abaixo
5. Demais switches e dispositivos, copiando os já prontos

Troque as senhas antes de colar. Cole em blocos e observe mensagens de erro. Se `crypto key generate` pedir o tamanho, informe 2048.

## 3. Servidores

Servidores internos: máscara 255.255.255.0, gateway 10.10.90.1. DMZ: gateway 172.16.50.1.

No SRV-DHCP (10.10.90.10), crie estes pools, todos com máscara 255.255.255.0 e DNS 10.10.90.11:

| Pool | Gateway | IP inicial | Máximo |
|---|---|---|---|
| DIRETORIA | 10.10.10.1 | 10.10.10.21 | 200 |
| FINANCEIRO | 10.10.20.1 | 10.10.20.21 | 200 |
| RH | 10.10.30.1 | 10.10.30.21 | 200 |
| COMERCIAL | 10.10.40.1 | 10.10.40.21 | 200 |
| TI | 10.10.50.1 | 10.10.50.21 | 200 |
| IMPRESSORAS | 10.10.70.1 | 10.10.70.21 | 200 |
| CAMERAS | 10.10.80.1 | 10.10.80.21 | 200 |
| VISITANTES | 10.10.100.1 | 10.10.100.21 | 200 |

O pool de voz fica no R-VOZ (10.10.60.5). No SRV-DNS, crie `www.empresa.local` para 172.16.50.10. Ative HTTP/HTTPS no SRV-WEB, NTP e Syslog no SRV-NTP-SYSLOG e IoT no SRV-NVR-IOT. 

### Wi-Fi com WPA2-PSK

O arquivo pronto usa o Wi-Fi sem senha. Para proteger, configure à mão, com a mesma senha dos dois lados:

1. Em cada access point: **Config > Port 1**, marque **WPA2-PSK**, informe a senha e escolha **AES**.
2. Em cada celular: **Config > Wireless0**, repita o SSID, o WPA2-PSK, a senha e o AES.
3. Confira se o celular recebeu IP `10.10.100.x`.
4. Troque a senha de um celular por uma errada, desligue-o e ligue-o de novo. Ele deve ficar sem conexão.

## 4. Testes

| Teste | Resultado esperado |
|---|---|
| PC de cada setor recebe IP | Sim |
| PC do Financeiro faz ping em 10.10.20.1 | Sim |
| PC do Financeiro faz ping em PC do RH | Bloqueado |
| PC da TI faz ping em PC do RH | Sim |
| PC da TI abre SSH em 10.10.99.11 (`ssh -l admin 10.10.99.11`, depois `enable`) | Sim |
| PC do Comercial abre SSH em 10.10.99.11 | Bloqueado |
| Visitante abre o site da DMZ | Sim |
| Visitante faz ping em 10.10.90.12 | Bloqueado |
| Servidor externo abre http://203.0.113.3 | Sim |
| Ramal 6001 liga para 6002 | Sim |
| Desligar SW-CORE-01 e testar um PC | Volta após a convergência |
| Desligar SW-CORE-02 e testar um PC | Volta após a convergência |
| Desligar um uplink de um switch de acesso | O setor continua com rede |
| Desligar o link entre R-EDGE e FW-ASA | Internet e DMZ param; a rede interna continua |
| Ping do Financeiro para o RH e consulta ao Syslog do SRV-NTP-SYSLOG | Registro `IPACCESSLOGDP` com origem e destino |

Nos testes de queda, desligue um link por vez, espere cerca de 90 segundos de simulação antes de testar e confirme que a rede voltou ao normal antes do próximo. Faça isso em uma cópia do arquivo.

Verificação: `show vlan brief`, `show interfaces trunk`, `show etherchannel summary`, `show standby brief`, `show ip ospf neighbor`, `show access-lists`, `show port-security`, `show ephone`.
