---
layout: default
title: "2. Governança Regulatória, Tarifação e Restrições de Expansão"
parent: "Módulo I — Planejamento Energético, Mercado e Expansão Orquestrada"
nav_order: 2
---

# Capítulo 2 — Governança Regulatória, Tarifação e Restrições de Expansão

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo modela a governança regulatória brasileira e seus impactos diretos sobre projetos de expansão e operação: **ONS** (Procedimentos de Rede), **PRODIST** (ANEEL), modalidades tarifárias **branca, verde e azul**, **bandeiras tarifárias**, contratos **CUST/CUSD**, viabilidade de acesso de **PV** (fotovoltaica) e auditoria de ***curtailment*** (*constrained-off*).

---

## 2. Fundamentação Teórica e Arquitetura Multi-Agente

### 2.1 Estrutura Tarifária Horossazonal e Bandeiras

Para consumidores do Grupo A (média/alta tensão), as tarifas horossazonais binômias refletem o custo marginal de potência (demanda em $\text{kW}$) e energia ($\text{kWh}$):

- **Tarifa Verde:** demanda contratada única ($\text{R\$/kW}$) para ponta e fora de ponta; energia diferenciada entre ponta ($T_{E,p}$) e fora de ponta ($T_{E,fp}$).
- **Tarifa Azul:** demandas contratadas e tarifas distintas tanto para ponta quanto para fora de ponta.
- **Tarifa Branca (Grupo B):** tarifa monômia ($\text{R\$/kWh}$) com três patamares horários (ponta, intermediário e fora de ponta), incentivando deslocamento de carga.
- **Bandeiras Tarifárias:** acréscimo mensal ($\text{R\$/kWh}$) que sinaliza o custo real de geração (verde = R\$ 0,00; amarela, vermelha patamar 1 e 2 conforme vigência regulatória).

### 2.2 Acesso à Rede (CUST/CUSD) e Auditoria de *Curtailment*

O **CUST** (Contrato de Uso do Sistema de Transmissão, junto ao ONS) e o **CUSD** (Contrato de Uso do Sistema de Distribuição, junto à distribuidora) definem os Montantes de Uso (**MUST/MUSD**), tolerâncias de ultrapassagem e responsabilidades.

No contexto de elevada penetração renovável (eólica/FV), ocorre o ***curtailment*** (*constrained-off*), quantificado pelo volume de energia frustrada entre a geração disponível estimada (vento/irradiância medida) e a geração efetivamente despachada:

$$E_{\text{curt}} = \int_{t_0}^{t_1} \max\!\left(0,\; P_{\text{disp}}(t) - P_{\text{verif}}(t)\right)\,dt$$

A auditoria regulatória classifica cada evento em três categorias típicas: (i) indisponibilidade externa (transmissão), (ii) confiabilidade elétrica (tensão/estabilidade/inércia) ou (iii) razão energética (excesso de oferta).

### 2.3 Arquitetura Multi-Agente de Conformidade Normativa

- **Agente RAG/Graph-RAG Normativo:** consulta artigos vigentes do PRODIST (Módulos 3 e 8), Procedimentos de Rede do ONS e resoluções ANEEL, sempre citando item e versão.
- **Agente de Tarifação:** compara enquadramentos Azul vs. Verde com *skill* determinística sobre a curva de carga de 12 meses.
- **Agente Auditor de *Curtailment*:** cruza séries de irradiância/vento, logs EMS/ONS e restrições de linha para segregar perdas por causa raiz.

---

## 3. Diagrama em Blocos — Teoria Aplicada à Prática

```mermaid
flowchart LR
    A["Curva de Carga / Geração\n+ Resoluções (RAG Normativo)"] --> B["Agente de Acesso\nVerifica CUST/CUSD e MUST"]
    B --> C["Agente Tarifário\nSkill: Comparativo Azul/Verde/Branca"]
    A --> D["Agente de Curtailment\nCruza P_disp vs P_verif"]
    C --> E{"Portão HITL\nEngenheiro Regulatório"}
    D --> E
    E -->|Validado| F["Parecer de Enquadramento /\nContestação de Curtailment"]
```

---

## 4. Exemplos Práticos e Numéricos Resolvidos

### Exemplo 2.1 (Aplicação Fundamental) — Enquadramento Tarifário: Verde vs. Azul

**Enunciado:** Uma indústria conectada em $13{,}8\text{ kV}$ apresenta demanda medida estável de $D_p = 400\text{ kW}$ na ponta e $D_{fp} = 450\text{ kW}$ fora de ponta, com consumo mensal de $E_p = 22\,000\text{ kWh}$ na ponta e $E_{fp} = 180\,000\text{ kWh}$ fora de ponta. Considere as seguintes tarifas ilustrativas (sem impostos):
- **Verde:** $T_{D} = 28{,}00\text{ R\$/kW}$; $T_{E,p} = 1{,}45\text{ R\$/kWh}$; $T_{E,fp} = 0{,}36\text{ R\$/kWh}$.
- **Azul:** $T_{D,p} = 62{,}00\text{ R\$/kW}$; $T_{D,fp} = 26{,}00\text{ R\$/kW}$; $T_{E,p} = 0{,}58\text{ R\$/kWh}$; $T_{E,fp} = 0{,}36\text{ R\$/kWh}$.

Determine qual modalidade é mais econômica e a economia mensal.

**Resolução passo a passo:**

1. **Custo mensal na Tarifa Verde (demanda contratada única = $450\text{ kW}$):**

$$C_{\text{Verde}} = 450 \times 28{,}00 + 22\,000 \times 1{,}45 + 180\,000 \times 0{,}36$$

$$C_{\text{Verde}} = 12\,600 + 31\,900 + 64\,800 = \text{R\$ } 109\,300/\text{mês}$$

2. **Custo mensal na Tarifa Azul:**

$$C_{\text{Azul}} = (400 \times 62{,}00 + 450 \times 26{,}00) + (22\,000 \times 0{,}58 + 180\,000 \times 0{,}36)$$

$$C_{\text{Azul}} = (24\,800 + 11\,700) + (12\,760 + 64\,800) = 36\,500 + 77\,560 = \text{R\$ } 114\,060/\text{mês}$$

3. **Comparação:**

$$\Delta C = 114\,060 - 109\,300 = \text{R\$ } 4\,760/\text{mês}\; (4{,}17\% \text{ menor na Verde})$$

**Interpretação:** com consumo de ponta relativamente baixo ($E_p / D_p = 55\text{ h/mês}$), a modalidade **Verde** vence porque evita pagar uma demanda fixa elevada na ponta. Se o fator de utilização na ponta ultrapassasse o ponto de equilíbrio ($E_p^*$), a Tarifa Azul se tornaria vantajosa.

---

### Exemplo 2.2 (Aplicação Realista / Projeto) — Auditoria de *Curtailment* e Perda Financeira em Usina FV

**Enunciado:** Uma usina solar fotovoltaica de $50\text{ MW}$ AC sofre limitação de geração (*constrained-off*) por ordem do operador devido a restrição de escoamento em linha de $230\text{ kV}$ durante $4\text{ h}$ consecutivas no meio do dia. Os piranômetros calibrados e o modelo de referência indicam potência disponível média de $P_{\text{disp}} = 44{,}0\text{ MW}$, enquanto a geração verificada na medição de faturamento foi $P_{\text{verif}} = 26{,}5\text{ MW}$. Se o contrato no ACL remunera a energia a $P_c = 215\text{ R\$/MWh}$ e apenas eventos de indisponibilidade externa acima de uma franquia de $30\text{ MWh}$ no evento são ressarcíveis (valor ilustrativo), calcule: (a) a energia total cortada ($E_{\text{curt}}$), (b) a energia elegível a ressarcimento e (c) o impacto financeiro bruto.

**Resolução passo a passo:**

1. **Energia total frustrada (*curtailment*):**

$$E_{\text{curt}} = (44{,}0 - 26{,}5)\text{ MW} \times 4{,}0\text{ h} = 17{,}5 \times 4{,}0 = 70{,}0\text{ MWh}$$

2. **Energia elegível após franquia regulatória ilustrativa ($30\text{ MWh}$):**

$$E_{\text{elig}} = 70{,}0 - 30{,}0 = 40{,}0\text{ MWh}$$

3. **Impacto financeiro bruto total vs. ressarcível:**
   - Perda bruta total: $70{,}0 \times 215 = \text{R\$ } 15\,050{,}00$.
   - Parcela ressarcível: $40{,}0 \times 215 = \text{R\$ } 8\,600{,}00$.
   - Perda residual não coberta: $30{,}0 \times 215 = \text{R\$ } 6\,450{,}00$.

**Interpretação:** em apenas $4\text{ h}$ de corte, o evento gera $70\text{ MWh}$ frustrados ($\text{R\$ } 15{,}05\text{ mil}$). Um agente auditor automatizado economiza horas de análise manual ao cruzar o código da ocorrência ONS/SCADA com as medições meteorológicas certificadas e montar o dossiê comprobatório.

---

![Ponto de Equilíbrio Tarifa Verde vs Azul](../../assets/images/fig-08-tarifa-verde-azul.svg)

### Aprofundamento Metodológico e Perspectiva Sênior

A auditoria regulatória de acesso (CUST/CUSD) e de *curtailment* falha quando o RAG recupera apenas trechos isolados de texto sem vínculos de topologia ou vigência. A prática recomendada em nível sênior é combinar **Graph-RAG normativo** (indexando relações `artigo -> altera -> artigo`, `data_vigencia` e `exceção`) com **regras determinísticas de verificação** sobre a série temporal de 15 minutos ou 1 hora, evitando que o agente misture regimes tarifários de exercícios distintos.

### Atualização de Fronteira (Out–Dez 2026)

- **Automação agêntica de estudos de conexão (`arXiv:2611.03534`, 02 nov 2026):** propõe um *framework* multi-agente para conduzir estudos automatizados de sistemas de potência e avaliação de acesso/conexão à rede (*grid connection assessment*), padronizando triagens de impacto antes do parecer humano final.

### Laboratório Prático (Google Colab)

Simule a curva de equilíbrio econômico entre Tarifa Verde e Tarifa Azul no notebook [lab02_cap01_cap04_hidrotermica_ev_datacenter.ipynb](../../colab/lab02_cap01_cap04_hidrotermica_ev_datacenter.ipynb).

---

## 5. Boas Práticas, Limitações e Armadilhas

{: .note }
> **RAG com vigência temporal:** resoluções regulatórias são atualizadas com frequência. Sempre indexe metadados de `data_vigencia` e `revogado: bool` no banco vetorial/grafo para impedir que o agente cite versões obsoletas do PRODIST ou dos Procedimentos de Rede.

---

## 6. Exercícios Propostos

1. **(Conceitual)** Diferencie claramente *curtailment* por indisponibilidade externa, por confiabilidade elétrica e por razão energética, explicando que sinais de rede cada um exige para auditoria.
2. **(Cálculo)** No Exemplo 2.1, mantendo as mesmas demandas ($D_p = 400\text{ kW}$, $D_{fp} = 450\text{ kW}$), determine o consumo mensal de ponta $E_p^*$ (em $\text{kWh}$) que torna as tarifas Verde e Azul exatamente empatadas.
3. **(Multi-Agente)** Especifique o contrato de entrada e saída (`pydantic`) de uma *skill* de cálculo de ultrapassagem de demanda contratada (MUSD/MUST), prevendo verificação automática de tolerância de $5\%$.
