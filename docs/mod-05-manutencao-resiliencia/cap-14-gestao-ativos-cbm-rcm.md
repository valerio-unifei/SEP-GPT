---
layout: default
title: "14. Gestão de Ativos CBM/RCM e Confiabilidade"
parent: "Módulo V — Manutenção, Confiabilidade, Perdas e Resiliência Contínua"
nav_order: 1
---

# Capítulo 14 — Gestão de Ativos CBM/RCM e Confiabilidade

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo integra manutenção baseada em condição (**CBM**), manutenção centrada em confiabilidade (**RCM**), análise de gases dissolvidos em óleo (**DGA**), **termografia** e métricas clássicas de confiabilidade (**MTBF**, **MTTR**, **disponibilidade**, **DEC** e **FEC**), orquestradas por agentes de ***health index*** que cruzam risco de falha com criticidade de carga para priorizar **CAPEX/OPEX**.

---

## 2. Fundamentação Teórica e Arquitetura Multi-Agente

### 2.1 Confiabilidade (MTBF, MTTR, Disponibilidade) e Indicadores DEC/FEC

Para um ativo reparável:

$$\text{MTBF} = \frac{T_{\text{op}}}{N_f}, \qquad \text{MTTR} = \frac{T_{\text{rep}}}{N_f}, \qquad A = \frac{\text{MTBF}}{\text{MTBF} + \text{MTTR}}$$

Em sistemas de distribuição, os indicadores coletivos de continuidade (PRODIST Módulo 8) medem a duração equivalente (**DEC**) e a frequência equivalente (**FEC**) de interrupção por unidade consumidora:

$$\text{DEC} = \frac{\sum_{i=1}^{N_e} C_i \cdot t_i}{C_{\text{tot}}}, \qquad \text{FEC} = \frac{\sum_{i=1}^{N_e} C_i}{C_{\text{tot}}}$$

### 2.2 Diagnóstico DGA e *Health Index* (HI)

A análise cromatográfica de gases dissolvidos (**DGA**, ex.: Triângulo de Duval 1 / IEC 60599) normaliza as concentrações (em $\text{ppm}$) de metano ($\text{CH}_4$), etileno ($\text{C}_2\text{H}_4$) e acetileno ($\text{C}_2\text{H}_2$):

$$\%\text{CH}_4 = \frac{[\text{CH}_4]}{[\text{CH}_4] + [\text{C}_2\text{H}_4] + [\text{C}_2\text{H}_2]} \times 100\%$$

*(analogamente para $\%\text{C}_2\text{H}_4$ e $\%\text{C}_2\text{H}_2$).* Altos teores relativos de $\text{C}_2\text{H}_4$ apontam falha térmica severa (**T3**, $>700^\circ\text{C}$), enquanto $\text{C}_2\text{H}_2$ indica descarga por arco elétrico (**D1/D2**).

O **Agente de *Health Index*** combina DGA, termografia, idade e histórico de faltas em um escore $HI \in [0, 100]$, cruzando-o com a criticidade da carga (hospitais, indústrias, clientes afetados) para calcular o **Risco Monetizado** ($\text{Risco} = P_f(HI) \times \text{Consequência}$).

---

## 3. Diagrama em Blocos — *Health Index* e Priorização CAPEX/OPEX

```mermaid
flowchart LR
    A["Monitoramento CBM\nDGA, Termografia, Carga"] --> B["Agente Health Index\nSkill: Duval / IEC 60599"]
    C["Cadastro GIS / Cargas\nCriticidade, DEC/FEC"] --> D["Agente de Risco RCM\nRisco = P_falha × Impacto"]
    B --> D
    D --> E["Agente Portfólio\nPrioriza CAPEX vs. OPEX"]
    E --> F{"Portão HITL\nEng. de Manutenção"}
```

![Mapa Ternário Conceitual para DGA](../../assets/images/fig-06-dga-triangulo-duval-conceitual.svg)

---

## 4. Exemplos Práticos e Numéricos Resolvidos

### Exemplo 14.1 (Aplicação Fundamental) — Normalização DGA (Triângulo de Duval 1)

**Enunciado:** Duas amostras de óleo mineral de transformadores de força apresentam as seguintes concentrações (em $\text{ppm}$):
- **Transformador T1 (Ex. 14.1):** $[\text{CH}_4] = 125$, $[\text{C}_2\text{H}_4] = 325$, $[\text{C}_2\text{H}_2] = 50$.
- **Transformador T2 (Ex. 14.2):** $[\text{CH}_4] = 36$, $[\text{C}_2\text{H}_4] = 84$, $[\text{C}_2\text{H}_2] = 180$.

Calcule os percentuais ternários $(\%\text{CH}_4, \%\text{C}_2\text{H}_4, \%\text{C}_2\text{H}_2)$ e identifique a região conceitual de falha no gráfico da Figura 06.

**Resolução passo a passo:**

1. **Transformador T1:**
   - Soma: $125 + 325 + 50 = 500\text{ ppm}$.
   - $\%\text{CH}_4 = 125/500 = 25\%$; $\%\text{C}_2\text{H}_4 = 325/500 = 65\%$; $\%\text{C}_2\text{H}_2 = 50/500 = 10\%$.
   - Região predominante: **T3** (falha térmica de alta temperatura, $>700^\circ\text{C}$, tipicamente ponto quente em conexão ou núcleo).

2. **Transformador T2:**
   - Soma: $36 + 84 + 180 = 300\text{ ppm}$.
   - $\%\text{CH}_4 = 36/300 = 12\%$; $\%\text{C}_2\text{H}_4 = 84/300 = 28\%$; $\%\text{C}_2\text{H}_2 = 180/300 = 60\%$.
   - Região predominante: **D2** (descarga elétrica de alta energia / arco interno severo).

**Interpretação:** ambos os ativos exigem ação, mas o **Agente de Risco** prioriza imediatamente **T2** (zona D2, com risco de explosão/perda catastrófica em arco interno) para ensaios elétricos urgentes e possível retirada de serviço programada.

---

### Exemplo 14.2 (Aplicação Realista / Projeto) — Disponibilidade, MTBF/MTTR e Impacto em DEC/FEC

**Enunciado:** Um conjunto elétrico com $C_{\text{tot}} = 20\,000$ consumidores sofreu em um ano $2$ falhas em seu transformador principal: a primeira afetou $4\,000$ clientes por $3{,}0\text{ h}$ e a segunda afetou $6\,000$ clientes por $2{,}5\text{ h}$. No restante das $8\,760\text{ h}$ anuais o equipamento operou normalmente ($T_{\text{op}} = 8\,760 - 5{,}5 = 8\,754{,}5\text{ h}$). Calcule **MTBF**, **MTTR**, **disponibilidade inerente ($A$)** e a contribuição desse ativo para **DEC** (horas) e **FEC** (interrupções).

**Resolução passo a passo:**

1. **MTBF e MTTR:**

$$\text{MTBF} = \frac{8\,754{,}5}{2} = 4\,377{,}25\text{ h}, \qquad \text{MTTR} = \frac{3{,}0 + 2{,}5}{2} = 2{,}75\text{ h}$$

2. **Disponibilidade ($A$):**

$$A = \frac{4\,377{,}25}{4\,377{,}25 + 2{,}75} = \frac{4\,377{,}25}{4\,380{,}00} = 0{,}999372 \approx 99{,}937\%$$

3. **Contribuição em DEC e FEC:**

$$\text{DEC} = \frac{4\,000(3{,}0) + 6\,000(2{,}5)}{20\,000} = \frac{12\,000 + 15\,000}{20\,000} = 1{,}35\text{ h}$$

$$\text{FEC} = \frac{4\,000 + 6\,000}{20\,000} = 0{,}50\text{ interrupções}$$

**Interpretação:** mesmo com disponibilidade de $99{,}94\%$, apenas duas falhas consumiram $1{,}35\text{ h}$ de DEC anual do conjunto — evidenciando por que o agente RCM deve cruzar a disponibilidade do ativo com o número de consumidores impactados.

---

### Aprofundamento Metodológico e Perspectiva Sênior

Em gestão de ativos (CBM/RCM), o erro mais comum é ranquear equipamentos apenas pelo *Health Index* físico, ignorando a **consequência na rede**. Um transformador degradado em fim de ramal redundante pode representar risco financeiro muito menor do que um transformador em condição moderada que alimenta um hospital sem transferência. O agente de portfólio deve sempre calcular o risco esperado ($P_f \times \text{Custo}_{\text{DEC/FEC + reparo}}$) sobre o grafo de criticidade da rede.

### Atualização de Fronteira (Out–Dez 2026)

- **Avaliação orientada à engenharia física (`arXiv:2611.17872v1`, 13 nov 2026):** destaca a importância de validar classificadores de diagnóstico (como faltas incipientes e energização) contra eventos transitórios reais de campo, minimizando alarmes falsos de manutenção.

### Laboratório Prático (Google Colab)

Rode o cálculo percentual do Triângulo de Duval 1 e as métricas MTBF/MTTR/DEC/FEC em [lab05_cap14_cap16_dga_perdas_resiliencia.ipynb](../../colab/lab05_cap14_cap16_dga_perdas_resiliencia.ipynb).

---

## 5. Boas Práticas, Limitações e Armadilhas

{: .important }
> **Tendência vs. foto única:** na DGA, a **taxa de geração diária ($\text{ppm/dia}$)** é frequentemente mais crítica do que o valor absoluto em uma única coleta. O agente CBM deve sempre consultar a série histórica antes de disparar alarme de retirada de serviço.

---

## 6. Exercícios Propostos

1. **(Conceitual)** Diferencie manutenção corretiva, preventiva por tempo e CBM/RCM, indicando que dados cada estratégia demanda em um sistema multi-agente.
2. **(Cálculo)** Um transformador apresenta $[\text{CH}_4] = 80$, $[\text{C}_2\text{H}_4] = 100$ e $[\text{C}_2\text{H}_2] = 20\text{ ppm}$. Calcule os percentuais do Triângulo de Duval 1 e estime a zona provável no gráfico da Figura 06.
3. **(Multi-Agente)** Formule uma regra de priorização de CAPEX para ordenar 50 transformadores combinando `health_index`, `clientes_afetados` e `custo_substituicao`.
