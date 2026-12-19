---
layout: default
title: "11. Taxonomia, Supressão de Alarm Flood e Correlação Causal"
parent: "Módulo IV — Gerenciamento de Alarmes, Eventos e Diagnóstico"
nav_order: 1
---

# Capítulo 11 — Taxonomia, Supressão de *Alarm Flood* e Correlação Causal

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo aplica as normas **ISA 18.2** e **EEMUA 191** a centros de controle (**SCADA/EMS, ADMS, VPP**) utilizando grafos causais de topologia + telemetria para suprimir ***alarm floods***, agrupar alarmes secundários, priorizar ações dinamicamente e mitigar riscos de ***prompt injection*** em descrições textuais de eventos.

---

## 2. Fundamentação Teórica e Arquitetura Multi-Agente

### 2.1 Estado, Evento, Alarme e Métricas de *Alarm Flood*

- **Estado:** condição persistente de um equipamento (ex.: disjuntor `ABERTO`, modo `REMOTO`).
- **Evento:** mudança discreta registrada no SOE que **não** exige intervenção imediata do operador.
- **Alarme:** indicação audível/visual de condição anormal que **requer resposta oportuna** do operador.

Segundo **ISA 18.2 / EEMUA 191**, considera-se em ***alarm flood*** o intervalo de $10$ minutos com **mais de 10 alarmes por posição de operador** ($\ge 1$ alarme/min). A meta em regime estável é de no máximo $1$ a $2$ alarmes por $10$ min ($\le 6$–$12$/hora).

### 2.2 Correlação Causal via Grafo Topológico e Taxa de Supressão

Dado um conjunto bruto de alarmes $\mathcal{A}$ dentro de uma janela $\Delta t$, um grafo direcionado $G = (\mathcal{V}, \mathcal{E})$ construído a partir da topologia elétrica (CIM/GIS) identifica os nós-raiz ($r \in \mathcal{R}$, ex.: *trip* de disjuntor de barra ou linha principal) e agrupa alarmes consequentes (subtensão em barras a jusante, perda de comunicação de religadores, partida de proteção secundária). A **taxa de supressão (compressão)** é:

$$\eta_{\text{sup}} = \left(1 - \frac{|\mathcal{A}_{\text{exibidos}}|}{|\mathcal{A}_{\text{brutos}}|}\right) \times 100\%$$

### 2.3 Mitigação de *Prompt Injection* em Descrições de Eventos

Descrições livres de alarmes, notas de manutenção ou campos texto de protocolos legados podem conter instruções maliciosas ou sequências que desviam o agente (*indirect prompt injection*). A defesa exige: (i) sanitização e delimitação estrita dos dados como *untrusted payload* JSON, (ii) separação entre parser determinístico e LLM, e (iii) proibição de execução direta de ferramentas com base apenas em texto livre.

---

## 3. Diagrama em Blocos — Supressão de *Alarm Flood* e Grafo Causal

```mermaid
flowchart LR
    A["Fluxo Bruto SCADA/SOE\n(estado/evento/alarme)"] --> B["Sanitizador Anti-Injection\nSchema JSON estrito"]
    B --> C["Agente Topológico Causal\nGrafo CIM/GIS + Janela Δt"]
    C -->|Alarme-raiz + Cluster\nsecundário| D["Agente Priorizador\nISA 18.2 / EEMUA 191"]
    D --> E{"Portão HITL\nOperador de Turno"}
    E -->|Resumo priorizado| F["Console ADMS/EMS\n(Sem perda do log bruto)"]
```

---

## 4. Exemplos Práticos e Numéricos Resolvidos

### Exemplo 11.1 (Aplicação Fundamental) — Classificação de *Alarm Flood* e Taxa de Supressão

**Enunciado:** Durante um temporal, uma posição de operador ADMS recebe $140$ alarmes em uma janela de $10\text{ min}$. Um motor causal multi-agente agrupa os alarmes secundários (subtensão, falha de medição AMI, *watchdog*) sob apenas $7$ alarmes-raiz independentes (quedas de alimentador e *trips* de disjuntor). Calcule: (a) a taxa bruta por $10\text{ min}$ e verifique o critério ISA 18.2, (b) a taxa após correlação causal e (c) a taxa de supressão $\eta_{\text{sup}}$.

**Resolução passo a passo:**

1. **Taxa bruta:** $140\text{ alarmes} / 10\text{ min} = 14{,}0\text{ alarmes/min}$. Como $140 > 10$, a sala está em ***alarm flood* severo** ($14\times$ o limiar).
2. **Taxa consolidada após grafo causal:** $7\text{ alarmes-raiz} / 10\text{ min} = 0{,}7\text{ alarmes/min}$ (**abaixo** do limiar de *flood*).
3. **Taxa de supressão:**

$$\eta_{\text{sup}} = \left(1 - \frac{7}{140}\right) \times 100\% = (1 - 0{,}05) \times 100\% = 95{,}0\%$$

**Interpretação:** os $133$ alarmes secundários **não são apagados** do histórico auditável — eles são colapsados em um *card* expansível abaixo do seu alarme-raiz, devolvendo capacidade cognitiva ao operador para recompor a rede com segurança.

---

### Exemplo 11.2 (Aplicação Realista / Projeto) — Priorização Dinâmica por Matriz Consequência × Urgência

**Enunciado:** Um agente precisa ranquear simultaneamente três alarmes-raiz durante uma contingência usando um escore ponderado $S = 0{,}45 \cdot I_{\text{carga}} + 0{,}35 \cdot U_{\text{tempo}} + 0{,}20 \cdot R_{\text{seg}}$ (notas normalizadas de $0$ a $10$, onde $I_{\text{carga}}$ = impacto em carga/clientes, $U_{\text{tempo}}$ = urgência temporal e $R_{\text{seg}}$ = risco à segurança/ativo):
- **A1** (Falta permanente em alimentador hospitalar): $I=9$, $U=10$, $R=8$.
- **A2** (Alerta de temperatura de óleo em transformador reserva a $75\%$): $I=2$, $U=4$, $R=7$.
- **A3** (Perda de canal secundário de telecomunicação sem perda de carga): $I=1$, $U=3$, $R=2$.

Calcule os escores e defina a ordem de apresentação.

**Resolução passo a passo:**

- $S(A1) = 0{,}45(9) + 0{,}35(10) + 0{,}20(8) = 4{,}05 + 3{,}50 + 1{,}60 = \mathbf{9{,}15}$ (Crítico / P1)
- $S(A2) = 0{,}45(2) + 0{,}35(4) + 0{,}20(7) = 0{,}90 + 1{,}40 + 1{,}40 = \mathbf{3{,}70}$ (Médio / P2)
- $S(A3) = 0{,}45(1) + 0{,}35(3) + 0{,}20(2) = 0{,}45 + 1{,}05 + 0{,}40 = \mathbf{1{,}90}$ (Baixo / P3)

**Interpretação:** o escore determinístico garante que **A1** ocupe imediatamente o topo do console, enquanto **A2** e **A3** ficam visíveis em prioridades distintas sem depender da subjetividade do LLM.

---

![Compressão de Alarm Flood ISA 18.2](../../assets/images/fig-15-alarm-flood-supressao.svg)

### Aprofundamento Metodológico e Perspectiva Sênior

Sistemas modernos de supressão de *alarm floods* não podem operar como "filtros caixa-preta" que silenciam alertas arbitrários. O padrão profissional exige **rastreabilidade causal reversível**: todo alarme secundário colapsado mantém um ponteiro explícito ao seu alarme-raiz e ao *timestamp* SOE original. Em relação à segurança de LLMs, trate *toda* string vinda de relés, ordens de serviço ou SCADA como **entrada não confiável (*untrusted payload*)**, garantindo que ela nunca seja concatenada diretamente como instrução de sistema.

### Atualização de Fronteira (Out–Dez 2026)

- **Grounding topológico em assistentes de operação (`arXiv:2611.20026v1`, 15 nov 2026):** confirma que agentes com acesso direto a uma camada CIM/CGMES identificam corretamente relações de conexão, fontes e estados normais de chaves (evitando falsas hipóteses causais em *alarm floods*).

### Laboratório Prático (Google Colab)

Teste o sanitizador anti-*prompt injection* e a métrica de supressão ISA 18.2 em [lab04_cap09_cap13_wls_alarm_flood_comtrade.ipynb](../../colab/lab04_cap09_cap13_wls_alarm_flood_comtrade.ipynb).

---

## 5. Boas Práticas, Limitações e Armadilhas

{: .warning }
> **Perigo de ocultação:** suprimir alarmes sem manter **rastreabilidade completa (log bruto + vínculo pai-filho)** viola boas práticas ISA 18.2. O operador deve sempre poder expandir qualquer agrupamento em um único clique.

---

## 6. Exercícios Propostos

1. **(Conceitual)** Explique a diferença entre *evento* e *alarme* e dê dois exemplos reais de eventos em subestações que não devem gerar alarme sonoro ao operador.
2. **(Cálculo)** Em uma janela de $10\text{ min}$, ocorreram $85$ alarmes brutos em um ADMS. Quantos alarmes-raiz máximos podem ser exibidos para atingir uma taxa de supressão mínima de $\eta_{\text{sup}} \ge 88\%$?
3. **(Segurança / LLM)** Descreva um exemplo de *indirect prompt injection* em um campo de texto livre de ordem de serviço SCADA e explique como o sanitizador determinístico deve neutralizá-lo.
