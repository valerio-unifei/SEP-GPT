---
layout: default
title: "15. Perdas Técnicas, Não Técnicas e Auditoria de Balanços"
parent: "Módulo V — Manutenção, Confiabilidade, Perdas e Resiliência Contínua"
nav_order: 2
---

# Capítulo 15 — Perdas Técnicas, Não Técnicas e Auditoria de Balanços

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo modela a reconciliação energética de redes de distribuição: **balanço energético**, **perdas técnicas Joule ($I^2R$)**, **fator de perdas de Buller-Woodrow**, **perdas não técnicas (PNT)**, **medição inteligente (AMI)** e analítica multi-agente para triagem de anomalias de medição e despacho de inspeções em campo com **controle rigoroso de falsos positivos**.

---

## 2. Fundamentação Teórica e Arquitetura Multi-Agente

### 2.1 Balanço Energético e Fator de Perdas (Buller-Woodrow)

Para um alimentador ou transformador durante um período $T$:

$$E_{\text{injetada}} = E_{\text{faturada}} + E_{\text{PT}} + E_{\text{PNT}}$$

As **perdas técnicas** ($E_{\text{PT}}$) decorrem do efeito Joule nos condutores e perdas no ferro/cobre de transformadores. Como raramente se conhece toda a curva instantânea de corrente em alimentadores legados, estima-se o **fator de perdas** ($F_p$) a partir do **fator de carga** ($F_c = P_{\text{méd}} / P_{\text{máx}}$) pela fórmula empírica de **Buller-Woodrow**:

$$F_p = 0{,}15\,F_c + 0{,}85\,F_c^2$$

*(ou, em variantes regionais, $k F_c + (1-k) F_c^2$).* Então $E_{\text{PT}} = P_{\text{perda, pico}} \cdot F_p \cdot T$.

### 2.2 Triagem de PNT, Precisão e Controle de Falsos Positivos

Inspeções em campo têm custo elevado e impacto jurídico/reputacional. Por isso, o **Agente de Auditoria AMI** monitora precisão (*Precision* $= TP / (TP + FP)$) e exige aprovação humana (HITL) antes de emitir ordens de inspeção, combinando anomalias de consumo, quedas bruscas em relação a vizinhos (*peer comparison*) e desequilíbrios de fase no balanço por transformador de distribuição.

---

## 3. Diagrama em Blocos — Reconciliação de Balanços e Inspeções

```mermaid
flowchart LR
    A["Medição Subestação / AMI\n(E_injetada, E_faturada)"] --> B["Agente Balanço\nSkill: Joule + Buller-Woodrow"]
    B -->|E_PNT residual por\nalimentador/trafo| C["Agente Analítica AMI\nDetecção de Anomalias"]
    C -->|Lista ranqueada c/\ncontrole de FP| D{"Portão HITL\nEquipe de Perdas"}
    D -->|Inspeção confirmada| E["Ordem de Campo /\nRetorno p/ Retreino"]
```

---

## 4. Exemplos Práticos e Numéricos Resolvidos

### Exemplo 15.1 (Aplicação Fundamental) — Fator de Perdas de Buller-Woodrow e Balanço de Alimentador

**Enunciado:** Um alimentador de média tensão injeta $E_{\text{inj}} = 1\,200\,000\text{ kWh}$ em um mês de $T = 720\text{ h}$, com energia faturada $E_{\text{fat}} = 1\,020\,000\text{ kWh}$. Sabe-se que o fator de carga mensal é $F_c = 0{,}60$ e que as perdas Joule no pico de carga somam $P_{\text{perda, pico}} = 180\text{ kW}$. Calcule: (a) o fator de perdas $F_p$ (Buller-Woodrow), (b) as perdas técnicas $E_{\text{PT}}$ e (c) as perdas não técnicas residuais $E_{\text{PNT}}$ (em $\text{kWh}$ e $\%$ sobre $E_{\text{inj}}$).

**Resolução passo a passo:**

1. **Fator de perdas (Buller-Woodrow):**

$$F_p = 0{,}15(0{,}60) + 0{,}85(0{,}60)^2 = 0{,}090 + 0{,}306 = 0{,}396$$

2. **Perdas técnicas no mês:**

$$E_{\text{PT}} = 180\text{ kW} \times 0{,}396 \times 720\text{ h} = 51\,321{,}6\text{ kWh}\; (4{,}28\% \text{ de } E_{\text{inj}})$$

3. **Perdas totais e perdas não técnicas (PNT):**

$$E_{\text{perdas, tot}} = 1\,200\,000 - 1\,020\,000 = 180\,000\text{ kWh}\; (15{,}00\%)$$

$$E_{\text{PNT}} = 180\,000 - 51\,321{,}6 = 128\,678{,}4\text{ kWh}\; (10{,}72\% \text{ de } E_{\text{inj}})$$

**Interpretação:** mais de $71\%$ das perdas desse alimentador correspondem a **PNT** ($128{,}7\text{ MWh/mês}$), justificando foco imediato de telemetria AMI e auditoria de medição.

---

### Exemplo 15.2 (Aplicação Realista / Projeto) — Retorno Financeiro de Inspeções vs. Falsos Positivos

**Enunciado:** Um Agente de Perdas recomenda $N = 100$ inspeções de campo em um bairro crítico, cada uma com custo unitário $C_{\text{insp}} = \text{R\$ } 350$. Em histórico calibrado, o modelo tem precisão $P = 0{,}45$ ($45\%$ de acertos reais, $TP = 45$; $FP = 55$). Cada irregularidade confirmada recupera em média $E_{\text{rec}} = 4\,200\text{ kWh}$ ao longo do ciclo de cobrança, valorados à tarifa média líquida de $0{,}55\text{ R\$/kWh}$. Calcule o custo total das inspeções, a receita recuperada e o **saldo líquido** (lucro operacional). Determine também a precisão mínima de equilíbrio (*break-even*).

**Resolução passo a passo:**

1. **Custo total das inspeções:** $C_{\text{tot}} = 100 \times 350 = \text{R\$ } 35\,000$.
2. **Receita recuperada por irregularidade ($TP$):** $4\,200 \times 0{,}55 = \text{R\$ } 2\,310$.
3. **Receita total recuperada ($45$ acertos):** $R_{\text{tot}} = 45 \times 2\,310 = \text{R\$ } 103\,950$.
4. **Saldo líquido:** $103\,950 - 35\,000 = +\text{R\$ } 68\,950$.
5. **Precisão mínima de equilíbrio ($P_{\min}$):**

$$P_{\min} = \frac{C_{\text{insp}}}{R_{\text{por TP}}} = \frac{350}{2\,310} = 0{,}1515 \approx 15{,}2\%$$

**Interpretação:** com precisão de $45\%$ (quase $3\times$ o *break-even* de $15{,}2\%$), a operação gera retorno sólido. Se a precisão cair abaixo de $15{,}2\%$, o agente deve suspender o despacho automático de equipes e recalibrar suas *features* AMI.

---

![Relação Buller-Woodrow entre Fc e Fp](../../assets/images/fig-18-buller-woodrow.svg)

### Aprofundamento Metodológico e Perspectiva Sênior

A fórmula de Buller-Woodrow permanece indispensável para reconciliação rápida de alimentadores legados, porém seu coeficiente empírico ($0{,}15 / 0{,}85$) varia conforme o perfil de carga (residencial, comercial ou industrial). Onde há medição inteligente (AMI), a prática sênior substitui a fórmula agregada por fluxo de potência horário trimestral no `OpenDSS`/`pandapower`, reservando os agentes de PNT para cruzar quedas anômalas com séries de tensão e desequilíbrio de fase antes de despachar equipes de inspeção.

### Atualização de Fronteira (Out–Dez 2026)

- **Eficiência computacional em pipelines multi-agente (`arXiv:2611.12125v2`, 12 nov 2026):** em distribuidoras com milhares de alimentadores, o controle de eficiência de chamadas (*CARE-PO*) otimiza o custo computacional de rodar reconciliações em lote e triagem seletiva de anomalias.

### Laboratório Prático (Google Colab)

Execute o balanço energético de Buller-Woodrow e a análise de *break-even* de inspeções PNT em [lab05_cap14_cap16_dga_perdas_resiliencia.ipynb](../../colab/lab05_cap14_cap16_dga_perdas_resiliencia.ipynb).

---

## 5. Boas Práticas, Limitações e Armadilhas

{: .warning }
> **Descasamento de calendário de leitura:** comparar energia injetada do mês civil ($1^\circ$ a $30$) com faturamento escalonado por rotas gera picos falsos de PNT. Sempre sincronize ou aplique *prorata* temporal antes do balanço!

---

## 6. Exercícios Propostos

1. **(Conceitual)** Explique por que $F_p$ cresce aproximadamente com o quadrado de $F_c$ enquanto a energia consumida cresce linearmente com $F_c$.
2. **(Cálculo)** No Exemplo 15.1, se um programa de recondutoramento reduzir $P_{\text{perda, pico}}$ de $180\text{ kW}$ para $120\text{ kW}$ (mantendo $F_c = 0{,}60$), qual será a economia mensal em $\text{kWh}$?
3. **(Multi-Agente)** Liste 3 evidências adicionais (além de queda de consumo) que o Agente Analítica AMI deve verificar para reduzir a taxa de falsos positivos antes de gerar uma ordem de inspeção.
