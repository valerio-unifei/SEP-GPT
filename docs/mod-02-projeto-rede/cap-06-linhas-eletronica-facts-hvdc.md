---
layout: default
title: "6. Projeto de Linhas de Transmissão, Eletrônica de Potência e Compensação"
parent: "Módulo II — Projeto de Rede, Estabilidade, Proteção e Segurança"
nav_order: 2
---

# Capítulo 6 — Projeto de Linhas de Transmissão, Eletrônica de Potência e Compensação

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo integra o projeto eletromecânico de linhas aéreas (**$R, L, C$**, **efeito pelicular**, **flecha/catenária**, **efeito corona**, **campos eletromagnéticos EMF**, **SLR vs. DLR**) à compensação controlada por eletrônica de potência (**semicondutores**, **PWM**, **conversores multiníveis**, **FACTS**: SVC, STATCOM, TCSC, UPFC, e **HVDC** LCC/VSC).

---

## 2. Fundamentação Teórica e Arquitetura Multi-Agente

### 2.1 Parâmetros de Linha, Flecha/Catenária e DLR

A impedância longitudinal e a susceptância transversal determinam o limite térmico e a potência natural (SIL):

$$Z_c = \sqrt{\frac{L}{C}}, \qquad \text{SIL} = \frac{V_{LL}^2}{Z_c}$$

Em alta frequência ou corrente alternada, o **efeito pelicular** concentra a corrente na superfície do condutor (profundidade $\delta = \sqrt{\rho / (\pi f \mu)}$), elevando $R_{ac} > R_{dc}$. Mecanicamente, em vãos nivelados de comprimento $L_v$, peso linear $w$ ($\text{N/m}$) e tração horizontal $H$ ($\text{N}$), a **flecha parabólica** aproximada é:

$$f \approx \frac{w\,L_v^2}{8H}$$

Enquanto o **SLR** (*Static Line Rating*) fixa a ampacidade conservadora (ex.: $40^\circ\text{C}$, vento $0{,}6\text{ m/s}$), o **DLR** (*Dynamic Line Rating*) atualiza a capacidade térmica em tempo real pelo balanço térmico IEEE 738 ($q_c + q_r = q_s + I^2 R(T_c)$), liberando frequentemente $15\%$–$35\%$ de capacidade adicional sob vento favorável.

### 2.2 Eletrônica de Potência, FACTS e HVDC

Inversores de fonte de tensão (VSC) modulados por **PWM** ou **MMC** (*Modular Multilevel Converter*) possibilitam dispositivos **FACTS**:
- **SVC / STATCOM** (*shunt*): controle rápido de tensão/reativos.
- **TCSC** (série): compensação reativa série e amortecimento de oscilações.
- **UPFC** (série + *shunt*): controle independente de $P$, $Q$ e $V$.

Em longas distâncias ou interligações assíncronas, elos **HVDC** superam o custo e as perdas CA: **LCC** (tiristores, requer rede CA forte) vs. **VSC** (IGBTs/MMC, controle independente de $P/Q$ e capacidade de *black start*).

### 2.3 Co-Otimização Multi-Agente

Um **Agente de Corredores e DLR** cruza dados meteorológicos GIS com sensores de flecha/temperatura, enquanto um **Agente FACTS/HVDC** invoca simulações de fluxo ótimo para alocar compensação onde a sensibilidade $\partial V/\partial Q$ ou $\partial \text{perda}/\partial X$ é máxima.

---

## 3. Diagrama em Blocos — Co-Otimização de Corredores e FACTS/HVDC

```mermaid
flowchart LR
    A["Meteorologia + Topografia\n(Vento, T_amb, Sol, Vãos)"] --> B["Agente DLR / Mecânico\nSkill: IEEE 738 + Catenária"]
    B -->|Ampacidade I_max(t)\ne flecha f(t)| C["Orquestrador de Corredor\nCo-otimização CA/HVDC"]
    D["Agente FACTS / HVDC\n(STATCOM, TCSC, VSC)"] <-->|Sensibilidade dV/dQ\ne alívio de perda| C
    C --> E{"Portão HITL\nEngenharia de Transmissão"}
    E -->|Aprovado| F["Especificação de Linha\ne Compensação"]
```

---

## 4. Exemplos Práticos e Numéricos Resolvidos

### Exemplo 6.1 (Aplicação Fundamental) — Potência Natural (SIL) e Flecha Parabólica de Linha de $500\text{ kV}$

**Enunciado:** Uma linha de transmissão trifásica de $500\text{ kV}$ possui indutância $L = 0{,}88\text{ mH/km}$ e capacitância $C = 13{,}0\text{ nF/km}$. Um vão típico nivelado tem comprimento $L_v = 400\text{ m}$, peso linear do feixe de condutores $w = 48\text{ N/m}$ e tração horizontal $H = 120\,000\text{ N}$. Calcule: (a) a impedância característica $Z_c$, (b) o $\text{SIL}$ e (c) a flecha aproximada $f$ no meio do vão.

**Resolução passo a passo:**

1. **Impedância característica ($Z_c$):**

$$Z_c = \sqrt{\frac{0{,}88\times 10^{-3}}{13{,}0\times 10^{-9}}} = \sqrt{67\,692{,}3} = 260{,}18\;\Omega$$

2. **Potência Natural (SIL):**

$$\text{SIL} = \frac{(500\text{ kV})^2}{260{,}18\;\Omega} = \frac{250\,000}{260{,}18} = 960{,}87\text{ MW}$$

3. **Flecha parabólica aproximada:**

$$f = \frac{48 \times 400^2}{8 \times 120\,000} = \frac{7\,680\,000}{960\,000} = 8{,}00\text{ m}$$

**Interpretação:** operando próximo de $961\text{ MW}$, a linha praticamente se autocompensa em reativos ($Q_{\text{ger}} \approx Q_{\text{abs}}$). A flecha de $8{,}0\text{ m}$ deve ser somada à folga elétrica de segurança sobre o solo/estruturas na temperatura máxima de projeto.

---

### Exemplo 6.2 (Aplicação Realista / Projeto) — Ganho de Ampacidade: SLR vs. DLR Simplificado

**Enunciado:** Um condutor de linha aérea tem resistência linear $R(75^\circ\text{C}) = 0{,}090\;\Omega/\text{km}$ em regime permanente. Sob condição estática conservadora (SLR, vento quase nulo), a capacidade total de dissipação térmica líquida ($q_c + q_r - q_s$) é $P_{\text{dissip, SLR}} = 58{,}0\text{ W/m}$. Durante a passagem de uma frente fria com vento perpendicular de $2{,}5\text{ m/s}$ (DLR), a dissipação líquida disponível sobe para $P_{\text{dissip, DLR}} = 94{,}5\text{ W/m}$. Calcule as correntes admissíveis $I_{\text{SLR}}$ e $I_{\text{DLR}}$, e o ganho percentual de capacidade de transporte de potência (em tensão constante).

**Resolução passo a passo:**

Convertendo a resistência para $\Omega/\text{m}$: $R = 0{,}090\times 10^{-3} = 9{,}0\times 10^{-5}\;\Omega/\text{m}$.

1. **Corrente máxima SLR:**

$$I_{\text{SLR}} = \sqrt{\frac{58{,}0}{9{,}0\times 10^{-5}}} = \sqrt{644\,444} = 802{,}8\text{ A}$$

2. **Corrente máxima DLR:**

$$I_{\text{DLR}} = \sqrt{\frac{94{,}5}{9{,}0\times 10^{-5}}} = \sqrt{1\,050\,000} = 1\,024{,}7\text{ A}$$

3. **Ganho percentual de capacidade:**

$$\text{Ganho} = \left(\frac{1\,024{,}7 - 802{,}8}{802{,}8}\right) \times 100\% = +27{,}6\%$$

**Interpretação:** apenas o resfriamento convectivo real medido pelo DLR destrava $+27{,}6\%$ de ampacidade sem construir um único quilômetro de linha nova, desde que o agente verifique também que os equipamentos de subestação (TCs, chaves seccionadoras, bobinas de bloqueio) suportam $1\,025\text{ A}$.

---

![Perfil Parabólico do Vão e DLR vs SLR](../../assets/images/fig-12-flecha-dlr-slr.svg)

### Aprofundamento Metodológico e Perspectiva Sênior

No projeto de corredores híbridos CA/CC e aplicação de FACTS/HVDC, não basta calcular o balanço térmico IEEE 738 pontual para **DLR**: é essencial tratar a incerteza espacial do vento ao longo da linha (identificando o *vão crítico* — menor velocidade de vento e menor folga ao solo). Já em sistemas com múltiplos conversores CC/CA, a formulação de fluxo de potência deve resolver os modos *droop*, perdas internas e zonas mortas de maneira **unificada**, evitando laços externos instáveis.

### Atualização de Fronteira (Out–Dez 2026)

- **Fluxo de potência unificado para redes híbridas CA/CC (`arXiv:2610.25052v1`, 18 out 2026):** introduz uma formulação Newton-Raphson unificada com variáveis aumentadas para conversores *droop*, zonas mortas, limites de saída e perdas em estações HVDC/microrredes híbridas sem necessidade de laços sequenciais externos. *(Referência ligeiramente anterior à janela de 2 meses, mantida pela relevância direta para o capítulo.)*

### Laboratório Prático (Google Colab)

Rode os cálculos de SIL, flecha parabólica e ganho percentual DLR vs. SLR em [lab03_cap06_cap08_dlr_rocof_protecao.ipynb](../../colab/lab03_cap06_cap08_dlr_rocof_protecao.ipynb).

---

## 5. Boas Práticas, Limitações e Armadilhas

{: .warning }
> **Gargalo oculto no DLR:** aumentar o limite térmico da linha não garante aumento da capacidade de transmissão se a restrição limitante for **estabilidade de tensão**, **estabilidade angular** ou **limite de TC/disjuntor** nas pontas.

---

## 6. Exercícios Propostos

1. **(Conceitual)** Compare elos HVDC LCC e VSC em termos de necessidade de potência de curto-circuito (SCR), reversão de fluxo de potência e suporte a *black start*.
2. **(Cálculo)** Uma linha de $230\text{ kV}$ tem $L = 1{,}05\text{ mH/km}$ e $C = 11{,}0\text{ nF/km}$. Determine $Z_c$ e o $\text{SIL}$, comparando com o resultado do Exemplo 6.1.
3. **(Multi-Agente)** Descreva como um Agente de DLR deve degradar automaticamente o limite de corrente para o valor SLR caso um sensor anemométrico na torre apresente perda de comunicação ou valor fora da faixa física.
