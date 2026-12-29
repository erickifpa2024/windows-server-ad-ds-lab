# Configuração de Rede do Laboratório

## 1. Objetivo

Configurar a comunicação entre o Windows Server 2025,
executado em uma máquina virtual Hyper-V, e o computador
hospedeiro com Windows 11 Pro.

## 2. Ambiente utilizado

- Sistema servidor: Windows Server 2025 Standard Evaluation
- Nome do servidor: SRV-ADDS-01
- Virtualizador: Hyper-V
- Máquina virtual: WS2025-ADDS-LAB
- Comutador virtual: LAB-EXTERNO
- Adaptador físico: Intel Wi-Fi 6 AX201
- Roteador: TP-Link

## 3. Configuração IPv4

### Servidor SRV-ADDS-01

- Endereço IPv4: 192.168.1.124
- Máscara: 255.255.255.0
- Gateway: 192.168.1.1
- DNS inicial: 192.168.1.1
- Método de atribuição: DHCP

### Computador hospedeiro

- Endereço IPv4: 192.168.1.141
- Máscara: 255.255.255.0
- Gateway: 192.168.1.1

## 4. Reserva DHCP

Foi configurada uma reserva DHCP no roteador TP-Link,
associando o endereço IPv4 do servidor ao endereço MAC
da interface de rede virtual.

- Servidor: SRV-ADDS-01
- Endereço reservado: 192.168.1.124
- Endereço MAC: 00-15-5D-01-8D-00

O servidor permaneceu configurado para obter seu endereço
por DHCP, utilizando a reserva cadastrada no roteador.

## 5. Configuração do Firewall

Foram criadas regras específicas no Firewall do Windows
para permitir solicitações ICMPv4 entre o servidor e
o computador hospedeiro.

As regras foram limitadas aos endereços dos dois
equipamentos, sem desativar o Firewall.

## 6. Testes de conectividade

Foram realizados testes utilizando o comando ping.

### Teste 1 - Hospedeiro para servidor

Origem: 192.168.1.141
Destino: 192.168.1.124

Resultado: comunicação confirmada.
Pacotes enviados: 4.
Pacotes recebidos: 4.
Perda: 0%.

### Teste 2 - Servidor para hospedeiro

Origem: 192.168.1.124
Destino: 192.168.1.141

Resultado: comunicação confirmada.
Pacotes enviados: 4.
Pacotes recebidos: 4.
Perda: 0%.

## 7. Configuração regional

Fuso horário configurado no Windows Server:

E. South America Standard Time (UTC-03:00).

## 8. Resultado obtido

A máquina virtual conseguiu participar da rede física
por meio do comutador externo do Hyper-V.

A comunicação ICMPv4 entre o computador hospedeiro
e o Windows Server foi validada nos dois sentidos.

O ambiente está preparado para avançar para a
instalação e configuração das funções AD DS e DNS.

## 9. Evidências

### 9.1 - Ping do hospedeiro para o servidor

![Ping do hospedeiro para o servidor](../evidencias/testes-rede/01-ping-host-servidor.png)

### 9.2 - Reserva DHCP

![Reserva DHCP do servidor](../evidencias/testes-rede/02-reserva-dhcp.png)

### 9.3 - Ping do servidor para o hospedeiro

![Ping do servidor para o hospedeiro](../evidencias/testes-rede/03-ping-servidor-host.png)
