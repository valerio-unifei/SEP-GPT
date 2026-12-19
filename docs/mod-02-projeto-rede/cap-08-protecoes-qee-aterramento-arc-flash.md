---
layout: default
title: "8. Coordenação de Proteções, QEE, Aterramento e Arc Flash"
parent: "Módulo II — Projeto de Rede, Estabilidade, Proteção e Segurança"
nav_order: 4
---

# Capítulo 8 — Coordenação de Proteções, QEE, Aterramento e *Arc Flash*

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo reúne os pilares de proteção e segurança elétrica: intervalo seletivo (**CTI**), funções **ANSI** (**87G/87T, 21, 50/51, 67, 78, 81**), impactos de **GD** (**cegueira de proteção**, **anti-ilhamento**, ***mass tripping***), **QEE** (**$\text{DHT}_V$**, **VTCDs**, ***flicker* $P_{st}, P_{lt}$**, **desequilíbrio**, **NBI/NSI**, **para-raios ZnO**), **aterramento** (resistividade, **GPR**, potenciais de **toque/passo**), **SPDA**, ***arc flash* (IEEE 1584)**, **NR-10** e **LOTO** — todos verificados por agentes com **bloqueio HITL obrigatório** antes de liberar ordens de ajuste ou APR/LOTO.

---

## 2. Fundamentação Teórica e Arquitetura Multi-Agente

### 2.1 Seletividade de Sobrecorrente (IEC 60255) e CTI

Para curvas de tempo inverso IEC, o tempo de atuação do relé 51 depende do múltiplo $M = I / I_{\text{pickup}}$ e do dial de tempo ($\text{TMS}$):

$$t(M) = \text{TMS} \cdot \frac{k}{M^\alpha - 1}$$

Para curva **Normal Inversa (NI)**: $k = 0{,}14$ e $\alpha = 0{,}02$. A seletividade entre relé primário e de retaguarda exige um intervalo de coordenação $\text{CTI} = t_{\text{retaguarda}} - t_{\text{primário}} \ge 0{,}25\text{–}0{,}40\text{ s}$ (cobrindo tempo de disjuntor, erro de TC e sobretempo do relé).

### 2.2 Qualidade de Energia (QEE) e Aterramento

A distorção harmônica total de tensão é dada por:

$$\text{DHT}_V\;(\%) = \frac{\sqrt{\sum_{h=2}^{H_{\max}} V_h^2}}{V_1} \times 100\%$$

No aterramento de subestações (IEEE Std 80 / ABNT NBR 15751), a elevação de potencial de terra ($\text{GPR} = I_g \cdot R_g$) deve ser comparada com as tensões de toque e passo toleráveis pelo corpo humano.

### 2.3 Segurança contra Arco Elétrico (*Arc Flash* — IEEE 1584), NR-10 e LOTO

A energia incidente ($E$, em $\text{cal/cm}^2$) define a categoria de vestimenta antichama (EPI) e a distância limite de aproximação segura (*Arc Flash Boundary*, onde $E = 1{,}2\text{ cal/cm}^2$). **Nenhuma** APR (*Análise Preliminar de Risco*) ou instrução **LOTO** (*Lockout/Tagout*) gerada por agente pode ir a campo sem validação formal e assinatura do engenheiro eletricista responsável (HITL estrito).

---

## 3. Diagrama em Blocos — Verificação de Seletividade e APR/LOTO com HITL

```mermaid
flowchart LR
    A["Estudo de Curto + Ajustes\nANSI 50/51/67/87/21"] --> B["Agente de Seletividade\nSkill: Curvas IEC 60255 / CTI"]
    A --> C["Agente QEE / Aterramento\nSkill: DHT_V, GPR, IEEE 1584"]
    B & C --> D["Agente de Segurança\nRascunho APR / LOTO / EPI"]
    D --> E{"Portão HITL Obrigatório\nEng. Eletricista (NR-10)"}
    E -->|Assinado| F["Ajustes em Campo /\nPermissão de Trabalho"]
```

![Coordenação Tempo-Corrente e CTI](../../assets/images/fig-04-seletividade-protecao-tcc.svg)

---

## 4. Exemplos Práticos e Numéricos Resolvidos

### Exemplo 8.1 (Aplicação Fundamental) — Coordenação de Relés 51 (Curva IEC Normal Inversa) e CTI

**Enunciado:** Em um alimentador radial, dois relés de sobrecorrente (primário $R_P$ e retaguarda $R_B$) operam com curva **IEC Normal Inversa** ($k = 0{,}14$, $\alpha = 0{,}02$). O relé primário já está ajustado com $\text{TMS}_P = 0{,}20$. Para a máxima corrente de falta comum aos dois relés ($I_{cc} = 3\,200\text{ A}$), ambos enxergam múltiplo $M = 8{,}0$ (mesmo $I_{\text{pickup}} = 400\text{ A}$). Deseja-se um $\text{CTI} = 0{,}30\text{ s}$. Calcule o tempo de atuação de $R_P$ e o $\text{TMS}_B$ mínimo do relé de retaguarda.

**Resolução passo a passo:**

1. **Cálculo do denominador comum para $M = 8{,}0$:**

$$M^\alpha - 1 = 8{,}0^{0{,}02} - 1 = 1{,}042466 - 1 = 0{,}042466$$

2. **Tempo de atuação do relé primário ($R_P$):**

$$t_P = 0{,}20 \times \frac{0{,}14}{0{,}042466} = 0{,}659\text{ s}$$

3. **Tempo alvo para o relé de retaguarda ($R_B$):**

$$t_B = t_P + \text{CTI} = 0{,}659 + 0{,}300 = 0{,}959\text{ s}$$

4. **Cálculo de $\text{TMS}_B$:**

$$\text{TMS}_B = t_B \times \frac{M^\alpha - 1}{0{,}14} = 0{,}959 \times \frac{0{,}042466}{0{,}14} = 0{,}291 \approx 0{,}30$$

**Interpretação:** com $\text{TMS}_B = 0{,}30$, o tempo real de $R_B$ sobe para $0{,}989\text{ s}$, garantindo um $\text{CTI}_{\text{real}} = 0{,}33\text{ s} \ge 0{,}30\text{ s}$. Em redes com GD significativa, o agente deve checar também o efeito de **cegueira de proteção** usando relés direcionais (67).

---

### Exemplo 8.2 (Aplicação Realista / Projeto) — Cálculo de $\text{DHT}_V$ e Elevação de Potencial de Terra (GPR)

**Enunciado:** (a) Uma medição de QEE em barra de $13{,}8\text{ kV}$ registra fundamental $V_1 = 7\,967\text{ V}$ (fase-neutro) e componentes harmônicas $V_5 = 318\text{ V}$, $V_7 = 239\text{ V}$ e $V_{11} = 112\text{ V}$. Calcule a $\text{DHT}_V$ (%) e verifique a conformidade frente a um limite referencial ilustrativo de $6{,}0\%$. (b) Uma malha de aterramento de subestação tem resistência $R_g = 0{,}45\;\Omega$ e recebe corrente de falta para terra $I_g = 5\,400\text{ A}$. Calcule o **GPR** e verifique se ele excede a tensão de toque tolerável de $V_{\text{toque},70} = 720\text{ V}$.

**Resolução passo a passo:**

1. **Cálculo da $\text{DHT}_V$:**

$$\sqrt{V_5^2 + V_7^2 + V_{11}^2} = \sqrt{318^2 + 239^2 + 112^2} = \sqrt{101\,124 + 57\,121 + 12\,544} = \sqrt{170\,789} = 413{,}27\text{ V}$$

$$\text{DHT}_V = \frac{413{,}27}{7\,967} \times 100\% = 5{,}19\%$$

Como $5{,}19\% < 6{,}0\%$, o ponto **atende** ao limite referencial adotado (mas aproxima-se da faixa de atenção devido às harmônicas 5ª e 7ª).

2. **Cálculo do GPR:**

$$\text{GPR} = I_g \cdot R_g = 5\,400 \times 0{,}45 = 2\,430\text{ V}$$

Como $\text{GPR} = 2\,430\text{ V} > 720\text{ V}$, a malha exige **verificação detalhada de potenciais internos de toque e passo** (com brita superficial, eq. de malha/passo IEEE 80) antes da energização.

---

### Aprofundamento Metodológico e Perspectiva Sênior

Na coordenação de proteções com alta penetração de GD e inversores, a filosofia clássica baseada apenas em magnitude de corrente falha porque inversores limitam a corrente de falta a $1{,}1$–$1{,}2\text{ pu}$. Em nível sênior, o engenheiro deve verificar simultaneamente: (i) seletividade em curvas de tempo inverso (**CTI**) entre primário e retaguarda, (ii) direcionalidade (ANSI 67) e sequência negativa, e (iii) imunidade a transitórios benignos (como *inrush* de energização de transformadores e manobras de bancos de capacitores), preservando o bloqueio **HITL** obrigatório para emissão de APR/LOTO.

### Atualização de Fronteira (Out–Dez 2026)

- **Avaliação orientada à proteção para detecção de faltas por ML (`arXiv:2611.17872v1`, 13 nov 2026):** discute métricas e testes realistas que distinguem faltas genuínas de energização de transformadores e transitórios de manobra, evitando falsas atuações inaceitáveis em relés.

### Laboratório Prático (Google Colab)

Trace as curvas tempo-corrente IEC 60255 NI e verifique $\text{CTI}$, $\text{DHT}_V$ e $\text{GPR}$ em [lab03_cap06_cap08_dlr_rocof_protecao.ipynb](../../colab/lab03_cap06_cap08_dlr_rocof_protecao.ipynb).

---

## 5. Boas Práticas, Limitações e Armadilhas

{: .warning }
> **Risco crítico de vida (NR-10 / Arc Flash):** jamais automatize a aprovação de documentos LOTO ou redução de categoria de EPI via LLM. Qualquer alteração em estudo de *arc flash* (IEEE 1584) exige recálculo determinístico e assinatura de profissional legalmente habilitado.

---

## 6. Exercícios Propostos

1. **(Conceitual)** Explique o fenômeno de **cegueira de proteção** provocado por geração distribuída (GD) conectada entre a subestação e o ponto de falta.
2. **(Cálculo)** Recalcule o Exemplo 8.1 usando a curva **IEC Muito Inversa** ($k = 13{,}5$, $\alpha = 1{,}0$) com $\text{TMS}_P = 0{,}15$, $M = 8{,}0$ e $\text{CTI} = 0{,}30\text{ s}$.
3. **(Multi-Agente)** Liste os campos obrigatórios de um contrato JSON para que o Agente de Segurança gere uma APR/LOTO rastreável após uma verificação de coordenação 50/51/67.
