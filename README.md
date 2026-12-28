# Rede corporativa no Cisco Packet Tracer

Projeto de laboratório de uma empresa fictícia com 250 dispositivos finais, segmentação por VLAN, telefonia IP, câmeras, Wi-Fi de visitantes, DMZ e firewall.

![Topologia no Packet Tracer](docs/img/topologia.png)

> **Status:** montada e testada no Packet Tracer 9.2.0. Abra [rede-corporativa.pkt](rede-corporativa.pkt). Os 12 testes de acesso passaram com a rede completa e com qualquer um dos dois núcleos desligado; veja [Resultados](#resultados) e [Limitações](#limitações).

## Conteúdo

- [Objetivo](#objetivo)
- [Por que isso importa para o negócio](#por-que-isso-importa-para-o-negócio)
- [Topologia](#topologia)
- [Equipamentos](#equipamentos)
- [Dispositivos finais](#dispositivos-finais)
- [VLANs](#vlans)
- [Servidores e serviços](#servidores-e-serviços)
- [Redundância](#redundância)
- [Roteamento e internet](#roteamento-e-internet)
- [Segurança aplicada](#segurança-aplicada)
- [Resultados](#resultados)
- [O que continua funcionando em cada falha](#o-que-continua-funcionando-em-cada-falha)
- [Como usar](#como-usar)
- [Arquivos](#arquivos)
- [Problemas encontrados](#problemas-encontrados)
- [Limitações](#limitações)

## Objetivo

Simular a rede de uma empresa de médio porte e praticar, em um só laboratório, o que ela costuma exigir:

- separar setores, câmeras, telefones e visitantes;
- manter a rede no ar quando o switch principal para;
- publicar um site na internet sem expor a rede interna;
- administrar os equipamentos com acesso restrito.

## Por que isso importa para o negócio

Para quem decide o investimento, a pergunta é o que cada escolha evita:

| Escolha | O que evita para a empresa |
|---|---|
| Dois switches principais | Que a falha de um deles pare todos os setores |
| Dois cabos por switch de acesso | Que um cabo rompido deixe um setor sem rede |
| Setores separados | Que um computador invadido alcance facilmente os outros setores |
| Visitantes isolados | Que alguém no Wi-Fi chegue aos servidores internos |
| Site público na DMZ | Que um ataque ao site abra caminho direto para a rede interna |
| Bloqueios registrados em um servidor | Que uma tentativa de acesso indevido passe sem deixar rastro |

Em uma empresa real, a implantação pode ser feita em etapas, conforme o risco e o orçamento:

1. **Separar e proteger:** VLANs, regras de acesso e firewall.
2. **Não parar:** segundo núcleo e cabos redundantes.
3. **Enxergar:** registros centralizados e monitoramento.
4. **Eliminar pontos únicos:** segundo firewall, segundo roteador de borda e segundo link de internet.

## Topologia

```mermaid
flowchart TD
  ISP[R-ISP] --- FW[FW-ASA 5506-X]
  FW --- DMZ[SW-DMZ: web e DNS externo]
  FW --- R[R-EDGE 2911: OSPF]
  R --- C1[SW-CORE-01 3650]
  R --- C2[SW-CORE-02 3650]
  C1 ---|Po1, 2 cabos| C2
  C1 --- A[SW-ACC-01 a 08: 2960]
  C2 --- A
  C1 --- S[SW-SRV: servidores internos]
  C2 --- S
  S --- V[R-VOZ 2811: telefonia]
```

## Equipamentos

| Equipamento | Modelo | Função | Configuração |
|---|---|---|---|
| R-ISP | 2911 | Provedor de internet simulado | [R-ISP.txt](configs/R-ISP.txt) |
| FW-ASA | ASA 5506-X | NAT, DMZ e bloqueio de entrada | [FW-ASA.txt](configs/FW-ASA.txt) |
| R-EDGE | 2911 | Borda e OSPF | [R-EDGE.txt](configs/R-EDGE.txt) |
| R-VOZ | 2811 | Telefonia e DHCP de voz | [R-VOZ.txt](configs/R-VOZ.txt) |
| SW-CORE-01 | 3650-24PS | Núcleo: roteamento entre VLANs, HSRP e ACLs | [SW-CORE-01.txt](configs/SW-CORE-01.txt) |
| SW-CORE-02 | 3650-24PS | Núcleo redundante | [SW-CORE-02.txt](configs/SW-CORE-02.txt) |
| SW-SRV | 2960-24TT | Servidores internos | [SW-SRV.txt](configs/SW-SRV.txt) |
| SW-DMZ | 2960-24TT | Servidores públicos | [SW-DMZ.txt](configs/SW-DMZ.txt) |
| SW-ACC-01 | 2960-24TT | Diretoria | [SW-ACC-01.txt](configs/SW-ACC-01.txt) |
| SW-ACC-02 | 2960-24TT | Financeiro | [SW-ACC-02.txt](configs/SW-ACC-02.txt) |
| SW-ACC-03 | 2960-24TT | RH | [SW-ACC-03.txt](configs/SW-ACC-03.txt) |
| SW-ACC-04 a 06 | 2960-24TT | Comercial (e câmeras no 06) | [04](configs/SW-ACC-04.txt), [05](configs/SW-ACC-05.txt), [06](configs/SW-ACC-06.txt) |
| SW-ACC-07 | 2960-24TT | TI | [SW-ACC-07.txt](configs/SW-ACC-07.txt) |
| SW-ACC-08 | 2960-24TT | Câmeras e Wi-Fi | [SW-ACC-08.txt](configs/SW-ACC-08.txt) |

## Dispositivos finais

| Tipo | Quantidade |
|---|---|
| Computadores | 110 |
| Telefones IP | 40 |
| Celulares (Wi-Fi) | 40 |
| Câmeras | 30 |
| Impressoras | 12 |
| Access points | 10 |
| Servidores | 8 |
| **Total** | **250** |

Lista completa, com switch e porta: [docs/inventario.csv](docs/inventario.csv).

## VLANs

Cada VLAN usa `10.10.<VLAN>.0/24`. O gateway é o `.1` (virtual, HSRP).

| VLAN | Uso | Regra principal |
|---|---|---|
| 10, 20, 30, 40 | Diretoria, Financeiro, RH, Comercial | Sem acesso entre setores, câmeras ou gerência |
| 50 | TI | Administra a rede por SSH |
| 60 | Voz | DHCP e ramais 6001 a 6040 no R-VOZ |
| 70 | Impressoras | Só respondem a conexões |
| 80 | Câmeras | Só falam com o NVR e respondem à TI |
| 90 | Servidores | IP fixo |
| 99 | Gerência | IPs dos switches |
| 100 | Visitantes | Só internet, DNS e site da DMZ |
| 998 / 999 | Portas sem uso / nativa | Sem usuários |

Outras redes:

| Rede | Uso |
|---|---|
| `172.16.50.0/24` | DMZ |
| `203.0.113.0/29` | Internet (lado externo do ASA) |
| `198.51.100.0/24` | Servidor de teste na internet |
| `10.10.253.0/30` | Trânsito entre os núcleos (VLAN 200) |
| `10.10.254.0/30`, `.4/30`, `.8/30` | R-EDGE com SW-CORE-01, SW-CORE-02 e FW-ASA |

## Servidores e serviços

| Servidor | IP | Serviço |
|---|---|---|
| SRV-DHCP | 10.10.90.10 | DHCP de 8 VLANs, via `ip helper-address` |
| SRV-DNS | 10.10.90.11 | DNS interno |
| SRV-ARQUIVOS | 10.10.90.12 | Arquivos |
| SRV-EMAIL | 10.10.90.13 | E-mail |
| SRV-NTP-SYSLOG | 10.10.90.14 | Hora e registros dos equipamentos |
| SRV-NVR-IOT | 10.10.90.15 | Gravação das câmeras |
| SRV-WEB | 172.16.50.10 | Site público, na DMZ |
| SRV-DNS-EXT | 172.16.50.11 | DNS público, na DMZ |

`www.empresa.local` aponta para 172.16.50.10 no DNS interno e para 203.0.113.3 no externo. O R-VOZ entrega IP aos telefones e registra os ramais.

## Redundância

- **Gateway:** os dois núcleos respondem pelo mesmo IP com HSRP. Se um para, o outro assume.
- **Divisão de carga:** SW-CORE-01 é o ativo nas VLANs 10, 20, 30, 40, 50 e 99; SW-CORE-02, nas VLANs 60, 70, 80, 90 e 100. A raiz do spanning-tree é definida manualmente por VLAN e segue a mesma divisão. Assim, em operação normal, o tráfego dos setores chega direto ao gateway ativo, sem passar pelo link entre os núcleos.
- **Links:** cada switch de acesso e o SW-SRV têm um cabo para cada núcleo. O spanning-tree bloqueia o caminho duplicado.
- **Entre os núcleos:** dois cabos agregados em EtherChannel (Po1).
- **Até a borda:** cada núcleo tem seu próprio link com o R-EDGE.

## Roteamento e internet

- Os núcleos roteiam entre as VLANs e trocam rotas com o R-EDGE por OSPF, área 0.
- O R-EDGE anuncia a rota padrão, que segue para o ASA.
- A rede interna sai para a internet com NAT no IP externo do ASA.
- SRV-WEB e SRV-DNS-EXT têm NAT estático: 203.0.113.3 e 203.0.113.4.

## Segurança aplicada

- **Entre setores:** ACLs nos núcleos bloqueiam o acesso entre setores, às câmeras e à gerência.
- **Visitantes:** só acessam internet, DNS e o site da DMZ.
- **Firewall:** de fora, só entram HTTP e HTTPS para o SRV-WEB e DNS para o SRV-DNS-EXT.
- **Portas de acesso:** DHCP snooping, PortFast com BPDU Guard e, nas portas com cabo de usuários, port security.
- **Trunks:** negociação automática desligada, VLAN nativa sem usuários e lista de VLANs permitidas.
- **Administração:** só por SSH versão 2, a partir da VLAN de TI.
- **Portas livres:** desligadas e na VLAN 998.
- **Registro:** hora e syslog centralizados no SRV-NTP-SYSLOG. As regras `deny` das ACLs têm `log`: cada bloqueio registrado mostra a ACL, a origem e o destino.

## Resultados

Medidos no Packet Tracer na configuração final.

| Verificação | Resultado |
|---|---|
| Dispositivos com IP por DHCP | 192 de 192, depois de renovar os que falharam na abertura (veja [Limitações](#limitações)) |
| Telefones registrados | 40 de 40 |
| NAT no ASA | 3 regras aplicadas |
| Links apagados | Nenhum |
| Queda do SW-CORE-01 ou do SW-CORE-02 | 12 de 12 testes e 40 telefones mantidos, sem intervenção |
| Bloqueios de ACL no servidor de syslog | Recebidos dos dois núcleos |

Testes por ping, repetidos em três situações: rede completa, SW-CORE-01 desligado e SW-CORE-01 religado. O resultado foi o mesmo nas três.

| Origem e destino | Esperado | Resultado |
|---|---|---|
| Financeiro → gateway | Permitido | Passou |
| Financeiro → RH | Bloqueado | Passou |
| Financeiro → servidor de arquivos | Permitido | Passou |
| Comercial → gerência | Bloqueado | Passou |
| TI → RH | Permitido | Passou |
| TI → câmeras | Permitido | Passou |
| TI → internet | Permitido | Passou |
| Diretoria → DMZ | Permitido | Passou |
| Câmera → Diretoria | Bloqueado | Passou |
| Câmera → NVR | Permitido | Passou |
| Visitante → servidor de arquivos | Bloqueado | Passou |
| Visitante → internet | Permitido | Passou |

Acesso ao site e administração:

| Teste | Esperado | Resultado |
|---|---|---|
| Internet → `http://203.0.113.3` | Abre | Passou |
| Financeiro → `http://www.empresa.local` | Abre | Passou |
| Comercial → `http://172.16.50.10` | Abre | Passou |
| TI → SSH em 13 equipamentos | Entra | 13 de 13 |
| Comercial → SSH no SW-ACC-01 | Bloqueado | Passou |
| Financeiro → SSH no R-EDGE | Bloqueado | Passou |
| Diretoria → SSH no R-VOZ | Bloqueado | Passou |

Os 13 equipamentos são os dois núcleos, os 8 switches de acesso, SW-SRV, R-EDGE e R-VOZ. FW-ASA, SW-DMZ e R-ISP não têm SSH configurado.

Telefonia: o ramal 6001 ligou para o 6002, que atendeu, e os dois ficaram conectados (`show ephone` no R-VOZ).

## O que continua funcionando em cada falha

Uma falha por vez, com os mesmos 12 testes durante a queda e depois da volta.

| Falha | Durante a falha | O que assume |
|---|---|---|
| SW-ACC-01 sem o cabo para o SW-CORE-01 | 12 de 12 | Cabo para o SW-CORE-02 |
| SW-SRV sem o cabo para o SW-CORE-02 | 12 de 12 | Cabo para o SW-CORE-01 |
| Um dos dois cabos entre os núcleos | 12 de 12 | O outro cabo do EtherChannel |
| Os dois cabos entre os núcleos | 12 de 12 | Caminhos pelos switches de acesso e pelo R-EDGE |
| R-EDGE sem o cabo para o SW-CORE-01 | 12 de 12 | OSPF pelo SW-CORE-02 |
| R-EDGE sem o cabo para o SW-CORE-02 | 12 de 12 | OSPF pelo SW-CORE-01 |
| SW-CORE-02 desligado | 12 de 12 | SW-CORE-01, ativo em todas as VLANs |
| **R-EDGE sem o cabo para o FW-ASA** | **9 de 12** | **Nada: internet e DMZ param; a rede interna continua** |

- Depois de cada volta, a rede passou de novo em 12 de 12.
- Os 40 telefones continuaram registrados em todas as falhas.
- Os testes durante a falha começaram cerca de 90 segundos simulados depois dela. O tempo de interrupção até a rede se reorganizar não foi medido.
- Entre os switches de acesso, só o cabo do SW-ACC-01 foi testado. Os outros têm a mesma ligação.
- As falhas foram testadas antes de o registro ser incluído nas ACLs. Depois dessa mudança, o arquivo foi salvo e aberto duas vezes do zero, com 12 de 12 nas duas, mas as quedas não foram repetidas.

A última linha mostra o próximo investimento: o caminho entre a borda e a internet ainda é único.

## Como usar

Abra o `.pkt` no Packet Tracer 9.2.0 ou mais recente. Para montar do zero, siga o [guia de montagem](docs/guia-de-montagem.md). As senhas nos arquivos são marcadores `TROCAR_SENHA_*`: substitua no laboratório e não publique as reais.

## Arquivos

| Caminho | Conteúdo |
|---|---|
| [rede-corporativa.pkt](rede-corporativa.pkt) | Rede pronta para o Packet Tracer |
| [configuracoes-completas.txt](configuracoes-completas.txt) | Todas as configurações em um só arquivo |
| [configs/](configs) | Configuração separada de cada equipamento |
| [docs/inventario.csv](docs/inventario.csv) | 250 dispositivos, com VLAN, switch, porta e IP |
| [docs/guia-de-montagem.md](docs/guia-de-montagem.md) | Passo a passo da montagem e dos testes |

## Problemas encontrados

| Sintoma | Causa | Solução |
|---|---|---|
| Muitos dispositivos sem IP | EtherChannel desalinhado entre os núcleos e spanning-tree instável | Agregação fixa e PVST |
| Loop com os links redundantes ligados | O simulador não bloqueava o caminho duplicado de links ativados em operação | Reiniciar os switches, um por vez, com os links já configurados |
| Um telefone e um PC do RH sem rede | O DHCP snooping derrubou a porta Fa0/3 do SW-ACC-03 sem excesso de pacotes | Mudança para a porta Fa0/23 |
| Servidor de syslog cheio e simulação lenta | Os dois núcleos bloqueavam os avisos ICMP um do outro, e cada bloqueio gerava outro aviso, sem parar | Regra nas ACLs que libera ICMP só entre os endereços dos núcleos. Só o registro dos bloqueios mostrou o problema: os pings passavam |

## Limitações

- **IP ao abrir o arquivo.** Todos os dispositivos pedem IP ao mesmo tempo, e parte dos pedidos falha no simulador. A quantidade muda a cada abertura: em duas medições, 86 e 112 dos 192 ficaram sem IP, a maioria com endereço `169.254.x.x`. Espere cerca de 3 minutos de simulação e renove o IP dos que for usar: em **Desktop > IP Configuration**, marque **Static** e depois **DHCP**. Na primeira medição, os 86 receberam IP depois de renovados em grupos.
- **SSH nos 2960.** O simulador ignora o `privilege 15` do usuário nesses switches. Depois do login, use `enable`.
- **Wi-Fi sem senha.** Os access points aceitam WPA2-PSK por script, mas o Packet Tracer 9.2 deu erro ao gravar a senha no perfil dos celulares, que ficaram sem conexão. Para usar WPA2-PSK, configure à mão nos 10 access points e nos 40 celulares, como mostra o [guia](docs/guia-de-montagem.md).
- **Syslog do firewall.** O ASA do Packet Tracer não tem o comando `logging`. Em um ASA real, ele enviaria os eventos ao mesmo servidor.
- **Syslog do SW-DMZ.** Não é enviado: exigiria liberar uma passagem da DMZ para a rede interna.
- **SIEM.** O laboratório centraliza os registros, mas não correlaciona eventos nem gera alertas. Um SIEM, como o Wazuh, ficaria fora do Packet Tracer.
- **Spanning-tree no Packet Tracer.** Com Rapid-PVST, os caminhos duplicados nem sempre eram bloqueados. A rede usa PVST, e os switches precisam ligar já com os links configurados. Ligar um uplink com `no shutdown` em plena operação pode criar um loop; reinicie os switches envolvidos.
- **Agregação fixa.** Os dois cabos entre os núcleos usam `channel-group 1 mode on`, porque o LACP desalinhava as portas no simulador.
- **VLAN 999.** Foi retirada do link entre SW-CORE-02 e SW-ACC-08, onde o simulador não a bloqueava. Nenhum usuário a utiliza.
- **Pontos únicos de falha.** SW-SRV, R-EDGE, R-VOZ, FW-ASA e o link de internet.
- **Câmeras.** São representadas por PCs com nome `CAM-xx`.
