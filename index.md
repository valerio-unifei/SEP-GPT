---
layout: default
title: "Início — SEP-GPT"
nav_order: 1
permalink: /
---

# SEP-GPT: Agentes Inteligentes no Setor Elétrico
{: .fs-9 }

Engenharia de sistemas orientada a **multi-agentes e orquestração** em todo o ciclo de vida do Sistema Elétrico de Potência (SEP): do estudo de mercado e expansão de longo prazo até o projeto físico, a operação em tempo real, o tratamento de *alarm floods* e a recomposição pós-falta.
{: .fs-6 .fw-300 }

**Autores:** Carlos Henrique Valério de Moraes e Zulmar Soares Machado Jr — Universidade Federal de Itajubá (UNIFEI)

![Capa do livro SEP-GPT: Agentes Inteligentes no Setor Elétrico](assets/images/capa-sep-gpt.jpg){: style="max-width: 480px; width: 100%; height: auto; display: block; margin: 1.5rem auto; border-radius: 8px; box-shadow: 0 4px 18px rgba(0,0,0,0.18);" }

---

## Filosofia da Obra

Em vez de tratar modelos de linguagem (LLMs) como substitutos de *solvers* numéricos, cada capítulo deste livro estabelece quatro pilares verificáveis de engenharia:

1. **Contratos de *skills* determinísticas:** esquemas tipados (`pydantic`) acoplados a motores físicos e matemáticos auditáveis (fluxo de potência, curto-circuito, despacho hidrotérmico, coordenação de proteção, DGA e oscilografia COMTRADE).
2. **Topologias de orquestração:** grafos de estado (`LangGraph`), *handoffs* especializados, *shadow mode*, execução paralela de contingências e consenso/auditoria entre agentes.
3. **Memória técnica:** recuperação aumentada por geração (RAG e Graph-RAG) sobre normas técnicas (ONS, ANEEL/PRODIST, IEEE, IEC, ABNT/NBR) e topologia georreferenciada (GIS).
4. **Portões HITL (*Human-in-the-Loop*) e segregação IT/OT:** bloqueios explícitos de aprovação humana em conformidade com o modelo Purdue e normas de cibersegurança OT (IEC 62351).


---

## Mapa Conceitual e Rastreabilidade do Livro

| Capítulo | Título | Conceitos / Assuntos Principais | Recursos Visuais | Exemplos e Exercícios |
| :--- | :--- | :--- | :--- | :--- |
| **Cap. 0** | [Fundamentos Computacionais, LLMs, Transformers GPT e Infraestrutura Local](docs/cap-00-fundamentos-llms-infra.html) | Pré-treinamento, SFT, atenção multi-cabeça, MoE, Python determinístico, quantização, VRAM, Ollama/vLLM, DMZ/Purdue | Diagrama Mermaid + Fig. 01 (SVG) | 2 exemplos numéricos + exercícios |
| **Cap. 1** | [Orquestração de Mercados, Leilões e Coordenação Hidrotérmica](docs/mod-01-planejamento/cap-01-mercados-leiloes-hidrotermica.html) | VPL, CMO, coordenação hidrotérmica, monopólio natural, TUST/TUSD, ACR/ACL, leilões, gás | Diagrama Mermaid + Fig. 02 (SVG) | 2 exemplos numéricos + exercícios |
| **Cap. 2** | [Governança Regulatória, Tarifação e Restrições de Expansão](docs/mod-01-planejamento/cap-02-governanca-regulatoria-tarifacao.html) | ONS, PRODIST, tarifa branca/verde/azul, bandeiras, CUST/CUSD, PV, *curtailment* | Diagrama Mermaid | 2 exemplos numéricos + exercícios |
| **Cap. 3** | [Expansão de Geração, Cascata Hidráulica, Térmica, Renováveis e LDES](docs/mod-01-planejamento/cap-03-expansao-geracao-ldes.html) | Francis/Kaplan/Pelton, Rankine/Brayton/CCGT, Betz, FV/MPPT, nuclear/SMR, CAES, H₂/NH₃ | Diagrama Mermaid | 2 exemplos numéricos + exercícios |
| **Cap. 4** | [Planejamento da Eletrificação da Demanda e Cargas Flexíveis](docs/mod-01-planejamento/cap-04-eletrificacao-cargas-flexiveis.html) | V1G/V2G, *data centers* de IA, eletrolisadores flexíveis, *peak shaving*, co-planejamento | Diagrama Mermaid | 2 exemplos numéricos + exercícios |
| **Cap. 5** | [Modelagem Matricial, Fluxo de Potência e Contingências no Projeto](docs/mod-02-projeto-rede/cap-05-modelagem-matricial-fluxo-contingencias.html) | Sistema pu, *Y*<sub>bus</sub>, *Z*<sub>bus</sub>, esparsidade, Newton-Raphson, FDLF, componentes simétricas, *N*−1 | Diagrama Mermaid | 2 exemplos numéricos + exercícios |
| **Cap. 6** | [Projeto de Linhas de Transmissão, Eletrônica de Potência e Compensação](docs/mod-02-projeto-rede/cap-06-linhas-eletronica-facts-hvdc.html) | *R, L, C*, efeito pelicular, flecha/catenária, corona, SLR/DLR, PWM, FACTS, HVDC (LCC/VSC) | Diagrama Mermaid | 2 exemplos numéricos + exercícios |
| **Cap. 7** | [Engenharia Dinâmica, Baixa Inércia e *Grid-Forming*](docs/mod-02-projeto-rede/cap-07-dinamica-baixa-inercia-gfm.html) | Park, oscilação, áreas iguais, AVR/PSS, DAE, autovalores, RoCoF, GFL vs. GFM, VSM, SSCI | Diagrama Mermaid + Fig. 03 (SVG) | 2 exemplos numéricos + exercícios |
| **Cap. 8** | [Coordenação de Proteções, QEE, Aterramento e *Arc Flash*](docs/mod-02-projeto-rede/cap-08-protecoes-qee-aterramento-arc-flash.html) | CTI, ANSI 87/21/50/51/67/78/81, anti-ilhamento, DHT<sub>V</sub>, VTCD, *flicker*, GPR, IEEE 1584, NR-10/LOTO | Diagrama Mermaid + Fig. 04 (SVG) | 2 exemplos numéricos + exercícios |
| **Cap. 9** | [EMS/DMS/SCADA Orquestrados, Estimação de Estado e FPO](docs/mod-03-operacao-ot/cap-09-ems-dms-scada-estimacao-fpo.html) | SCADA, WLS, detecção de erros grosseiros, despacho econômico, CAG, FPO, *shadow mode* | Diagrama Mermaid | 2 exemplos numéricos + exercícios |
| **Cap. 10** | [Subestações Digitais, Interoperabilidade e Cibersegurança OT](docs/mod-03-operacao-ot/cap-10-subestacoes-digitais-ciberseguranca-ot.html) | IEC 61850 (MMS/GOOSE/SV), DNP3, IEC 104, C37.118, PTP, IEC 62351 | Diagrama Mermaid | 2 exemplos numéricos + exercícios |
| **Cap. 11** | [Taxonomia, Supressão de *Alarm Flood* e Correlação Causal](docs/mod-04-alarmes-diagnostico/cap-11-taxonomia-alarm-flood-causal.html) | Estado/evento/alarme, *alarm flood*, ISA 18.2, EEMUA 191, grafos causais, *prompt injection* | Diagrama Mermaid | 2 exemplos numéricos + exercícios |
| **Cap. 12** | [Orquestração de *Black Start*, Microgrids, VPP e FLISR](docs/mod-04-alarmes-diagnostico/cap-12-black-start-microgrids-vpp-flisr.html) | *N*−1 vs. HILP, recomposição, *microgrids*/BESS, VPP, FLISR, ilhamento controlado | Diagrama Mermaid | 2 exemplos numéricos + exercícios |
| **Cap. 13** | [Comissionamento, Ensaios e Análise Pós-Falta (RAP)](docs/mod-04-alarmes-diagnostico/cap-13-comissionamento-ensaios-rap.html) | FAT, SAT, injeção secundária, TC/TP/disjuntores, COMTRADE, SOE, RAP | Diagrama Mermaid | 2 exemplos numéricos + exercícios |
| **Cap. 14** | [Gestão de Ativos CBM/RCM e Confiabilidade](docs/mod-05-manutencao-resiliencia/cap-14-gestao-ativos-cbm-rcm.html) | CBM, RCM, DGA, termografia, MTBF, MTTR, disponibilidade, DEC/FEC, *health index* | Diagrama Mermaid + Fig. 06 (SVG) | 2 exemplos numéricos + exercícios |
| **Cap. 15** | [Perdas Técnicas, Não Técnicas e Auditoria de Balanços](docs/mod-05-manutencao-resiliencia/cap-15-perdas-tecnicas-nao-tecnicas.html) | Balanço energético, Joule, Buller-Woodrow, AMI, reconciliação e triagem | Diagrama Mermaid | 2 exemplos numéricos + exercícios |
| **Cap. 16** | [Resiliência Climática, *War-Gaming* e Governança de Frota de Agentes](docs/mod-05-manutencao-resiliencia/cap-16-resiliencia-climatica-governanca-agentes.html) | Curva trapezoide, *hardening*, latência, deriva de *skills*, testes de regressão física | Diagrama Mermaid + Fig. 05 (SVG) | 2 exemplos numéricos + exercícios |

---

## Convenções de Notação e Unidades

- **Sistema de unidades:** Sistema Internacional (SI) em todo o livro, exceto quando a prática consolidada do setor exige grandezas por unidade (pu), megawatts ($\text{MW}$), megavolt-amperes ($\text{MVA}$), quilovolts ($\text{kV}$), megawatt-hora ($\text{MWh}$) ou moeda corrente (R$/MWh), sempre explicitando conversões.
- **Notação matemática:** escalares em itálico ($V, P, f$), fasores com notação complexa ou polar ($\dot{V} = V\angle\theta$), vetores em negrito minúsculo ($\mathbf{x}, \mathbf{z}$) e matrizes em negrito maiúsculo ($\mathbf{Y}_{bus}, \mathbf{J}, \mathbf{H}$).
- **Convenção de dados ilustrativos:** valores numéricos utilizados nos exemplos resolvidos são didáticos e reproduzíveis; em projetos reais devem ser substituídos por dados de placa, medições de campo, tabelas de *datasheet* e parâmetros oficiais (ONS, ANEEL, IEEE, IEC, ABNT/NBR).

## Arquivos de Apoio

- [Glossário Técnico e Símbolos](docs/glossario.html)
- [Cheatsheet de Equações e Contratos de Skills](docs/cheatsheet.html)
- [Referências Bibliográficas e Normas](docs/referencias.html)
- [Sobre os Autores](docs/autores.html)

## Laboratórios Executáveis (Google Colab)

Todos os notebooks abaixo residem em `colab/` e rodam integralmente no Google Colab **sem necessidade de chaves de API externas**:

- [`colab/lab01_cap00_cap05_pydantic_ybus_nr_n1.ipynb`](https://colab.research.google.com/github/valerio-unifei/SEP-GPT/blob/main/colab/lab01_cap00_cap05_pydantic_ybus_nr_n1.ipynb) — Contratos `pydantic`, VRAM LLM local, $\mathbf{Y}_{bus}$, FDLF vs. NR e varredura paralela *N*−1.
- [`colab/lab02_cap01_cap04_hidrotermica_ev_datacenter.ipynb`](https://colab.research.google.com/github/valerio-unifei/SEP-GPT/blob/main/colab/lab02_cap01_cap04_hidrotermica_ev_datacenter.ipynb) — Despacho hidrotérmico (LP/CMO), VPL, Tarifa Verde vs. Azul e *peak shaving* V1G.
- [`colab/lab03_cap06_cap08_dlr_rocof_protecao.ipynb`](https://colab.research.google.com/github/valerio-unifei/SEP-GPT/blob/main/colab/lab03_cap06_cap08_dlr_rocof_protecao.ipynb) — SIL/flecha/DLR, RoCoF sob baixa inércia, amortecimento modal e coordenação IEC 60255/CTI.
- [`colab/lab04_cap09_cap13_wls_alarm_flood_comtrade.ipynb`](https://colab.research.google.com/github/valerio-unifei/SEP-GPT/blob/main/colab/lab04_cap09_cap13_wls_alarm_flood_comtrade.ipynb) — Estimação WLS ($\chi^2$), erro angular PTP, sanitizador anti-*prompt injection* e localização de falta COMTRADE.
- [`colab/lab05_cap14_cap16_dga_perdas_resiliencia.ipynb`](https://colab.research.google.com/github/valerio-unifei/SEP-GPT/blob/main/colab/lab05_cap14_cap16_dga_perdas_resiliencia.ipynb) — Triângulo de Duval (DGA), MTBF/MTTR/DEC/FEC, Buller-Woodrow/PNT e resiliência trapezoide + *golden cases*.
