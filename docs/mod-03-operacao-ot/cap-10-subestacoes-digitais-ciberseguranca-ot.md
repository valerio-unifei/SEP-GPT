---
layout: default
title: "10. Subestações Digitais, Interoperabilidade e Cibersegurança OT"
parent: "Módulo III — Operação em Tempo Real, OT e Telecomunicações"
nav_order: 2
---

# Capítulo 10 — Subestações Digitais, Interoperabilidade e Cibersegurança OT

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo detalha a camada de comunicação e segurança das subestações digitais: **IEC 61850** (**MMS**, **GOOSE**, **SV — *Sampled Values***), **DNP3**, **IEC 60870-5-104**, **IEEE C37.118** (sincrofasores/PMU), sincronismo **PTP (IEEE 1588)** e cibersegurança **IEC 62351**, integrados a agentes de integridade de configuração (arquivos SCL/SCD/CID), correlação de latência e resposta coordenada a anomalias OT.

---

## 2. Fundamentação Teórica e Arquitetura Multi-Agente

### 2.1 Protocolos de Subestação e Requisitos Temporais

| Protocolo | Camada / Uso Típico | Requisito de Latência |
| :--- | :--- | :--- |
| **IEC 61850 GOOSE** | Disparo, intertravamento entre IEDs (Camada 2 Multicast) | $\le 3\text{ ms}$ (Tipo 1A — *trip*) |
| **IEC 61850 SV** | Fluxo contínuo de amostras de TC/TP digitais (*Merging Unit*) | $80\text{ amostras/ciclo}$ ($4\,800\text{ Hz}$ em $60\text{ Hz}$) |
| **IEC 61850 MMS** | Supervisão, leitura de estados e relatórios (TCP/IP) | $100\text{ ms}$–$1\text{ s}$ |
| **DNP3 / IEC 104** | Telecontrole entre subestação e SCADA central | $1$–$4\text{ s}$ |
| **IEEE C37.118** | Sincrofasores de PMUs para WAMS/monitoramento angular | $30$–$60\text{ quadros/s}$ |

### 2.2 Sincronismo Temporal PTP e Cibersegurança IEC 62351

O sincronismo **PTP (IEEE 1588)** com perfil *Power Utility* busca erro temporal $|\Delta t| < 1\;\mu\text{s}$. Em $60\text{ Hz}$, um erro de tempo $\Delta t$ produz um erro angular de fase diretamente proporcional:

$$\Delta \theta = 360^\circ \cdot f_0 \cdot \Delta t$$

A norma **IEC 62351** adiciona segurança aos protocolos acima via TLS/autenticação mútua (MMS, IEC 104, DNP3) e assinatura HMAC/MAC leve (GOOSE/SV) para mitigar *spoofing*, *replay* e adulteração de pacotes sem violar o orçamento de $3\text{ ms}$.

---

## 3. Diagrama em Blocos — Auditoria SCL, PTP e Anomalias OT

```mermaid
flowchart LR
    A["Arquivos SCL (SCD/CID)\n+ Logs Switch/PTP"] -->|Espelhamento OT| B["Agente Integridade SCL\nValida hash, VLAN, APPID"]
    C["Tráfego GOOSE/SV/MMS\n(TAP / SPAN read-only)"] --> D["Agente Anomalia OT\nLatência, stNum/sqNum, MAC"]
    B & D --> E["Agente Coordenador SecOT\nCorrelação IEC 62351"]
    E --> F{"Portão HITL\nEng. Automação / Ciberseg."}
```

---

## 4. Exemplos Práticos e Numéricos Resolvidos

### Exemplo 10.1 (Aplicação Fundamental) — Erro Angular em PMU/SV por Perda de Sincronismo PTP

**Enunciado:** Em uma rede de $60\text{ Hz}$, calcule o erro de ângulo de fase ($\Delta\theta$) induzido em uma medição fasorial (C37.118 ou SV) para dois cenários de desvio de relógio PTP: (a) operação normal dentro do perfil *Power Utility* ($\Delta t = 1\;\mu\text{s}$) e (b) perda temporária de *Grandmaster* GPS causando *drift* de $\Delta t = 50\;\mu\text{s}$. Compare com o limite de $1\%$ de erro vetorial total (TVE), que corresponde a aproximadamente $0{,}573^\circ$.

**Resolução passo a passo:**

1. **Cenário (a) — $\Delta t = 1\;\mu\text{s}$ ($10^{-6}\text{ s}$):**

$$\Delta\theta_a = 360^\circ \times 60 \times 1\times 10^{-6} = 0{,}0216^\circ \ll 0{,}573^\circ$$

2. **Cenário (b) — $\Delta t = 50\;\mu\text{s}$ ($50\times 10^{-6}\text{ s}$):**

$$\Delta\theta_b = 360^\circ \times 60 \times 50\times 10^{-6} = 1{,}080^\circ > 0{,}573^\circ$$

**Interpretação:** um desvio aparentemente minúsculo de $50\;\mu\text{s}$ gera $1{,}08^\circ$ de erro de fase — o suficiente para degradar funções diferenciais de linha (87L) ou gerar alarmes falsos de oscilação angular em PMUs.

---

### Exemplo 10.2 (Aplicação Realista / Projeto) — Largura de Banda de *Sampled Values* (SV) em Barramento de Processo

**Enunciado:** Uma subestação digital instala $N_{\text{MU}} = 12$ *Merging Units* (IEC 61850-9-2LE) transmitindo continuamente a $f_s = 4\,800$ quadros/s ($80$ amostras/ciclo em $60\text{ Hz}$). Cada quadro Ethernet SV possui tamanho total médio de $L_{\text{frame}} = 128\text{ bytes}$ (incluindo cabeçalhos e *tag* VLAN). Calcule a taxa de bits gerada por cada *Merging Unit* e o tráfego agregado total nas portas *trunk* de $1\text{ Gbps}$ do *switch* de processo (em $\text{Mbps}$ e $\%$ de ocupação).

**Resolução passo a passo:**

1. **Taxa por *Merging Unit* (em $\text{bits/s}$):**

$$R_{\text{MU}} = 4\,800 \times 128 \times 8 = 4\,915\,200\text{ bps} \approx 4{,}92\text{ Mbps}$$

2. **Tráfego agregado para $12$ *Merging Units*:**

$$R_{\text{tot}} = 12 \times 4{,}9152 = 58{,}98\text{ Mbps}$$

3. **Ocupação de um enlace de $1\text{ Gbps}$ ($1\,000\text{ Mbps}$):**

$$\text{Ocupação} = \frac{58{,}98}{1\,000} \times 100\% = 5{,}90\%$$

**Interpretação:** mesmo com 12 *Merging Units* simultâneas, o enlace de $1\text{ Gbps}$ opera com folga superior a $94\%$; contudo, sem VLANs e filtragem multicast (GMRP/static MAC), todo esse tráfego seria replicado desnecessariamente para cada porta de IED.

---

![Sensibilidade Fasorial ao Erro PTP](../../assets/images/fig-14-ptp-erro-angular.svg)

### Aprofundamento Metodológico e Perspectiva Sênior

Na transição de fiação convencional para barramento de processo IEC 61850 (GOOSE/SV), a **latência determinística** e a **integridade criptográfica** tornam-se requisitos acoplados de proteção. Avaliar agentes de detecção de intrusão OT exige ir além de tráfego sintético simplificado: é necessário testar *attacks* que respeitem a semântica do protocolo (manipulação sutil de `stNum`/`sqNum`, atrasos seletivos em PTP e *replay* de quadros SV dentro da faixa física plausível).

### Atualização de Fronteira (Out–Dez 2026)

- **Benchmark realista de cibersegurança em subestações IEC 61850 (`arXiv:2612.12073`, 07 dez 2026):** apresenta um conjunto de dados de referência (*benchmark*) voltado à avaliação realista de mecanismos de proteção orientados a dados em ambientes digitais IEC 61850, ideal para validar agentes SecOT em laboratório antes da DMZ.

### Laboratório Prático (Google Colab)

Calcule a sensibilidade angular de PMU/SV ao desvio PTP no notebook [lab04_cap09_cap13_wls_alarm_flood_comtrade.ipynb](../../colab/lab04_cap09_cap13_wls_alarm_flood_comtrade.ipynb).

---

## 5. Boas Práticas, Limitações e Armadilhas

{: .warning }
> **Detecção de *replay* GOOSE:** em operação normal, `stNum` permanece constante enquanto `sqNum` incrementa. Um salto regressivo em `stNum` ou alteração súbita de `sqNum` sem mudança de estado pode indicar ataque *spoofing/replay* ou reinício indevido de IED.

---

## 6. Exercícios Propostos

1. **(Conceitual)** Por que mensagens GOOSE utilizam retransmissão com intervalo exponencial crescente (*heartbeat*) em vez de TCP com confirmação (ACK)?
2. **(Cálculo)** No Exemplo 10.2, se uma aplicação de qualidade de energia elevar a amostragem para $256$ amostras/ciclo ($15\,360$ quadros/s em $60\text{ Hz}$) com $L_{\text{frame}} = 150\text{ bytes}$, qual será o tráfego agregado para $12$ *Merging Units*?
3. **(Multi-Agente)** Especifique uma regra de auditoria para um Agente de Integridade SCL comparar o arquivo `SCD` aprovado com o `CID` efetivamente carregado em um IED de proteção.
