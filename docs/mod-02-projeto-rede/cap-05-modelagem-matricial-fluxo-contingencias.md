---
layout: default
title: "5. Modelagem Matricial, Fluxo de Potência e Contingências no Projeto"
parent: "Módulo II — Projeto de Rede, Estabilidade, Proteção e Segurança"
nav_order: 1
---

# Capítulo 5 — Modelagem Matricial, Fluxo de Potência e Contingências no Projeto

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo cobre a base numérica do projeto de redes elétricas — **sistema por unidade ($\text{pu}$)**, **matrizes $\mathbf{Y}_{bus}$ e $\mathbf{Z}_{bus}$**, **esparsidade**, **Newton-Raphson**, **desacoplado rápido (FDLF)**, **componentes simétricas** e **contingências $N-1$** — orquestrada por *workers* paralelos de simulação e um sintetizador de gargalos que propõe reforços verificáveis.

---

## 2. Fundamentação Teórica e Arquitetura Multi-Agente

### 2.1 Sistema $\text{pu}$ e Mudança de Base

A normalização em $\text{pu}$ elimina relações de transformação ideais em redes com múltiplos níveis de tensão. Para uma impedância de base $Z_{\text{base}} = V_{\text{base}}^2 / S_{\text{base}}$, a mudança de base é:

$$Z_{\text{pu, novo}} = Z_{\text{pu, velho}}\left(\frac{V_{\text{base, velho}}}{V_{\text{base, novo}}}\right)^2 \left(\frac{S_{\text{base, novo}}}{S_{\text{base, velho}}}\right)$$

### 2.2 Matrizes $\mathbf{Y}_{bus}$, $\mathbf{Z}_{bus}$ e Esparsidade

A matriz de admitância nodal $\mathbf{Y}_{bus}$ é esparsa (em redes reais, cada barra conecta-se a apenas $2$–$4$ vizinhas):

- Diagonal: $Y_{ii} = \sum_{k \in \mathcal{N}(i)} y_{ik} + y_{i,\text{shunt}}$.
- Fora da diagonal: $Y_{ij} = -y_{ij}$ ($i \neq j$).

A matriz de impedância $\mathbf{Z}_{bus} = \mathbf{Y}_{bus}^{-1}$ é densa, sendo indispensável para cálculos de curto-circuito ($I_{cc}^{(3\phi)} = \dot{V}_f / Z_{ii}$). Na solução de sistemas esparsos, utiliza-se fatoração LU com reordenação (*minimum degree*) em vez de inversão explícita.

### 2.3 Newton-Raphson, FDLF e Componentes Simétricas

O fluxo de potência não linear resolve $\Delta \mathbf{P}(\theta, V) = \mathbf{0}$ e $\Delta \mathbf{Q}(\theta, V) = \mathbf{0}$ via jacobiana:

$$\begin{bmatrix} \Delta \mathbf{P} \\ \Delta \mathbf{Q} \end{bmatrix} = \begin{bmatrix} \mathbf{J}_1 & \mathbf{J}_2 \\ \mathbf{J}_3 & \mathbf{J}_4 \end{bmatrix} \begin{bmatrix} \Delta \boldsymbol{\theta} \\ \Delta \mathbf{V}/\mathbf{V} \end{bmatrix}$$

No **FDLF** (*Fast Decoupled Load Flow*), válido em redes de transmissão com $X \gg R$, desprezam-se os blocos cruzados ($\mathbf{J}_2, \mathbf{J}_3$) e resolvem-se duas matrizes constantes ($\mathbf{B}'$ e $\mathbf{B}''$). Para faltas assimétricas, a transformação de **Fortescue** decompõe fasores desequilibrados em sequências positiva ($1$), negativa ($2$) e zero ($0$) com $\alpha = 1\angle 120^\circ$:

$$\begin{bmatrix} \dot{V}_a \\ \dot{V}_b \\ \dot{V}_c \end{bmatrix} = \begin{bmatrix} 1 & 1 & 1 \\ 1 & \alpha^2 & \alpha \\ 1 & \alpha & \alpha^2 \end{bmatrix} \begin{bmatrix} \dot{V}_0 \\ \dot{V}_1 \\ \dot{V}_2 \end{bmatrix}$$

### 2.4 Orquestração Multi-Agente para Varredura $N-1$

Em vez de executar contingências em série dentro de um *prompt*, um **Dispatcher de Contingências** dispara *workers* paralelos (`pandapower` / `multiprocessing`), cada um aplicando um desligamento simples e retornando um objeto JSON compacto contendo violações de tensão ($V < 0{,}95$ ou $V > 1{,}05\text{ pu}$) e sobrecarga térmica ($S/S_{\max} > 100\%$). O **Agente Sintetizador** ranqueia gargalos e propõe reforços (recondutoramento, banco de capacitores ou novo circuito) para revalidação.

---

## 3. Diagrama em Blocos — *Workers* Paralelos $N-1$

```mermaid
flowchart LR
    A["Modelo da Rede Base\n(Y_bus / pandapower)"] --> B["Agente Planejador N-1\nLista contingências críticas"]
    B --> C1["Worker 1\nLT 1-2 fora (NR)"]
    B --> C2["Worker 2\nLT 2-3 fora (NR)"]
    B --> C3["Worker k\nTrafo T1 fora (FDLF)"]
    C1 & C2 & C3 -->|JSON violações\nV, I, ΔP| D["Agente Sintetizador\nRanqueamento e Reforços"]
    D -->|Revalidação| A
    D --> E{"Portão HITL\nEngenheiro de Projeto"}
```

---

## 4. Exemplos Práticos e Numéricos Resolvidos

### Exemplo 5.1 (Aplicação Fundamental) — Mudança de Base $\text{pu}$ e Curto-Circuito Trifásico via $Z_{bus}$

**Enunciado:** Um transformador de $50\text{ MVA}$, $230/69\text{ kV}$, possui reatância percentual $x_t = 0{,}10\text{ pu}$ na sua própria base. Converta $x_t$ para a base do sistema $S_{\text{base}} = 100\text{ MVA}$ e $V_{\text{base}} = 230\text{ kV}$ no lado de alta. Supondo que a rede equivalente a montante no lado de $230\text{ kV}$ tenha $Z_{th} = j0{,}05\text{ pu}$ (na base de $100\text{ MVA}$), calcule a corrente de curto-circuito trifásico ($I_{cc}^{(3\phi)}$) em $\text{pu}$ e em $\text{kA}$ no lado de $69\text{ kV}$ (tensão pré-falta $V_f = 1{,}0\text{ pu}$).

**Resolução passo a passo:**

1. **Mudança de base do transformador:**

$$x_{t,\text{novo}} = 0{,}10 \times \left(\frac{230}{230}\right)^2 \times \left(\frac{100}{50}\right) = 0{,}20\text{ pu}$$

2. **Impedância total de falta (Thévenin na barra de $69\text{ kV}$):**

$$Z_{ii} = j0{,}05 + j0{,}20 = j0{,}25\text{ pu}$$

3. **Corrente de curto-circuito em $\text{pu}$:**

$$I_{cc}^{(3\phi)} = \frac{1{,}0}{0{,}25} = 4{,}00\text{ pu}$$

4. **Corrente de base no lado de $69\text{ kV}$ e conversão para $\text{kA}$:**

$$I_{\text{base},69} = \frac{S_{\text{base}}}{\sqrt{3}\,V_{\text{base}}} = \frac{100\text{ MVA}}{\sqrt{3} \times 69\text{ kV}} = 0{,}83674\text{ kA}$$

$$I_{cc}^{(3\phi)} = 4{,}00 \times 0{,}83674 = 3{,}347\text{ kA}$$

**Interpretação:** os disjuntores e barramentos do setor de $69\text{ kV}$ devem suportar com margem uma corrente simétrica de falta trifásica de $3{,}35\text{ kA}$ (mais componente assimétrica conforme IEC 60909 / IEEE C37).

---

### Exemplo 5.2 (Aplicação Realista / Projeto) — Construção de $\mathbf{Y}_{bus}$ e Primeira Iteração FDLF

**Enunciado:** Em uma rede radial simplificada de 2 barras (Barra 1 *slack* com $\dot{V}_1 = 1{,}0\angle 0^\circ\text{ pu}$; Barra 2 PQ com carga ativa $P_{d2} = 0{,}60\text{ pu}$), a linha de transmissão possui reatância série $x_{12} = 0{,}20\text{ pu}$ (resistência e admitância *shunt* desprezáveis). Monte a matriz $\mathbf{Y}_{bus}$ e calcule o ângulo estimado $\theta_2^{(1)}$ usando uma iteração da aproximação desacoplada ($\Delta P_2 = B'_{22} \Delta \theta_2$, com $V_2 = 1{,}0\text{ pu}$), comparando com a solução exata ($P_{12} = \frac{V_1 V_2}{x_{12}}\sin(-\theta_2)$).

**Resolução passo a passo:**

1. **Admitância da linha e matriz $\mathbf{Y}_{bus}$:**

$$y_{12} = \frac{1}{j0{,}20} = -j5{,}0\text{ pu}$$

$$\mathbf{Y}_{bus} = \begin{bmatrix} -j5{,}0 & +j5{,}0 \\ +j5{,}0 & -j5{,}0 \end{bmatrix}\text{ pu}$$

2. **Matriz $\mathbf{B}'$ reduzida (apenas Barra 2):**
   Da formulação padrão do FDLF ($B'_{22} = 1/x_{12} = 5{,}0\text{ pu}$):

$$\Delta P_2 = -0{,}60 - 0 = -0{,}60\text{ pu}$$

$$\theta_2^{(1)} = \frac{-0{,}60}{5{,}0} = -0{,}1200\text{ rad} = -6{,}88^\circ$$

3. **Solução analítica exata (mantendo $V_1 = V_2 = 1{,}0\text{ pu}$):**

$$\sin(-\theta_2) = 0{,}60 \times 0{,}20 = 0{,}12 \implies \theta_2^{\text{exato}} = -\arcsin(0{,}12) = -0{,}12029\text{ rad} = -6{,}89^\circ$$

**Interpretação:** o erro angular na primeira iteração FDLF é inferior a $0{,}25\%$ ($0{,}01^\circ$), o que explica por que *workers* paralelos conseguem triar milhares de contingências $N-1$ em segundos usando FDLF antes de refinar os casos críticos com Newton-Raphson completo.

---

![Perfil de Convergência NR vs FDLF](../../assets/images/fig-11-convergencia-nr-fdlf.svg)

### Aprofundamento Metodológico e Perspectiva Sênior

Em redes de transmissão e distribuição reais, a escolha entre **Newton-Raphson (NR)** e **FDLF** não é ideológica: NR oferece convergência quadrática robusta sob alta carga e razão $R/X$ elevada, enquanto FDLF reduz custo por iteração ao fatorar $\mathbf{B}'$ e $\mathbf{B}''$ uma única vez. Na varredura paralela $N-1$, a arquitetura sênior usa **filtragem em dois estágios**: primeiro tria todas as contingências com FDLF/DC-PTDF e, em seguida, refina as top-$K$ mais severas com NR completo e checagem de limites de potência reativa ($Q_{\min}/Q_{\max}$) em barras PV.

### Atualização de Fronteira (Out–Dez 2026)

- **Camada CIM em *workers* de fluxo e $N-1$ (`arXiv:2611.20026v1`, 15 nov 2026):** ao fornecer atributos, relações topológicas e proveniência (medido vs. estimado por fator de potência) diretamente da camada CGMES, o agente elimina falhas de interpretação sobre chaves normalmente abertas (NA) e religamentos em estudos $N-1$.

### Laboratório Prático (Google Colab)

Execute a matriz $\mathbf{Y}_{bus}$, a comparação NR vs. FDLF, o curto-circuito trifásico e a varredura paralela $N-1$ em [lab01_cap00_cap05_pydantic_ybus_nr_n1.ipynb](../../colab/lab01_cap00_cap05_pydantic_ybus_nr_n1.ipynb).

---

## 5. Boas Práticas, Limitações e Armadilhas

{: .warning }
> **Limitação do FDLF:** em redes de distribuição com razão $R/X$ elevada ($R/X \ge 0{,}5$), a premissa de desacoplamento $P\text{–}\theta$ / $Q\text{–}V$ falha e o FDLF pode divergir. O agente roteador deve checar $R/X$ da rede antes de escolher entre `nr` e `fdlf`.

---

## 6. Exercícios Propostos

1. **(Conceitual)** Por que se utiliza fatoração LU esparsa em vez de calcular $\mathbf{Y}_{bus}^{-1}$ explicitamente em sistemas com mais de $5\,000$ barras?
2. **(Cálculo)** Um circuito trifásico tem tensões de fase $\dot{V}_a = 1{,}0\angle 0^\circ$, $\dot{V}_b = 0{,}8\angle -120^\circ$ e $\dot{V}_c = 0{,}8\angle 120^\circ\text{ pu}$. Calcule as componentes simétricas $\dot{V}_0$, $\dot{V}_1$ e $\dot{V}_2$.
3. **(Multi-Agente)** Especifique o critério de priorização (função de severidade) que o Agente Sintetizador deve usar para ordenar 200 contingências $N-1$ retornadas pelos *workers* paralelos.
