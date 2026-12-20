---
layout: default
title: "1. Orquestração de Mercados, Leilões e Coordenação Hidrotérmica"
parent: "Módulo I — Planejamento Energético, Mercado e Expansão Orquestrada"
nav_order: 1
---

# Capítulo 1 — Orquestração de Mercados, Leilões e Coordenação Hidrotérmica

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo conecta a economia clássica do setor elétrico — **VPL**, **CMO**, **coordenação hidrotérmica**, **monopólio natural**, **TUST/TUSD**, **ACR/ACL**, **leilões** e **cadeia de gás natural** — a uma arquitetura multi-agente capaz de simular cenários hidrológicos, precificar energia marginalmente e validar portfólios de geração e comercialização.

---

## 2. Fundamentação Teórica e Arquitetura Multi-Agente

### 2.1 Coordenação Hidrotérmica e Custo Marginal de Operação (CMO)

Em sistemas com forte presença hidrelétrica, o despacho minimiza o valor esperado da soma entre o **custo imediato** (geração térmica e eventual déficit) e o **custo futuro** (perda de oportunidade da água armazenada nos reservatórios):

$$\min_{g_t, u_t, s_t} \; \left\{ \sum_{j \in \mathcal{T}} c_j g_{j,t} + c_{\text{def}} d_t + \mathbb{E}\!\left[\text{FCF}_{t+1}(V_{t+1})\right] \right\}$$

sujeito ao balanço de energia ($\sum g_{j,t} + \sum \rho_i u_{i,t} + d_t = D_t$) e ao balanço hídrico ($V_{i,t+1} = V_{i,t} + A_{i,t} - u_{i,t} - s_{i,t}$). O **CMO** é o multiplicador de Lagrange ($\lambda_t$) da restrição de atendimento à carga, medido em $\text{BRL }/\text{MWh}$.

### 2.2 Viabilidade Econômica (VPL), Monopólio Natural, ACR/ACL e Tarifas de Fio

A avaliação de um projeto de geração ou contrato de gás natural exige o **Valor Presente Líquido (VPL)** descontado à taxa mínima de atratividade $r$ (WACC real):

$$\text{VPL} = -I_0 + \sum_{t=1}^{N} \frac{FC_t}{(1+r)^t}$$

Enquanto geração e comercialização operam em regime competitivo (dividido entre **ACR** — Ambiente de Contratação Regulada via **leilões** — e **ACL** — Ambiente de Contratação Livre), transmissão e distribuição configuram **monopólios naturais** (custos médios decrescentes com escala devido ao alto investimento fixo), remunerados por tarifas reguladas de uso do sistema (**TUST** na Rede Básica e **TUSD** na distribuição).

### 2.3 Contrato de *Skill* e Topologia Multi-Agente

A orquestração separa três agentes especializados coordenados por um **Supervisor Econômico**:

- **Agente de Cenários:** gera séries hidrológicas e preços de gás natural (GNL/malha) a partir de histórico e clima.
- **Agente de Despacho/CMO:** invoca *skill* determinística de programação linear/dinâmica (`PyPSA` / `scipy.optimize.linprog`) — nunca calcula CMO via LLM.
- **Agente de Portfólio e Leilão:** calcula VPL, *Value-at-Risk* (VaR), exposição ACR/ACL e *spreads* TUST/TUSD para recomendar lances.

---

## 3. Diagrama em Blocos — Teoria Aplicada à Prática

```mermaid
flowchart LR
    A["Dados de Entrada\nAfluências, Preço Gás,\nDemanda e TUST/TUSD"] --> B["Agente de Cenários\n(Monte Carlo / Estocástico)"]
    B -->|Séries validadas\nPydantic| C["Agente de Despacho\nSkill: Solver Hidrotérmico"]
    C -->|CMO (R$/MWh)\ne FCF| D["Agente de Portfólio\nSkill: VPL / TIR / VaR"]
    D -->|Proposta de lance\nACR/ACL| E{"Portão HITL\nComitê de Mercado"}
    E -->|Aprovado| F["Estratégia de Leilão /\nContratação Auditada"]
```

![Equilíbrio Econômico na Coordenação Hidrotérmica](../../assets/images/fig-02-curva-custo-hidrotermico.svg)

---

## 4. Exemplos Práticos e Numéricos Resolvidos

### Exemplo 1.1 (Aplicação Fundamental) — Cálculo do CMO em Sistema Hidrotérmico Simplificado

**Enunciado:** Em um estágio de operação, a demanda total é $D = 1\,200\text{ MW}$. Há uma hidrelétrica com custo imediato nulo, porém valor da água (derivada da FCF) igual a VA = 110 R$/MWh e geração disponível até $700\text{ MW}$; uma usina térmica a gás ciclo combinado (UTE-1) com *c*₁ = 240 R$/MWh e capacidade $400\text{ MW}$; e uma térmica a óleo/gás flexível (UTE-2) com *c*₂ = 480 R$/MWh e capacidade $300\text{ MW}$. Determine o despacho ótimo por ordem de mérito e o **CMO** do sistema.

**Resolução passo a passo:**

1. **Ordenação por custo incremental (ordem de mérito):**
   - $1^\circ$ Hidrelétrica (valor da água): 110 R$/MWh (até $700\text{ MW}$)
   - $2^\circ$ UTE-1 (gás): 240 R$/MWh (até $400\text{ MW}$)
   - $3^\circ$ UTE-2 (ponta): 480 R$/MWh (até $300\text{ MW}$)
2. **Alocação para atender $D = 1\,200\text{ MW}$:**
   - UHE despacha $700\text{ MW}$ (restam $500\text{ MW}$).
   - UTE-1 despacha $400\text{ MW}$ (restam $100\text{ MW}$).
   - UTE-2 despacha $100\text{ MW}$ (demanda integralmente atendida).
3. **Identificação da unidade marginal:** um incremento marginal de $+1\text{ MWh}$ na carga será suprido pela **UTE-2**, pois ela ainda possui $200\text{ MW}$ de folga.

$$\text{CMO} = c_2 = 480\;\text{BRL/MWh}\quad(\text{BRL } 480/\text{MWh})$$

4. **Custo operacional horário total (incluindo custo de oportunidade da água):**

$$C_{\text{tot}} = 700(110) + 400(240) + 100(480) = 77\,000 + 96\,000 + 48\,000 = 221\,000\;\text{BRL/h}$$

**Interpretação:** mesmo utilizando apenas $100\text{ MW}$ da UTE-2, toda a energia marginal do sistema é precificada a 480 R$/MWh. Em um mercado nodal/submercado, o agente de portfólio detecta que a renda infra-marginal da UHE e da UTE-1 cresce fortemente neste cenário.

---

### Exemplo 1.2 (Aplicação Realista / Projeto) — Avaliação de VPL para Contrato de Leilão (ACR) com Gás Natural

**Enunciado:** Uma geradora térmica a gás de $100\text{ MW}$ líquidos participa de um leilão de energia nova no ACR com prazo de $N = 15$ anos, fator de capacidade médio anual $FC = 60\%$, preço de venda *P*<sub>v</sub> = 360 R$/MWh, custo variável unitário (combustível + O&M variável) de *CVU* = 210 R$/MWh, TUST + encargos fixos anuais de *C*<sub>fix</sub> = R$ 28 × 10⁶/ano, investimento inicial *I*₀ = R$ 320 × 10⁶ e taxa de desconto real $r = 10\%\text{ a.a.}$ Determine o fluxo de caixa anual líquido (simplificado antes de IR) e o **VPL** do projeto.

**Resolução passo a passo:**

1. **Energia gerada por ano:**

$$E_{\text{ano}} = 100\text{ MW} \times 8\,760\text{ h/ano} \times 0{,}60 = 525\,600\text{ MWh/ano}$$

2. **Receita anual bruta e custos anuais:**
   - Receita: *R* = 525.600 × 360 = R$ 189,216 × 10⁶/ano.
   - Custo variável: *C*<sub>var</sub> = 525.600 × 210 = R$ 110,376 × 10⁶/ano.
   - Fluxo de caixa líquido anual constante:

$$FC = 189{,}216 - 110{,}376 - 28{,}000 = 50{,}840\times 10^6\;\text{BRL/ano}$$

3. **Fator de valor presente de uma série uniforme (anuidade):**

$$a_{15,\,10\%} = \frac{1 - (1 + 0{,}10)^{-15}}{0{,}10} = \frac{1 - 0{,}239392}{0{,}10} = 7{,}60608$$

4. **Cálculo do VPL:**

$$\text{VPL} = -320{,}000 + 50{,}840 \times 7{,}60608 = -320{,}000 + 386{,}693 = +66{,}693\times 10^6\;\text{BRL}$$

**Interpretação:** o projeto apresenta VPL ≈ +R$ 66,7 milhões sob as premissas dadas, sendo viável. Um agente de sensibilidade pode recalcular o VPL rapidamente caso o preço do gás eleve o $CVU$ em $20\%$ (+42 R$/MWh), o que reduziria $FC$ em R$ 22,075 × 10⁶/ano e tornaria o VPL negativo (−R$ 101,2 milhões), justificando cláusula de repasse ou *hedge* de combustível antes do lance.

---

### Aprofundamento Metodológico e Perspectiva Sênior

Em sistemas hidrotérmicos reais de grande porte, o problema de despacho multi-estágio é acoplado no tempo pelos reservatórios e incerto nas afluências. A técnica clássica de solução é a **Programação Dinâmica Dual Estocástica (PDDE/SDDP)**, que aproxima a Função de Custo Futuro (FCF) por cortes de Benders lineares gerados iterativamente entre varreduras *forward* (simulação) e *backward* (otimização). Um erro sutil em implementações multi-agente é usar a mesma semente aleatória de afluências para calibrar os cortes e avaliar o risco do portfólio (*in-sample bias*); separe sempre o conjunto de cenários de otimização do conjunto *out-of-sample* de validação econômica.

### Atualização de Fronteira (Out–Dez 2026)

- **Eficiência de chamadas em *workflows* de planejamento (`arXiv:2611.12125v2`, 12 nov 2026):** em estudos com dezenas de cenários hidrológicos e térmicos, políticas controláveis de invocação de ferramentas (*CARE-PO*) evitam execuções redundantes de *solvers* de otimização quando o agente avalia sensibilidades próximas.

### Laboratório Prático (Google Colab)

Rode o despacho hidrotérmico via `scipy.optimize.linprog`, a extração do CMO (multiplicador dual) e a análise de VPL em [lab02_cap01_cap04_hidrotermica_ev_datacenter.ipynb](../../colab/lab02_cap01_cap04_hidrotermica_ev_datacenter.ipynb).

---

## 5. Boas Práticas, Limitações e Armadilhas

{: .warning }
> **Erro recorrente:** confundir preço de equilíbrio de leilão (receita fixa + CVU) com CMO instantâneo. O agente de mercado deve manter explícita a separação entre contratos de longo prazo (ACR/ACL) e liquidação de diferenças no mercado de curto prazo (PLD/CMO).

---

## 6. Exercícios Propostos

1. **(Conceitual)** Explique por que redes de transmissão e distribuição são classificadas como monopólios naturais e qual o papel da TUST/TUSD na alocação de custos de expansão.
2. **(Cálculo)** No Exemplo 1.1, suponha que a afluência suba e o valor da água caia para 80 R$/MWh, enquanto a demanda cai para $1\,050\text{ MW}$. Determine o novo despacho, o novo CMO e a redução no custo total horário.
3. **(Multi-Agente)** Desenhe em Mermaid o *handoff* entre um Agente de Gás Natural, um Agente Hidrotérmico e um Agente de Risco para recalcular o preço-teto de um lance em leilão caso o câmbio oscile $\pm 15\%$.
