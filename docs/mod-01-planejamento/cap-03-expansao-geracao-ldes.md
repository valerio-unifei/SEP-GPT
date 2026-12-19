---
layout: default
title: "3. Expansão de Geração, Cascata Hidráulica, Térmica, Renováveis e LDES"
parent: "Módulo I — Planejamento Energético, Mercado e Expansão Orquestrada"
nav_order: 3
---

# Capítulo 3 — Expansão de Geração, Cascata Hidráulica, Térmica, Renováveis e LDES

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo reúne os princípios físicos de conversão energética em múltiplas fontes e os integra em uma **orquestração multi-horizonte** entre agentes de bacia hidrográfica, despacho térmico, previsibilidade renovável e armazenamento de longa duração (**LDES**):

- **Hidrelétrica:** arranjos, obras civis, seleção de turbinas **Francis, Kaplan e Pelton**, hidrologia e motorização.
- **Térmica e Cogeração:** ciclos **Rankine**, **Brayton**, ciclo combinado (CCGT), caldeira de recuperação (**HRSG**), cogeração e **exergoeconomia**.
- **Renováveis:** **biomassa**, **eólica (limite de Betz)**, **CSP**, **solar FV** (curvas $I\text{–}V/P\text{–}V$ e MPPT), **geotermia**, **oceânica** e $\text{H}_2$.
- **Nuclear e LDES:** fissão, **PWR/BWR**, **SMRs**, bombeamento reversível (**UHR**), **CAES**, armazenamento térmico e $\text{H}_2/\text{NH}_3$ verde.

---

## 2. Fundamentação Teórica e Equações de Base

### 2.1 Hidrelétricas e Seleção de Turbinas

A potência elétrica gerada por uma unidade hidrelétrica é:

$$P_h = \eta_{\text{tot}}\,\rho\,g\,Q\,H_l$$

onde $\eta_{\text{tot}} = \eta_{\text{hid}}\eta_{\text{turb}}\eta_{\text{ger}}$ é o rendimento global, $\rho = 1\,000\text{ kg/m}^3$, $g = 9{,}81\text{ m/s}^2$, $Q$ é a vazão turbinada ($\text{m}^3/\text{s}$) e $H_l$ é a queda líquida ($\text{m}$). A seleção do tipo de turbina guia-se pela queda e pela rotação específica: **Kaplan** (baixas quedas, grandes vazões), **Francis** (quedas médias/altas) e **Pelton** (muito altas quedas, baixas vazões).

### 2.2 Ciclos Térmicos e Ciclo Combinado (CCGT)

Em uma usina de ciclo combinado (Brayton + HRSG + Rankine), a eficiência térmica global combina a eficiência da turbina a gás ($\eta_{TG}$) e do ciclo a vapor ($\eta_{TV}$) alimentado pelo calor residual rejeitado $(1 - \eta_{TG})$:

$$\eta_{CC} = \eta_{TG} + (1 - \eta_{TG})\,\eta_{HRSG}\,\eta_{TV}$$

### 2.3 Eólica (Limite de Betz) e Solar Fotovoltaica (MPPT)

A potência extraível do vento em um rotor de área varrida $A = \pi R^2$ e densidade do ar $\rho_{ar}$ é limitada pelo coeficiente de potência de **Betz** ($C_{p,\max} = 16/27 \approx 0{,}593$):

$$P_w = \frac{1}{2}\,\rho_{ar}\,A\,v^3\,C_p$$

Na geração fotovoltaica, a curva $I\text{–}V$ segue o modelo de um diodo ($I = I_{ph} - I_0[\exp((V+IR_s)/nV_t) - 1] - (V+IR_s)/R_p$), enquanto algoritmos **MPPT** (*Maximum Power Point Tracking*, ex.: P&O ou condutância incremental) buscam $dP/dV = 0$ continuamente.

### 2.4 Nuclear (PWR/BWR/SMRs) e LDES

Reatores **PWR** (água pressurizada em dois laços) e **BWR** (água fervente em laço único) fornecem base firme de baixo carbono; **SMRs** (*Small Modular Reactors*, $\le 300\text{ MW}_e$) reduzem o tempo de obra via modularização. Para compensar variabilidade sazonal e multi-diária, sistemas **LDES** (UHR, CAES, armazenamento térmico em sais fundidos e vetor $\text{H}_2/\text{NH}_3$) acoplam horizontes de horas a meses.

---

## 3. Diagrama em Blocos — Orquestração Multi-Horizonte

```mermaid
flowchart LR
    A["Previsões Multi-Horizonte\nHidrologia, Vento, Irradiância"] --> B["Agente de Bacia\n(Cascata UHE / UHR)"]
    A --> C["Agente Renovável\n(Eólica / FV / CSP)"]
    A --> D["Agente Térmico/Nuclear\n(CCGT / SMR / Cogeração)"]
    B --> E["Orquestrador de Expansão\nSkill: PyPSA Multi-Estágio"]
    C --> E
    D --> E
    E <--> F["Agente LDES\n(CAES / Térmico / H₂-NH₃)"]
    E --> G{"Portão HITL\nEngenharia de Planejamento"}
```

---

## 4. Exemplos Práticos e Numéricos Resolvidos

### Exemplo 3.1 (Aplicação Fundamental) — Potência Hidrelétrica vs. Eólica (Limite de Betz)

**Enunciado:** (a) Calcule a potência elétrica gerada por uma turbina Francis com queda líquida $H_l = 85\text{ m}$, vazão $Q = 120\text{ m}^3/\text{s}$ e rendimento global $\eta_{\text{tot}} = 0{,}88$. (b) Calcule a potência máxima teórica (Betz) e a potência elétrica real ($C_p = 0{,}44$, $\eta_{\text{ele}} = 0{,}94$) de uma turbina eólica com raio de pá $R = 60\text{ m}$, densidade do ar $\rho_{ar} = 1{,}225\text{ kg/m}^3$ e vento $v = 10\text{ m/s}$.

**Resolução passo a passo:**

1. **Hidrelétrica (Francis):**

$$P_h = 0{,}88 \times 1\,000 \times 9{,}81 \times 120 \times 85 = 88\,054\,560\text{ W} \approx 88{,}05\text{ MW}$$

2. **Eólica — área varrida:**

$$A = \pi (60)^2 = 11\,309{,}73\text{ m}^2$$

3. **Potência disponível no vento ($P_{\text{vento}}$) e limite de Betz:**

$$P_{\text{vento}} = 0{,}5 \times 1{,}225 \times 11\,309{,}73 \times 10^3 = 6{,}927\text{ MW}$$

$$P_{\text{Betz}} = \frac{16}{27} \times 6{,}927 = 4{,}105\text{ MW}$$

4. **Potência elétrica real:**

$$P_{w,\text{el}} = 6{,}927 \times 0{,}44 \times 0{,}94 = 2{,}865\text{ MW}$$

**Interpretação:** uma única unidade hidrelétrica de médio porte equivale, em potência instantânea neste ponto de operação, a aproximadamente $31$ aerogeradores de $2{,}865\text{ MW}$ sob vento de $10\text{ m/s}$.

---

### Exemplo 3.2 (Aplicação Realista / Projeto) — Eficiência de Ciclo Combinado (CCGT) e Dimensionamento de UHR (LDES)

**Enunciado:** (a) Uma usina a gás em ciclo aberto tem eficiência $\eta_{TG} = 0{,}38$. Ao acoplar um HRSG com $\eta_{HRSG} = 0{,}85$ e um ciclo Rankine com $\eta_{TV} = 0{,}36$, determine a eficiência global do ciclo combinado ($\eta_{CC}$) e a economia percentual de combustível para uma mesma saída elétrica. (b) Deseja-se armazenar $E_{\text{util}} = 2\,400\text{ MWh}$ em uma Usina Hidrelétrica Reversível (UHR) com queda líquida média $H_l = 180\text{ m}$ e rendimento de geração $\eta_g = 0{,}87$. Qual é o volume útil necessário no reservatório superior?

**Resolução passo a passo:**

1. **Eficiência do ciclo combinado:**

$$\eta_{CC} = 0{,}38 + (1 - 0{,}38) \times 0{,}85 \times 0{,}36 = 0{,}38 + 0{,}18972 = 0{,}5697 \approx 57{,}0\%$$

2. **Redução relativa no consumo de combustível:**

$$\Delta \text{comb} = 1 - \frac{0{,}38}{0{,}5697} = 1 - 0{,}6670 = 33{,}3\%$$

3. **Volume útil da UHR:**
   Sabendo que $E_{\text{util}} = 2\,400\times 10^6\text{ Wh} = 8{,}64\times 10^{12}\text{ J}$:

$$V = \frac{E_{\text{util}}}{\eta_g\,\rho\,g\,H_l} = \frac{8{,}64\times 10^{12}}{0{,}87 \times 1\,000 \times 9{,}81 \times 180} = \frac{8{,}64\times 10^{12}}{1\,536\,246} = 5{,}624\times 10^6\text{ m}^3$$

**Interpretação:** o CCGT reduz em um terço o consumo específico de gás natural (e emissões de $\text{CO}_2$). Já a UHR exige $\approx 5{,}62\text{ milhões de m}^3$ para estocar $2{,}4\text{ GWh}$ ($400\text{ MW}$ por $6\text{ h}$), ilustrando o papel crucial de agentes GIS/topográficos no co-planejamento LDES.

---

![Curva de Potência Eólica e Limite de Betz](../../assets/images/fig-09-eolica-betz.svg)

### Aprofundamento Metodológico e Perspectiva Sênior

Ao modelar expansão de longo prazo acoplando cascatas hidráulicas, térmicas em ciclo combinado (CCGT), renováveis variáveis e LDES, a principal armadilha numérica é o **subdimensionamento temporal**. Médias mensais escondem rampas vespertinas solares (*duck curve*) e períodos de calmaria eólica multi-diários (*Dunkelflaute*), subestimando a necessidade real de LDES. Por isso, o agente de expansão deve usar **dias representativos extremos preservados** ou séries horárias completas para capturar o valor econômico do armazenamento sazonal e da flexibilidade térmica.

### Atualização de Fronteira (Out–Dez 2026)

- **Consistência de fonte e atributos em assistentes de rede (`arXiv:2611.20026v1`, 15 nov 2026):** sem metadados CIM/CGMES explícitos, LLMs confundiram unidades diesel/CHP e células a combustível com geração solar apenas por nomes ambíguos; ao impor a camada CIM, cortes de 50% em renováveis passam a atingir exclusivamente as unidades eólicas e FV corretas.

### Laboratório Prático (Google Colab)

Explore simulações de despacho e balanço de energia renovável em [lab02_cap01_cap04_hidrotermica_ev_datacenter.ipynb](../../colab/lab02_cap01_cap04_hidrotermica_ev_datacenter.ipynb).

---

## 5. Boas Práticas, Limitações e Armadilhas

{: .warning }
> **Armadilha de dimensionamento LDES:** ignorar o rendimento *round-trip* ($\eta_{RT} = \eta_{\text{bomba}} \cdot \eta_{\text{turb}} \approx 0{,}70\text{–}0{,}80$ em UHR e $0{,}30\text{–}0{,}45$ em $\text{H}_2$ verde via eletrólise + célula/turbina). O agente de expansão deve incluir o custo energético das perdas no balanço do `PyPSA`.

---

## 6. Exercícios Propostos

1. **(Conceitual)** Compare as vantagens e limitações de UHR, CAES e $\text{H}_2/\text{NH}_3$ verde para armazenamento sazonal (semanas a meses) em redes com alta penetração eólica e solar.
2. **(Cálculo)** Uma turbina eólica com $R = 45\text{ m}$ ($C_p = 0{,}42$, $\eta_{\text{ele}} = 0{,}95$, $\rho_{ar} = 1{,}225\text{ kg/m}^3$) opera com vento de $8\text{ m/s}$ e depois $12\text{ m/s}$. Calcule a potência elétrica em cada velocidade e verifique a relação cúbica $P \propto v^3$.
3. **(Multi-Agente)** Defina as mensagens JSON trocadas entre o Agente de Previsão Renovável e o Agente LDES para decidir entre verter energia eólica ou produzir hidrogênio verde durante uma madrugada de baixa carga.
