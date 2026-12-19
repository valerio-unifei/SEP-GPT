---
layout: default
title: "12. Orquestração de Black Start, Microgrids, VPP e FLISR"
parent: "Módulo IV — Gerenciamento de Alarmes, Eventos e Diagnóstico"
nav_order: 2
---

# Capítulo 12 — Orquestração de *Black Start*, Microgrids, VPP e FLISR

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo modela a recomposição pós-falta e o isolamento controlado frente a contingências simples (**$N-1$**) e eventos de alto impacto e baixa probabilidade (**HILP**): **curva trapezoide**, ***hardening***, ***black start***, ***microgrids* com BESS**, **VPPs (*Virtual Power Plants*)** e **FLISR (*Fault Location, Isolation, and Service Restoration*)**.

---

## 2. Fundamentação Teórica e Arquitetura Multi-Agente

### 2.1 Sequenciamento de Restauração e *Black Start*

Após um blecaute parcial ou total, o sequenciamento de restauração deve energizar caminhos a partir de unidades com capacidade de autorrestabelecimento (*black start*), controlando **sobretensão por efeito Ferranti**, **corrente de *inrush*** em transformadores e **subfrequência** em cada bloco de carga retomado ($\Delta P_{\text{bloco}}$ limitado pela reserva girante e constante de inércia local).

### 2.2 FLISR e *Microgrids*/VPP Ilhadas

O esquema **FLISR** detecta a seção em falta, abre as chaves adjacentes para isolamento e fecha chaves normalmente abertas (NA) de alimentadores vizinhos para restaurar trechos sadios. Em *microgrids* e VPPs com BESS *grid-forming*, a autonomia ilhada ($t_{\text{aut}}$) depende da energia útil do armazenamento ($E_{\text{BESS}} \cdot \text{DoD} \cdot \eta_{\text{inv}}$), da geração FV local e da carga crítica ($P_{\text{crit}}$):

$$t_{\text{aut}} = \frac{E_{\text{BESS}}\cdot (\text{SoC}_0 - \text{SoC}_{\min})\cdot \eta_{\text{inv}}}{P_{\text{crit}} - P_{\text{GD, firm}}}$$

### 2.3 Orquestração Multi-Agente sob Aprovação do Operador

O **Agente FLISR/Restauração** gera a sequência de manobras (lista ordenada de chaves) e submete cada passo a uma verificação determinística de fluxo de potência e proteção (`pandapower`/`OpenDSS`), exibindo o plano completo em **portão HITL** antes da execução.

---

## 3. Diagrama em Blocos — Restauração Coordenada e FLISR

```mermaid
flowchart LR
    A["Evento HILP / Falta\n(Alarme-raiz isolado)"] --> B["Agente FLISR / Topologia\nLocaliza trecho em falta"]
    B --> C["Agente Microgrid / VPP\nSkill: Autonomia BESS / SoC"]
    C --> D["Agente Sequenciador\nValida fluxo / tensão / freq."]
    D --> E{"Portão HITL\nOperador de Despacho"}
    E -->|Autorizado| F["Execução Escalonada\nManobras + Despacho BESS"]
```

---

## 4. Exemplos Práticos e Numéricos Resolvidos

### Exemplo 12.1 (Aplicação Fundamental) — Autonomia de *Microgrid* Ilhada com BESS e Cargas Críticas

**Enunciado:** Uma *microgrid* hospitalar entra em modo ilhado após falta na rede principal. O sistema BESS possui capacidade nominal $E_{\text{nom}} = 4{,}0\text{ MWh}$, $\text{SoC}_0 = 85\%$, limite inferior $\text{SoC}_{\min} = 15\%$ e eficiência do inversor $\eta_{\text{inv}} = 0{,}92$. A carga crítica total é $P_{\text{crit}} = 950\text{ kW}$ e a geração solar local firme estimada durante o período é $P_{\text{GD}} = 250\text{ kW}$. Determine a energia líquida disponível e a autonomia estimada em horas.

**Resolução passo a passo:**

1. **Energia útil disponível na bateria:**

$$E_{\text{util}} = 4\,000\text{ kWh} \times (0{,}85 - 0{,}15) \times 0{,}92 = 4\,000 \times 0{,}70 \times 0{,}92 = 2\,576\text{ kWh}$$

2. **Demanda líquida suprida pelo BESS:**

$$P_{\text{líq}} = 950 - 250 = 700\text{ kW}$$

3. **Autonomia estimada:**

$$t_{\text{aut}} = \frac{2\,576\text{ kWh}}{700\text{ kW}} = 3{,}68\text{ h} \approx 3\text{ h } 41\text{ min}$$

**Interpretação:** se o reparo da rede estiver previsto para $5\text{ h}$, o agente da *microgrid* deve recomendar imediatamente *load shedding* seletivo de cargas não vitais (ex.: reduzir $P_{\text{crit}}$ em $250\text{ kW}$) ou acionar o gerador diesel de contingência antes que o $\text{SoC}$ atinja $15\%$.

---

### Exemplo 12.2 (Aplicação Realista / Projeto) — Verificação de Transferência FLISR entre Alimentadores

**Enunciado:** Após falta no trecho central de um alimentador (AL-1), um esquema FLISR precisa transferir um bloco sadio de $S_{\text{bloco}} = 2{,}8\text{ MVA}$ para o alimentador vizinho (AL-2), cuja capacidade nominal é $S_{\max} = 10{,}0\text{ MVA}$ e que atualmente opera com carga $S_2 = 6{,}4\text{ MVA}$. Considere ainda que, após a manobra, a queda de tensão percentual adicional na ponta de AL-2 é aproximada por $\Delta V\% = 1{,}45\%$, partindo de $V_{\text{pré}} = 0{,}975\text{ pu}$. Verifique se a transferência viola limites térmicos ou de tensão ($V_{\min} = 0{,}93\text{ pu}$).

**Resolução passo a passo:**

1. **Verificação térmica em AL-2:**

$$S_{\text{final}} = 6{,}4 + 2{,}8 = 9{,}2\text{ MVA} \le 10{,}0\text{ MVA}\; (92{,}0\% \text{ de carregamento — OK})$$

2. **Verificação de tensão na ponta de AL-2:**

$$V_{\text{final}} = 0{,}975 - 0{,}0145 = 0{,}9605\text{ pu} \ge 0{,}93\text{ pu}\; (\text{OK})$$

**Interpretação:** a transferência é segura tanto termicamente quanto em perfil de tensão. Em um sistema real, o agente ainda confirmaria a existência de margem nos ajustes de sobrecorrente (51) de AL-2 para evitar *trip* por carga fria (*cold load pickup*).

---

![Descarga de BESS em Microgrid Ilhada](../../assets/images/fig-16-microgrid-bess-soc.svg)

### Aprofundamento Metodológico e Perspectiva Sênior

A recomposição segura (*black start* e FLISR) combina três domínios distintos: **topologia** (identificar caminhos energizáveis e blocos isolados), **regime permanente** (perfil de tensão, efeito Ferranti e carregamento térmico) e **dinâmica rápida** (reserva girante/BESS e *cold load pickup*). Em arquiteturas multi-agente, o sequenciador nunca deve pular a verificação de carga fria ou a confirmação de sincronismo entre ilhas (*check-sync* ANSI 25) antes de propor o fechamento de chaves ao operador.

### Atualização de Fronteira (Out–Dez 2026)

- **Controle $\mathcal{H}_\infty$ *Grid-Forming* em microrredes CC (`arXiv:2611.26827`, 19 nov 2026):** aprimora a estabilidade de barramentos CC ilhados com elevada fração de cargas eletrônicas e armazenamento.
- **UPS de *data centers* como suporte *Grid-Forming* (`arXiv:2611.18428v2`, 23 nov 2026):** evidencia o potencial de integrar *data centers* de IA às estratégias de restauração e suporte de microrredes críticas.

### Laboratório Prático (Google Colab)

Os scripts de apoio e verificação energética estão organizados em [colab/](../../colab/).

---

## 5. Boas Práticas, Limitações e Armadilhas

{: .important }
> **Cold Load Pickup:** após longas interrupções ($>1\text{ h}$), cargas termostáticas e motores perdem diversidade e podem exigir $1{,}5$ a $2{,}5\times$ a corrente nominal nos primeiros minutos. Inclua fator de *inrush*/pickup antes de fechar chaves FLISR.

---

## 6. Exercícios Propostos

1. **(Conceitual)** Explique o que é o efeito Ferranti durante a energização a vazio de uma linha longa de *black start* e como ele é mitigado.
2. **(Cálculo)** No Exemplo 12.1, se o reparo da rede durar $5{,}0\text{ h}$ sem gerador diesel, qual deve ser a redução mínima em $P_{\text{crit}}$ (em $\text{kW}$) para garantir autonomia até o retorno?
3. **(Multi-Agente)** Especifique uma lista de pré-condições de segurança que o Agente Sequenciador deve checar antes de submeter uma manobra FLISR ao operador.
