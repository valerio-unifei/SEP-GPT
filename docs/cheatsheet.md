---
layout: default
title: "Cheatsheet de Equações e Contratos"
nav_order: 9
---

# Cheatsheet de Equações e Contratos de *Skills*

## 1. LLMs e Infraestrutura Local (Cap. 0)

- **Atenção escalada causal:** $\text{Attn}(\mathbf{Q},\mathbf{K},\mathbf{V}) = \text{softmax}\!\left(\frac{\mathbf{Q}\mathbf{K}^\top}{\sqrt{d_k}} + \mathbf{M}\right)\mathbf{V}$
- **VRAM pesos:** $\text{VRAM}_{\text{pesos}}\;[\text{GB}] \approx N_p[\text{B}] \cdot b[\text{B/parâm.}]$
- **VRAM *KV cache*:** $\text{VRAM}_{\text{KV}}\;[\text{GB}] = \frac{2 N_l n_{kv} d_h B L b_{kv}}{10^9}$

## 2. Planejamento e Mercado (Módulo I)

- **VPL:** $\text{VPL} = -I_0 + \sum_{t=1}^{N} \frac{FC_t}{(1+r)^t}$
- **Hidrelétrica:** $P_h = \eta_{\text{tot}}\rho g Q H_l$
- **Ciclo Combinado:** $\eta_{CC} = \eta_{TG} + (1-\eta_{TG})\eta_{HRSG}\eta_{TV}$
- **Eólica (Betz $C_{p,\max}=16/27$):** $P_w = \frac{1}{2}\rho_{ar} A v^3 C_p$
- **Data Center:** $P_{\text{DC}} = \text{PUE} \cdot P_{\text{TI}}$

## 3. Projeto de Rede, Estabilidade e Proteção (Módulo II)

- **Mudança de base $\text{pu}$:** $Z_{\text{pu, novo}} = Z_{\text{pu, velho}}\left(\frac{V_{\text{velho}}}{V_{\text{novo}}}\right)^2\left(\frac{S_{\text{novo}}}{S_{\text{velho}}}\right)$
- **SIL e flecha parabólica:** $Z_c = \sqrt{L/C}$, $\text{SIL} = V_{LL}^2/Z_c$, $f \approx w L_v^2/(8H)$
- **RoCoF:** $\left.\frac{df}{dt}\right|_{0^+} = \frac{f_0 \Delta P}{2 H_{\text{sist}} S_{\text{sist}}}$
- **Amortecimento modal:** $\zeta_i = \frac{-\sigma_i}{\sqrt{\sigma_i^2 + \omega_i^2}}$
- **Curva IEC 60255 NI:** $t = \text{TMS}\cdot \frac{0{,}14}{M^{0{,}02}-1}$
- **$\text{DHT}_V$ e GPR:** $\text{DHT}_V = \frac{\sqrt{\sum_{h=2}^H V_h^2}}{V_1}\cdot 100\%$, $\text{GPR} = I_g R_g$

## 4. Operação, Alarmes e Diagnóstico (Módulos III e IV)

- **WLS:** $(\mathbf{H}^\top\mathbf{R}^{-1}\mathbf{H})\Delta\mathbf{x} = \mathbf{H}^\top\mathbf{R}^{-1}(\mathbf{z}-\mathbf{h}(\mathbf{x}))$
- **Erro angular PTP ($60\text{ Hz}$):** $\Delta\theta = 360^\circ f_0 \Delta t$
- **Supressão de *alarm flood*:** $\eta_{\text{sup}} = (1 - |\mathcal{A}_{\text{exib}}|/|\mathcal{A}_{\text{bruto}}|)\cdot 100\%$
- **Localização de falta:** $d = \operatorname{Im}(\dot{V}_f/\dot{I}_f)/x_1$

## 5. Manutenção, Perdas e Resiliência (Módulo V)

- **Disponibilidade:** $A = \frac{\text{MTBF}}{\text{MTBF}+\text{MTTR}}$
- **Buller-Woodrow:** $F_p = 0{,}15 F_c + 0{,}85 F_c^2$
- **Perda de resiliência (trapezoide):** $\Phi = \int_{t_0}^{t_r}(R_0 - R(t))\,dt$
