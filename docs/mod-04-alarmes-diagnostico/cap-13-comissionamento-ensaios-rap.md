---
layout: default
title: "13. Comissionamento, Ensaios e Análise Pós-Falta (RAP)"
parent: "Módulo IV — Gerenciamento de Alarmes, Eventos e Diagnóstico"
nav_order: 3
---

# Capítulo 13 — Comissionamento, Ensaios e Análise Pós-Falta (RAP)

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo fecha o ciclo de eventos e entrega de subestações: ensaios de fábrica (**FAT**), ensaios em campo (**SAT**), **injeção secundária**, comissionamento de **TC/TP/disjuntores**, análise de registros **COMTRADE** (IEEE C37.111) e **SOE** (*Sequence of Events*), até a geração auditável do **Relatório de Análise de Perturbação (RAP)** por multi-agentes.

---

## 2. Fundamentação Teórica e Arquitetura Multi-Agente

### 2.1 Ensaios FAT/SAT e Localização de Falta por Impedância

Antes da energização, **FAT** (*Factory Acceptance Test*) valida lógica e hardware em fábrica, enquanto **SAT** (*Site Acceptance Test*) confirma fiação, polaridade de TC/TP, tempos de abertura de disjuntores e curvas de proteção via **injeção secundária**.

Após uma falta em linha, o registro **COMTRADE** (arquivos `.cfg` e `.dat`/`.cff`) fornece formas de onda de tensão e corrente amostradas. A estimativa simples de distância até a falta (modelo de fonte única) usa a razão da reatância medida:

$$d = \frac{\operatorname{Im}(\dot{V}_{\text{falta}} / \dot{I}_{\text{falta}})}{x_1}$$

onde $x_1$ é a reatância de sequência positiva por quilômetro ($\Omega/\text{km}$).

### 2.2 Pipeline Multi-Agente de Leitura Oscilográfica e RAP

- **Agente COMTRADE:** executa *skill* determinística em Python (`scipy.fft` / parser `.cfg/.dat`) para extrair fasores pré-falta/falta, duração da eliminação e distância estimada.
- **Agente Cronológico SOE:** ordena eventos com resolução de milissegundos verificando sincronismo temporal (GPS/PTP).
- **Agente Redator de RAP:** consolida evidências, gráficos e linha do tempo em um rascunho padronizado auditável, submetido ao **portão HITL** do engenheiro de proteção.

---

## 3. Diagrama em Blocos — Análise Pós-Falta e Rascunho de RAP

```mermaid
flowchart LR
    A["Arquivos COMTRADE\n(.cfg / .dat) + Log SOE"] --> B["Agente Oscilografia\nSkill: FFT + Fasores + d_falta"]
    A --> C["Agente Cronológico\nReconstrução SOE (ms)"]
    B & C --> D["Agente Redator RAP\nRAG: Modelo ONS / IEEE"]
    D --> E{"Portão HITL\nEng. de Proteção"}
    E -->|Validado| F["RAP Final Auditável\n+ Lições Aprendidas"]
```

---

## 4. Exemplos Práticos e Numéricos Resolvidos

### Exemplo 13.1 (Aplicação Fundamental) — Localização de Falta Trifásica a partir de COMTRADE

**Enunciado:** Uma linha de transmissão de $230\text{ kV}$ e comprimento $L = 120\text{ km}$ possui reatância de sequência positiva $x_1 = 0{,}48\;\Omega/\text{km}$. Do arquivo COMTRADE durante uma falta trifásica franca, a *skill* FFT extrai no lado primário os fasores $\dot{V}_f = 42{,}0\angle 10^\circ\text{ kV}$ (fase-neutro) e $\dot{I}_f = 1\,450\angle -72^\circ\text{ A}$. Estime a distância $d$ da subestação até o ponto de falta e verifique em que zona de proteção 21 ($Z_1 = 80\%$ da linha) ela ocorreu.

**Resolução passo a passo:**

1. **Impedância aparente medida pelo relé:**

$$\dot{Z}_m = \frac{42\,000\angle 10^\circ}{1\,450\angle -72^\circ} = 28{,}966\angle 82^\circ\;\Omega$$

2. **Parte imaginária (reatância medida):**

$$X_m = 28{,}966 \cdot \sin(82^\circ) = 28{,}966 \times 0{,}99027 = 28{,}684\;\Omega$$

3. **Distância estimada até a falta:**

$$d = \frac{28{,}684}{0{,}48} = 59{,}76\text{ km}$$

4. **Posição relativa na linha:**

$$\frac{59{,}76}{120} \times 100\% = 49{,}8\%$$

**Interpretação:** a falta ocorreu em aproximadamente $59{,}8\text{ km}$ ($49{,}8\%$ da linha), claramente dentro da **Zona 1** ($80\% = 96\text{ km}$), justificando atuação instantânea do relé 21.

---

### Exemplo 13.2 (Aplicação Realista / Projeto) — Auditoria de Tempo Total de Eliminação de Falta via SOE

**Enunciado:** O Agente Cronológico analisa um log SOE com carimbos de tempo sincronizados por PTP após um curto-circuito fase-terra:
- `14:22:08.112` — Partida da função 21 (Zona 1)
- `14:22:08.138` — Emissão de comando de *trip* para o disjuntor DJ-04
- `14:22:08.181` — Confirmação de abertura do polo (contato auxiliar 52a) e extinção de corrente no COMTRADE

Calcule: (a) o tempo de atuação do relé, (b) o tempo de abertura do disjuntor e (c) o tempo total de eliminação da falta, comparando com o critério ilustrativo de $100\text{ ms}$ ($6\text{ ciclos}$ em $60\text{ Hz}$).

**Resolução passo a passo:**

1. **Tempo de operação do relé:** $138 - 112 = 26\text{ ms}$.
2. **Tempo de abertura do disjuntor:** $181 - 138 = 43\text{ ms}$.
3. **Tempo total de eliminação da falta:**

$$T_{\text{elim}} = 181 - 112 = 69\text{ ms}\; (4{,}14\text{ ciclos em } 60\text{ Hz})$$

**Interpretação:** $69\text{ ms} < 100\text{ ms}$ — atuação **normal e dentro do desempenho esperado** tanto para o relé quanto para o disjuntor ($43\text{ ms}$ típicos de disjuntores SF6 em AT).

---

![Reconstrução Conceitual COMTRADE e SOE](../../assets/images/fig-17-comtrade-soe-falta.svg)

### Aprofundamento Metodológico e Perspectiva Sênior

Na análise oscilográfica pós-falta (RAP), algoritmos de janela deslizante baseados em DFT clássica sofrem atraso de um ciclo completo e erro transitório na presença de componente CC decrescente (fator $X/R$ elevado). Técnicas modernas combinam filtragem *mimic* ou estimação não linear (projeção variável) para identificar o instante exato de falta com precisão sub-ciclo, reduzindo o tempo de emissão do RAP de dias para minutos — sempre preservando a revisão formal HITL.

### Atualização de Fronteira (Out–Dez 2026)

- **Projeção variável guiada por Transformer (`arXiv:2611.03416v1`, 02 nov 2026):** propõe *Transformer-guided Variable Projection* para estimação rápida e precisa de fasores e instante de falta (*fault-time*), fortalecendo a base analítica de *skills* de leitura COMTRADE.

### Laboratório Prático (Google Colab)

Execute a localização de falta por impedância aparente estilo COMTRADE em [lab04_cap09_cap13_wls_alarm_flood_comtrade.ipynb](../../colab/lab04_cap09_cap13_wls_alarm_flood_comtrade.ipynb).

---

## 5. Boas Práticas, Limitações e Armadilhas

{: .note }
> **Cuidado com taxa de amostragem:** não misture no mesmo cálculo fasores extraídos de arquivos COMTRADE com taxas diferentes (ex.: $16$ vs. $256$ amostras/ciclo) nem ignore a relação de transformação (RTC/RTP) registrada no arquivo `.cfg`.

---

## 6. Exercícios Propostos

1. **(Conceitual)** Quais verificações essenciais um ensaio de injeção secundária no SAT cobre que o FAT não consegue garantir sozinho?
2. **(Cálculo)** No Exemplo 13.1, se a linha tivesse resistência de falta significativa deslocando o ângulo de $\dot{Z}_m$ para $55^\circ$ (mesmo módulo $28{,}966\;\Omega$), calcule a nova reatância $X_m$ e explique por que o método simples de fonte única sofre erro nesse cenário.
3. **(Multi-Agente)** Defina as seções obrigatórias (em Markdown) que o Agente Redator deve preencher no rascunho de RAP, destacando onde deve inserir o marcador de "Aguardando revisão do engenheiro responsável".
