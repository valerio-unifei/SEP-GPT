---
layout: default
title: "9. EMS/DMS/SCADA Orquestrados, Estimação de Estado e FPO"
parent: "Módulo III — Operação em Tempo Real, OT e Telecomunicações"
nav_order: 1
---

# Capítulo 9 — EMS/DMS/SCADA Orquestrados, Estimação de Estado e FPO

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo conecta os sistemas centrais de operação — **SCADA**, **estimação de estado (WLS)**, **despacho econômico**, **CAG (Controle Automático de Geração)** e **FPO (Fluxo de Potência Ótimo)** — a *loops* multi-agente de observabilidade, detecção de dados espúrios, operação em ***shadow mode*** e despacho assistido.

---

## 2. Fundamentação Teórica e Arquitetura Multi-Agente

### 2.1 Estimação de Estado por Mínimos Quadrados Ponderados (WLS)

A partir de um vetor de medições ruidosas $\mathbf{z} = \mathbf{h}(\mathbf{x}) + \mathbf{e}$ (com covariância diagonal $\mathbf{R} = \text{diag}(\sigma_i^2)$), estima-se o estado elétrico $\hat{\mathbf{x}} = [\boldsymbol{\theta}, \mathbf{V}]^\top$ minimizando $J(\mathbf{x}) = (\mathbf{z} - \mathbf{h}(\mathbf{x}))^\top \mathbf{R}^{-1} (\mathbf{z} - \mathbf{h}(\mathbf{x}))$. As equações normais iterativas (Gauss-Newton) são:

$$\left(\mathbf{H}^\top \mathbf{R}^{-1} \mathbf{H}\right)\Delta \mathbf{x} = \mathbf{H}^\top \mathbf{R}^{-1}\left(\mathbf{z} - \mathbf{h}(\mathbf{x})\right)$$

Após a convergência, avalia-se o teste qui-quadrado ($J(\hat{\mathbf{x}}) \le \chi^2_{m-n,\,\alpha}$) e o **resíduo normalizado** $r_{N,i} = |r_i| / \sqrt{\Omega_{ii}}$ para detectar erros grosseiros (*bad data*, tipicamente $|r_{N,i}| > 3{,}0$).

### 2.2 Despacho Econômico (ED) e Controle Automático de Geração (CAG)

O despacho econômico minimiza $\sum C_i(P_i)$ sujeito a $\sum P_i = P_D$ e $P_{i,\min} \le P_i \le P_{i,\max}$, levando à condição de **custos incrementais iguais** ($\lambda = dC_i/dP_i$ para unidades não saturadas). O **CAG** corrige o desvio de frequência e intercâmbio por meio do erro de controle de área (**ACE**):

$$\text{ACE} = (P_{\text{tie, med}} - P_{\text{tie, prog}}) + B\,(f_{\text{med}} - f_0)$$

onde $B$ é o fator de polarização de frequência ($\text{MW}/0{,}1\text{ Hz}$ ou $\text{MW/Hz}$).

### 2.3 Arquitetura Multi-Agente em *Shadow Mode*

No ***shadow mode***, o agente recebe telemetria espelhada em tempo real, executa WLS, verifica resíduos normalizados e propõe *setpoints* de FPO/despacho **sem escrever** no SCADA. As recomendações são registradas ao lado das decisões reais do operador para auditoria estatística antes de qualquer liberação gradual.

---

## 3. Diagrama em Blocos — *Loop* de Observabilidade e *Shadow Mode*

```mermaid
flowchart LR
    A["Telemetria SCADA / PMU\n(z, status disjuntores)"] -->|DMZ read-only| B["Agente Observabilidade\nSkill: WLS + Teste r_N"]
    B -->|Bad data detectado?| C["Agente Diagnóstico\nIsola medidor / topologia"]
    B -->|Estado validado x̂| D["Agente FPO / CAG\nSkill: OPF + Despacho"]
    D -->|Shadow Mode\nComparativo vs. Operador| E{"Portão HITL\nCentro de Controle"}
    E -->|Aprovado| F["Recomendação Assistida\nde Despacho / Controle"]
```

---

## 4. Exemplos Práticos e Numéricos Resolvidos

### Exemplo 9.1 (Aplicação Fundamental) — Estimador WLS Escalar com Detecção de Dado Espúrio

**Enunciado:** Uma tensão nodal $V$ é medida por três instrumentos independentes na mesma barra: $z_1 = 1{,}010\text{ pu}$ ($\sigma_1 = 0{,}010$), $z_2 = 0{,}995\text{ pu}$ ($\sigma_2 = 0{,}010$) e $z_3 = 1{,}080\text{ pu}$ ($\sigma_3 = 0{,}020$, suspeito de erro grosseiro). Calcule a estimativa WLS ($\hat{V}$), os resíduos $r_i = z_i - \hat{V}$ e a função objetivo $J(\hat{V})$, comparando com o limiar $\chi^2_{m-n=2,\,95\%} = 5{,}99$.

**Resolução passo a passo:**

1. **Pesos $w_i = 1/\sigma_i^2$:**
   - $w_1 = 1 / 0{,}010^2 = 10\,000$
   - $w_2 = 1 / 0{,}010^2 = 10\,000$
   - $w_3 = 1 / 0{,}020^2 = 2\,500$
   - Soma: $\sum w_i = 22\,500$.

2. **Estimativa WLS (para modelo linear $h(V) = V$):**

$$\hat{V} = \frac{10\,000(1{,}010) + 10\,000(0{,}995) + 2\,500(1{,}080)}{22\,500} = \frac{10\,100 + 9\,950 + 2\,700}{22\,500} = \frac{22\,750}{22\,500} = 1{,}0111\text{ pu}$$

3. **Resíduos e índice $J(\hat{V})$:**
   - $r_1 = -0{,}0011 \implies w_1 r_1^2 = 10\,000(0{,}0011)^2 = 0{,}0123$
   - $r_2 = -0{,}0161 \implies w_2 r_2^2 = 10\,000(0{,}0161)^2 = 2{,}5957$
   - $r_3 = +0{,}0689 \implies w_3 r_3^2 = 2\,500(0{,}0689)^2 = 11{,}8642$

$$J(\hat{V}) = 0{,}0123 + 2{,}5957 + 11{,}8642 = 14{,}47 > 5{,}99$$

**Interpretação:** o teste $\chi^2$ acusa presença de **erro grosseiro**. O agente isola automaticamente o medidor 3 (maior contribuição para $J$) e recalcula com $z_1, z_2$, obtendo $\hat{V} = 1{,}0025\text{ pu}$ e $J = 1{,}125 \ll 3{,}84$ ($\chi^2_{1,\,95\%}$).

---

### Exemplo 9.2 (Aplicação Realista / Projeto) — Despacho Econômico por Custos Incrementais Iguais ($\lambda$)

**Enunciado:** Duas unidades geradoras suprirão uma carga total $P_D = 500\text{ MW}$ (desprezando perdas). Suas funções de custo ($\text{R\$/h}$) são:
- $C_1(P_1) = 4\,000 + 180\,P_1 + 0{,}40\,P_1^2$ ($50 \le P_1 \le 350\text{ MW}$)
- $C_2(P_2) = 3\,000 + 210\,P_2 + 0{,}30\,P_2^2$ ($50 \le P_2 \le 350\text{ MW}$)

Determine o despacho ótimo ($P_1, P_2$), o custo incremental $\lambda$ ($\text{R\$/MWh}$) e o custo total horário.

**Resolução passo a passo:**

1. **Derivadas (custos incrementais):**

$$\frac{dC_1}{dP_1} = 180 + 0{,}80\,P_1 = \lambda, \qquad \frac{dC_2}{dP_2} = 210 + 0{,}60\,P_2 = \lambda$$

2. **Isolamento de $P_1, P_2$ e aplicação do balanço $P_1 + P_2 = 500$:**

$$P_1 = \frac{\lambda - 180}{0{,}80}, \qquad P_2 = \frac{\lambda - 210}{0{,}60}$$

$$\frac{\lambda - 180}{0{,}80} + \frac{\lambda - 210}{0{,}60} = 500$$

Multiplicando por $2{,}4$:

$$3(\lambda - 180) + 4(\lambda - 210) = 1\,200 \implies 7\lambda - 1\,380 = 1\,200 \implies \lambda = \frac{2\,580}{7} = 368{,}57\text{ R\$/MWh}$$

3. **Potências despachadas (verificando limites $[50, 350]$):**

$$P_1 = \frac{368{,}57 - 180}{0{,}80} = 235{,}71\text{ MW}, \qquad P_2 = \frac{368{,}57 - 210}{0{,}60} = 264{,}29\text{ MW}$$

*(Soma: $235{,}71 + 264{,}29 = 500{,}00\text{ MW}$, ambas dentro dos limites.)*

4. **Custo total horário:**
   - $C_1 = 4\,000 + 180(235{,}71) + 0{,}40(235{,}71)^2 = 4\,000 + 42\,428{,}6 + 22\,224{,}5 = 68\,653\text{ R\$/h}$.
   - $C_2 = 3\,000 + 210(264{,}29) + 0{,}30(264{,}29)^2 = 3\,000 + 55\,500{,}0 + 20\,954{,}1 = 79\,454\text{ R\$/h}$.
   - Total: $C_{\text{tot}} = 148\,107\text{ R\$/h}$.

**Interpretação:** se as duas unidades fossem divididas igualmente ($250\text{ MW}$ cada), o custo subiria sem necessidade; o agente FPO encontra a divisão exata respeitando limites de rampa e rede em *shadow mode*.

---

![Detecção de Dado Espúrio no Estimador WLS](../../assets/images/fig-13-wls-bad-data.svg)

### Aprofundamento Metodológico e Perspectiva Sênior

Em um centro de controle EMS/DMS, o estimador de estado WLS é vulnerável não apenas a falhas de medidor, mas também a **erros de topologia** (status incorreto de chave/disjuntor) e **ataques de injeção de dados falsos (FDI)** projetados no espaço coluna da matriz Jacobiana $\mathbf{H}$. Por isso, antes de promover um agente de FPO assistido para fora do *shadow mode*, recomenda-se cruzar os resíduos normalizados $r_{N,i}$ com a consistência topológica CIM e medições sincronizadas de PMUs independentes.

### Atualização de Fronteira (Out–Dez 2026)

- **FPO acoplado a flexibilidade de *data centers* de IA (`arXiv:2611.19125`, 14 nov 2026):** demonstra como incorporar restrições e flexibilidade de processamento de tokens diretamente no despacho econômico e no FPO em tempo real.
- **Verificação automática de proveniência (`arXiv:2611.20026v1`, 15 nov 2026):** reforça a distinção obrigatória entre grandezas *medidas* e *derivadas/assumidas* na interface com o operador.

### Laboratório Prático (Google Colab)

Execute o estimador WLS com teste qui-quadrado ($\chi^2$) em [lab04_cap09_cap13_wls_alarm_flood_comtrade.ipynb](../../colab/lab04_cap09_cap13_wls_alarm_flood_comtrade.ipynb).

---

## 5. Boas Práticas, Limitações e Armadilhas

{: .note }
> **Transição segura para produção:** recomenda-se executar agentes de EMS/DMS por no mínimo $30$–$90$ dias em ***shadow mode*** antes de habilitar qualquer interface assistida ao operador, medindo taxa de concordância e tempo de resposta.

---

## 6. Exercícios Propostos

1. **(Conceitual)** Qual é a diferença entre redundância de medição global e observabilidade topológica na estimação de estado WLS?
2. **(Cálculo)** Um sistema interligado tem $B = -150\text{ MW/Hz}$, intercâmbio programado $P_{\text{tie, prog}} = 400\text{ MW}$, medido $P_{\text{tie, med}} = 435\text{ MW}$ e frequência $f_{\text{med}} = 59{,}85\text{ Hz}$ ($f_0 = 60{,}00\text{ Hz}$). Calcule o $\text{ACE}$ e interprete se a área está subgerando ou sobregerando.
3. **(Multi-Agente)** Desenhe o fluxo de *fallback* caso a estimação de estado WLS perca convergência por erro de status de disjuntor (erro de topologia).
