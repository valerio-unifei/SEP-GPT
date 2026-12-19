---
layout: default
title: "7. Engenharia Dinâmica, Baixa Inércia e Grid-Forming"
parent: "Módulo II — Projeto de Rede, Estabilidade, Proteção e Segurança"
nav_order: 3
---

# Capítulo 7 — Engenharia Dinâmica, Baixa Inércia e *Grid-Forming*

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo trata da dinâmica eletromecânica e eletromagnética do SEP moderno: **transformação de Park ($dq0$)**, **equação de oscilação (*swing equation*)**, **critério das áreas iguais**, **AVR e PSS**, sistemas **multimáquina (DAE)**, **autovalores**, **IBR (*Inverter-Based Resources*)**, curvas **$P\text{–}V$ e $Q\text{–}V$**, **RoCoF**, controle **GFL vs. GFM (*Grid-Forming*)**, **VSM (*Virtual Synchronous Machine*)**, **inércia sintética**, **BESS** e interações subsíncronas (**SSCI**).

---

## 2. Fundamentação Teórica e Arquitetura Multi-Agente

### 2.1 Equação de Oscilação e Taxa de Variação da Frequência (RoCoF)

Para uma máquina síncrona (ou equivalente do sistema) de constante de inércia $H$ ($\text{s}$), potência mecânica $P_m$ e elétrica $P_e$ ($\text{pu}$), frequência nominal $f_0$ ($\text{Hz}$):

$$\frac{2H}{\omega_0}\frac{d^2\delta}{dt^2} = P_m - P_e \qquad \text{e} \qquad \text{RoCoF} = \left.\frac{df}{dt}\right|_{t=0^+} = \frac{f_0\,\Delta P}{2\,H_{\text{sist}}\,S_{\text{sist}}}$$

onde $\Delta P = P_m - P_e$ é o desbalanço súbito (ex.: perda de uma grande unidade geradora). À medida que geradores síncronos são substituídos por inversores **GFL** (*Grid-Following*, que usam PLL para seguir a rede sem prover inércia natural), $H_{\text{sist}}$ cai e o $|\text{RoCoF}|$ sobe rapidamente, podendo disparar relés ANSI 81R.

### 2.2 Estabilidade de Pequenos Sinais, Curvas $P\text{–}V$ e *Grid-Forming* (GFM)

A linearização das equações diferenciais-algébricas (DAE) ao redor do ponto de operação produz autovalores $\lambda_i = \sigma_i \pm j\omega_i$, com taxa de amortecimento:

$$\zeta_i = \frac{-\sigma_i}{\sqrt{\sigma_i^2 + \omega_i^2}}$$

Modos eletromecânicos exigem tipicamente $\zeta_i \ge 5\%$ (melhorados por **PSS**). Inversores **GFM** (especialmente com BESS via **VSM** ou *droop*) impõem diretamente magnitude de tensão e frequência interna, fornecendo inércia sintética instantânea e amortecendo oscilações sem depender de PLL em redes fracas (baixo SCR).

### 2.3 Orquestração Multi-Agente de Estabilidade

- **Agente de Triagem Modal:** executa análise de autovalores e identifica modos mal amortecidos ($\zeta < 5\%$) ou risco de **SSCI**.
- **Agente de Margem $P\text{–}V/Q\text{–}V$:** calcula a distância até o ponto de colapso de tensão.
- **Agente de Sintonia Assistida:** sugere ganhos de AVR/PSS/VSM e valida obrigatoriamente em simulação no domínio do tempo antes do portão HITL.

---

## 3. Diagrama em Blocos — Triagem Modal e Validação Dinâmica

```mermaid
flowchart LR
    A["Modelo DAE / PSS-E / Simulink\n+ Ponto de Operação"] --> B["Agente Modal\nSkill: Autovalores e ζ"]
    A --> C["Agente Estabilidade Tensão\nSkill: Curvas P-V / Q-V"]
    B & C -->|Modos críticos\nou margem baixa| D["Agente de Sintonia\nAjuste AVR / PSS / GFM-VSM"]
    D -->|Simulação no tempo\nRoCoF e Overshoot| E{"Critérios Atendidos?\n(ζ ≥ 5%, |RoCoF| ≤ lim)"}
    E -->|Não| D
    E -->|Sim| F{"Portão HITL\nEngenheiro de Estabilidade"}
```

![Curvas P-V e Efeito da Compensação Reativa](../../assets/images/fig-03-curva-pv-qv-estabilidade.svg)

---

## 4. Exemplos Práticos e Numéricos Resolvidos

### Exemplo 7.1 (Aplicação Fundamental) — Cálculo de RoCoF sob Baixa Inércia e Mitigação com BESS/GFM

**Enunciado:** Um subsistema de $60\text{ Hz}$ e capacidade síncrona total $S_{\text{sist}} = 5\,000\text{ MVA}$ sofre a perda súbita de uma unidade de $300\text{ MW}$ ($\Delta P = -300\text{ MW}$). Compare o $|\text{RoCoF}|$ inicial em dois cenários: (a) cenário tradicional com inércia média $H_a = 4{,}5\text{ s}$; (b) cenário de alta penetração GFL com $H_b = 2{,}0\text{ s}$. Verifique se o limite máximo ilustrativo de $0{,}5\text{ Hz/s}$ é violado.

**Resolução passo a passo:**

1. **Cenário (a) — Inércia alta ($H_a = 4{,}5\text{ s}$):**

$$\text{RoCoF}_a = \frac{60 \times (-300)}{2 \times 4{,}5 \times 5\,000} = \frac{-18\,000}{45\,000} = -0{,}40\text{ Hz/s}$$

2. **Cenário (b) — Baixa inércia ($H_b = 2{,}0\text{ s}$):**

$$\text{RoCoF}_b = \frac{60 \times (-300)}{2 \times 2{,}0 \times 5\,000} = \frac{-18\,000}{20\,000} = -0{,}90\text{ Hz/s}$$

**Interpretação:** com a queda de inércia de $4{,}5\text{ s}$ para $2{,}0\text{ s}$, o $|\text{RoCoF}|$ salta para $0{,}90\text{ Hz/s}$ — **violando** o limite ilustrativo de $0{,}5\text{ Hz/s}$ e arriscando desligamento em cascata (*mass tripping*) por relés 81R. Adicionar inércia sintética via BESS em modo **GFM/VSM** equivalente a $+2{,}0\text{ s}$ ($H_{\text{tot}} = 4{,}0\text{ s}$) traria o RoCoF para $-0{,}45\text{ Hz/s}$.

---

### Exemplo 7.2 (Aplicação Realista / Projeto) — Taxa de Amortecimento Modal ($\zeta$) de Autovalor Eletromecânico

**Enunciado:** O Agente de Triagem Modal extrai dois pares de autovalores complexos conjugados de um sistema multimáquina antes e depois da sintonia assistida de um PSS:
- Sem PSS: $\lambda_1 = -0{,}18 \pm j4{,}50\text{ rad/s}$
- Com PSS: $\lambda_2 = -0{,}62 \pm j4{,}60\text{ rad/s}$

Calcule a frequência natural de oscilação (em $\text{Hz}$) e a taxa de amortecimento ($\zeta$) em cada caso, verificando o atendimento ao critério de projeto $\zeta \ge 5\%$.

**Resolução passo a passo:**

1. **Sem PSS ($\lambda_1 = -0{,}18 \pm j4{,}50$):**
   - Frequência oscilatória: $f_1 = \frac{4{,}50}{2\pi} = 0{,}716\text{ Hz}$ (típica de modo interárea).
   - Módulo: $|\lambda_1| = \sqrt{(-0{,}18)^2 + 4{,}50^2} = \sqrt{0{,}0324 + 20{,}25} = 4{,}5036\text{ rad/s}$.
   - Amortecimento: $\zeta_1 = \frac{0{,}18}{4{,}5036} = 0{,}0400 = 4{,}0\%$ (**abaixo** da meta de $5\%$).

2. **Com PSS ($\lambda_2 = -0{,}62 \pm j4{,}60$):**
   - Frequência oscilatória: $f_2 = \frac{4{,}60}{2\pi} = 0{,}732\text{ Hz}$.
   - Módulo: $|\lambda_2| = \sqrt{(-0{,}62)^2 + 4{,}60^2} = \sqrt{0{,}3844 + 21{,}16} = 4{,}6416\text{ rad/s}$.
   - Amortecimento: $\zeta_2 = \frac{0{,}62}{4{,}6416} = 0{,}1336 = 13{,}4\%$ (**atende** com ampla margem).

**Interpretação:** a ação do PSS desloca o autovalor para a esquerda no plano complexo, triplicando o amortecimento do modo interárea ($4{,}0\% \rightarrow 13{,}4\%$) sem alterar significativamente sua frequência.

---

### Aprofundamento Metodológico e Perspectiva Sênior

Em redes dominadas por recursos baseados em inversores (IBRs), a perda de inércia rotacional desloca o foco da estabilidade de ângulo de rotor clássico para a **estabilidade de sincronismo de conversores** e a **capacidade de corrente de curto-circuito transitória**. Um erro frequente em estudos de GFM/VSM é assumir que a fonte de tensão virtual é ideal; na prática, a saturação de corrente do IGBT em faltas próximas obriga a ativação de *virtual impedance* ou limitadores circulares, alterando rapidamente o amortecimento modal e a interação com o PLL de inversores GFL vizinhos.

### Atualização de Fronteira (Out–Dez 2026)

- **Controle *Grid-Forming* em *data centers* de IA (`arXiv:2611.18428v2`, 23 nov 2026):** propõe esquema **dual GFM** aplicado ao conversor lado rede (GSC) e lado carga (LSC), alavancando UPS e flexibilidade da carga de TI para dar suporte ativo de frequência e tensão em eventos severos.
- **Controle robusto $\mathcal{H}_\infty$ *Grid-Forming* em microrredes CC (`arXiv:2611.26827`, 19 nov 2026):** formula síntese $\mathcal{H}_\infty$ no domínio da frequência para assegurar amortecimento robusto sob variações de carga e incertezas paramétricas.

### Laboratório Prático (Google Colab)

Avalie RoCoF sob baixa inércia e amortecimento modal ($\zeta$) no notebook [lab03_cap06_cap08_dlr_rocof_protecao.ipynb](../../colab/lab03_cap06_cap08_dlr_rocof_protecao.ipynb).

---

## 5. Boas Práticas, Limitações e Armadilhas

{: .important }
> **Banda morta e saturação do BESS:** inversores GFM não possuem rotor físico; se o estado de carga ($\text{SoC}$) estiver próximo de $0\%$ ou $100\%$, ou se a corrente atingir o limite térmico do IGBT ($I_{\max} \approx 1{,}1\text{–}1{,}2\text{ pu}$), a inércia sintética desaparece. Modelos de simulação devem sempre incluir saturação de corrente!

---

## 6. Exercícios Propostos

1. **(Conceitual)** Diferencie o princípio de operação de um inversor *Grid-Following* (GFL) e um *Grid-Forming* (GFM) durante um afundamento severo de tensão em uma rede com baixo SCR.
2. **(Cálculo)** No Exemplo 7.1, determine qual valor mínimo de inércia total equivalente $H_{\text{min}}$ (em segundos) mantém $|\text{RoCoF}| \le 0{,}50\text{ Hz/s}$ para a perda súbita de $300\text{ MW}$.
3. **(Multi-Agente)** Descreva o contrato de validação que o Agente de Sintonia deve impor para impedir que o ajuste do PSS piore a estabilidade de tensão ou excite modos locais de alta frequência.
