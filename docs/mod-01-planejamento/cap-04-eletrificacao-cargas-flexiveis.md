---
layout: default
title: "4. Planejamento da Eletrificação da Demanda e Cargas Flexíveis"
parent: "Módulo I — Planejamento Energético, Mercado e Expansão Orquestrada"
nav_order: 4
---

# Capítulo 4 — Planejamento da Eletrificação da Demanda e Cargas Flexíveis

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo aborda o co-planejamento rede-carga diante do crescimento abrupto de novas cargas elétricas de alta potência e flexibilidade: frotas de veículos elétricos (**V1G/V2G**), ***data centers* de IA** e **eletrolisadores flexíveis** de hidrogênio verde.

---

## 2. Fundamentação Teórica e Arquitetura Multi-Agente

### 2.1 Veículos Elétricos (V1G e V2G)

- **V1G (recarga inteligente unidirecional):** modula a potência de carregamento $0 \le P_{EV,t} \le P_{\max}$ deslocando energia da ponta para a madrugada, garantindo o estado de carga desejado ($\text{SoC}_{\text{alvo}}$) na saída.
- **V2G (bidirecional):** permite injeção na rede ($-P_{\text{desc}} \le P_{EV,t} \le P_{\text{chg}}$), prestando *peak shaving*, regulação de tensão e serviços ancilares, sujeito ao custo de degradação cíclica da bateria.

### 2.2 *Data Centers* de IA e Eletrolisadores Flexíveis

*Data centers* de treinamento de IA apresentam blocos de dezenas a centenas de MW com alta taxa de rampa, fator de carga elevado ($>85\%$) e baixa tolerância a interrupções, exigindo reforços de transmissão ou geração dedicada (*co-location*) e refrigeração eficiente (métrica **PUE** — *Power Usage Effectiveness* $= P_{\text{total}} / P_{\text{TI}}$).

Eletrolisadores (PEM/alcalinos), por sua vez, atuam como **cargas despacháveis**: o consumo específico típico situa-se em torno de $e_{\text{H}_2} \approx 50\text{–}55\text{ kWh/kg H}_2$, permitindo absorver excedentes renováveis (*curtailment* zero) mediante negociação temporal/espacial.

### 2.3 Arquitetura Multi-Agente de Negociação de Flexibilidade

O orquestrador negocia envelopes de potência ativa/reativa (contratos dinâmicos) entre o **Agente da Rede (DSO/TSO)** e os **Agentes de Carga** (Agregador EV, Operador de Data Center e Planta $\text{H}_2$), buscando *peak shaving* sem violar limites térmicos de transformadores.

---

## 3. Diagrama em Blocos — Co-Planejamento Rede-Carga

```mermaid
flowchart LR
    A["Restrições de Rede\n(S_max trafo, perfil tensão)"] --> B["Agente Coordenador\nNegociação Espacial/Temporal"]
    C["Agente Frota V1G/V2G\n(SoC alvo, janelas)"] <-->|Preços / Envelope kW| B
    D["Agente Data Center IA\n(PUE, cargas deferíveis)"] <-->|Preços / Envelope MW| B
    E["Agente Eletrolisador H₂\n(Preço alvo, estoque)"] <-->|Preços / Envelope MW| B
    B --> F["Skill: Perfil Agregado\nPeak Shaving + Verificação PF"]
    F --> G{"Portão HITL\nPlanejamento DSO/TSO"}
```

---

## 4. Exemplos Práticos e Numéricos Resolvidos

### Exemplo 4.1 (Aplicação Fundamental) — *Peak Shaving* com Recarga V1G em Alimentador

**Enunciado:** Um transformador de distribuição de $2{,}5\text{ MVA}$ (fator de potência $\text{FP} = 0{,}92$, limite ativo $P_{\max} = 2\,300\text{ kW}$) atende uma carga residencial com pico noturno de $1\,950\text{ kW}$ das $18\text{h}$ às $21\text{h}$ e vale de $900\text{ kW}$ das $01\text{h}$ às $05\text{h}$. Uma frota de $100$ veículos elétricos conecta-se às $18\text{h}$ precisando repor $E_i = 20\text{ kWh}$ cada ($2\,000\text{ kWh}$ no total) com carregadores de $7{,}0\text{ kW}$. Compare o carregamento não gerenciado (imediato às $18\text{h}$) com o agendamento V1G entre $01\text{h}$ e $05\text{h}$.

**Resolução passo a passo:**

1. **Cenário sem coordenação (todos carregam às $18\text{h}$):**
   - Demanda EV instantânea: $P_{EV} = 100 \times 7{,}0 = 700\text{ kW}$.
   - Pico total no transformador: $P_{\text{pico}} = 1\,950 + 700 = 2\,650\text{ kW}$.
   - Sobrecarga ativa: $2\,650 - 2\,300 = +350\text{ kW}$ ($+15{,}2\%$ acima da capacidade nominal!).

2. **Cenário com coordenação V1G (janela $01\text{h}$–$05\text{h}$, duração $4\text{ h}$):**
   - Potência média necessária pela frota: $P_{EV,\text{V1G}} = 2\,000 / 4 = 500\text{ kW}$ ($5{,}0\text{ kW/veículo}$, respeitando o limite de $7{,}0\text{ kW}$).
   - Carga total na madrugada: $P_{\text{vale+EV}} = 900 + 500 = 1\,400\text{ kW} \ll 2\,300\text{ kW}$.

**Interpretação:** a simples orquestração V1G elimina $350\text{ kW}$ de sobrecarga e adia a troca do transformador sem necessidade de descarga bidirecional (V2G) ou degradação extra de baterias.

---

### Exemplo 4.2 (Aplicação Realista / Projeto) — Co-Planejamento de *Data Center* de IA e Eletrolisador Flexível

**Enunciado:** Um *data center* de IA planeja instalar $P_{\text{TI}} = 40\text{ MW}$ de carga de servidores com $\text{PUE} = 1{,}25$ em um nó industrial próximo a um parque eólico de $120\text{ MW}$ cujo limite de exportação na linha de transmissão é $P_{\text{LT}} = 90\text{ MW}$. Adicionalmente, uma planta de hidrogênio verde com consumo específico $e_{\text{H}_2} = 52\text{ kWh/kg}$ avalia instalar eletrolisadores para absorver o excedente residual. (a) Determine a potência elétrica total do *data center*. (b) Durante uma hora de geração eólica plena ($120\text{ MW}$), quanta potência permanece excedente após suprir o *data center* e quanto $\text{H}_2$ pode ser produzido se toda essa sobra for convertida em $\text{H}_2$?

**Resolução passo a passo:**

1. **Potência total do *data center* (incluindo refrigeração e perdas auxiliares):**

$$P_{\text{DC}} = \text{PUE} \times P_{\text{TI}} = 1{,}25 \times 40 = 50{,}0\text{ MW}$$

2. **Potência eólica excedente após atender o *data center* (supondo atendimento local integral antes da linha):**

$$P_{\text{disp, rede}} = 120{,}0 - 50{,}0 = 70{,}0\text{ MW}$$

Como $70{,}0\text{ MW} < 90{,}0\text{ MW}$ (limite da linha), não há *curtailment* nessa condição! Agora suponha que o *data center* reduza sua carga deferível (treinamento em lote) para $P_{\text{DC}} = 18\text{ MW}$ durante uma tarifa alta, deixando $120 - 18 = 102\text{ MW}$ disponíveis: o excedente acima da linha passa a ser:

$$P_{\text{exc}} = 102{,}0 - 90{,}0 = 12{,}0\text{ MW}$$

3. **Produção horária de hidrogênio verde com $12{,}0\text{ MW}$ ($12\,000\text{ kWh}$ em $1\text{ h}$):**

$$m_{\text{H}_2} = \frac{12\,000\text{ kWh}}{52\text{ kWh/kg}} \approx 230{,}8\text{ kg H}_2/\text{h}$$

**Interpretação:** o co-planejamento espacial e temporal entre geração renovável, *data center* de IA e eletrolisador flexível transforma potenciais gargalos de transmissão em receita produtiva e reduz o custo global de expansão da rede.

---

![Efeito do Peak Shaving V1G em Transformador](../../assets/images/fig-10-peak-shaving-v1g.svg)

### Aprofundamento Metodológico e Perspectiva Sênior

Com a expansão acelerada de **cargas de treinamento e inferência de IA**, o planejamento deixa de tratar a demanda como exógena e inelástica. Cargas computacionais em *data centers* distribuídos possuem flexibilidade **espacial** (rotear lotes de tokens ou *jobs* entre regiões com menor congestionamento ou maior sobra renovável) e **temporal** (postergar inferência não crítica), além de possuírem bancos de UPS/BESS de grande porte que podem cooperar com a rede.

### Atualização de Fronteira (Out–Dez 2026)

- **FPO consciente de inferência de IA (`arXiv:2611.19125`, 14 nov 2026):** o conceito *AI Inference-Aware Optimal Power Flow* converte requisitos de tokens em flexibilidade elétrica coordenada com o fluxo de potência ótimo, reduzindo custos de atendimento crescente de *data centers* no sistema PJM em comparação ao roteamento baseado apenas em preço local ou computação.
- **Data centers de IA *Grid-Forming* (`arXiv:2611.18428v2`, 23 nov 2026):** propõe controle *dual GFM* (no GSC e no LSC) unindo flexibilidade da carga de TI e armazenamento UPS para sustentar a rede em distúrbios.

### Laboratório Prático (Google Colab)

Teste o algoritmo de *peak shaving* V1G e o acoplamento *data center* IA + eletrolisador em [lab02_cap01_cap04_hidrotermica_ev_datacenter.ipynb](../../colab/lab02_cap01_cap04_hidrotermica_ev_datacenter.ipynb).

---

## 5. Boas Práticas, Limitações e Armadilhas

{: .important }
> **Sincronismo de pico:** deslocar 100% da frota EV para um único horário fixo (ex.: exatamente às $00\text{h}00$) gera um "pico secundário" artificial (*rebound peak*). O agente agregador deve escalonar os inícios de recarga via otimização ou aleatorização controlada.

---

## 6. Exercícios Propostos

1. **(Conceitual)** Quais sinais de preço ou contratos de flexibilidade permitem que *data centers* de IA e eletrolisadores prestem alívio de congestionamento sem comprometer seus SLAs?
2. **(Cálculo)** No Exemplo 4.1, suponha que a frota cresça para $180$ veículos com $20\text{ kWh}$ cada, mantendo a mesma janela de $01\text{h}$–$05\text{h}$. Verifique se a carga total na madrugada excede o limite ativo de $2\,300\text{ kW}$ e calcule a duração mínima da janela para evitar sobrecarga.
3. **(Multi-Agente)** Modele um protocolo de negociação simples (em 3 rodadas) entre o Agente DSO e 3 Agentes de Carga Flexível para respeitar um limite térmico de subestação.
