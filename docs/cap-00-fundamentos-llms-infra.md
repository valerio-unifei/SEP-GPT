---
layout: default
title: "0. Fundamentos Computacionais, LLMs, Transformers GPT e Infraestrutura Local"
nav_order: 2
has_children: false
---

# Capítulo 0 — Fundamentos Computacionais, LLMs, Transformers GPT e Infraestrutura Local

## Sumário
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Escopo Conceitual e Objetivos de Aprendizagem

Este capítulo estabelece a base matemática, de engenharia de software e de infraestrutura OT/IT necessária para construir agentes inteligentes confiáveis no Sistema Elétrico de Potência (SEP). Ao concluir o capítulo, o leitor será capaz de:

- Distinguir o papel de uma **LLM** (interpretação semântica, planejamento simbólico, invocação de ferramentas e síntese textual) do papel de um ***solver* determinístico** (`pandapower`, `OpenDSS`, `PyPSA`, otimizadores lineares/não lineares).
- Formular matematicamente a arquitetura **Transformer GPT** (tokenização, *embeddings*, atenção multi-cabeça escalada, camadas residuais, FFN/MoE e decodificação).
- Especificar **contratos de *skills*** tipados com `pydantic` e orquestração em grafos de estado (`LangGraph`, `CrewAI`) com rastreabilidade (`langfuse`).
- Dimensionar **infraestrutura local de inferência** (quantização GGUF/AWQ/FP8, VRAM, *KV cache*), escolhendo entre servidores compatíveis com `/v1` (`Ollama` vs. `vLLM`) em conformidade com a segregação **DMZ/Purdue**.

---

## 2. Fundamentação Teórica e Modelagem Detalhada

### 2.1 O que é uma LLM e seus Limites Físicos no SEP

Um *Large Language Model* (LLM) autorregressivo modela a distribuição de probabilidade condicional de uma sequência de tokens $\mathbf{t} = (t_1, t_2, \dots, t_L)$ pertencentes a um vocabulário finito $\mathcal{V}$:

$$P(\mathbf{t}) = \prod_{i=1}^{L} P(t_i \mid t_{<i};\, \boldsymbol{\theta})$$

Seu ciclo de construção compreende três estágios principais:

1. **Pré-treinamento (*Pre-training*):** minimização da entropia cruzada (perda de próxima palavra) sobre corpora massivos de texto e código.
2. **Ajuste fino supervisionado (SFT — *Supervised Fine-Tuning*):** adaptação para seguir instruções, formatos JSON/YAML estritos e chamadas de ferramentas (*tool calling*) no domínio elétrico.
3. **Alinhamento (RLHF / DPO):** ajuste da política para priorizar respostas seguras, fundamentadas e abstinência diante de falta de evidências.

**Limites físicos inegociáveis no SEP:**

- **Ausência de aritmética exata garantida:** redes neurais preveem tokens estatisticamente; resolver $\mathbf{Y}_{bus}\mathbf{V} = \mathbf{I}$ ou integrar equações diferenciais-algébricas (DAE) diretamente na atenção introduz alucinações numéricas.
- **Janela de contexto finita ($L_{\max}$):** relatórios de oscilografia, topologias completas de subestações e milhares de linhas SCADA excedem $L_{\max}$ ou degradam a precisão de recuperação (*lost in the middle*), exigindo RAG/Graph-RAG e resumos determinísticos.
- **Não determinismo residual:** mesmo com temperatura $\tau = 0$, diferenças de ponto flutuante em GPUs e *batching* dinâmico podem alterar ligeiramente a escolha de tokens; por isso, **toda decisão física crítica deve sair de uma *skill* determinística e passar por validação tipada e portão HITL**.

### 2.2 Arquitetura Transformer GPT

Um Transformer *decoder-only* empilha $N_l$ blocos idênticos. Dada uma sequência de IDs de tokens $(t_1, \dots, t_L)$:

1. **Tokenização e *Embeddings*:** cada token é mapeado em um vetor de dimensão $d_{\text{model}}$ via matriz $\mathbf{E} \in \mathbb{R}^{|\mathcal{V}| \times d_{\text{model}}}$, somado ou rotacionado por codificação posicional (ex.: *Rotary Positional Embedding* — RoPE).
2. **Atenção Multi-Cabeça Escalada Causal (*Masked Multi-Head Attention*):** para cada cabeça $h \in \{1,\dots,H\}$ com dimensão $d_k = d_{\text{model}}/H$, projetam-se consulta ($\mathbf{Q}$), chave ($\mathbf{K}$) e valor ($\mathbf{V}$):

$$\text{Attn}(\mathbf{Q}_h, \mathbf{K}_h, \mathbf{V}_h) = \text{softmax}\!\left(\frac{\mathbf{Q}_h \mathbf{K}_h^\top}{\sqrt{d_k}} + \mathbf{M}_{\text{causal}}\right)\mathbf{V}_h$$

onde $\mathbf{M}_{\text{causal}}$ atribui $-\infty$ às posições futuras ($j > i$), garantindo causalidade autorregressiva. A divisão por $\sqrt{d_k}$ evita saturação do `softmax` quando $d_k$ cresce.

3. **Camadas Residuais e Normalização:** cada subcamada aplica *Pre-RMSNorm* e conexão residual ($\mathbf{x}' = \mathbf{x} + \text{Sublayer}(\text{RMSNorm}(\mathbf{x}))$), estabilizando o gradiente em redes profundas.
4. **FFN Densa vs. *Mixture of Experts* (MoE):** na FFN tradicional, cada token ativa 100% dos parâmetros. Em arquiteturas MoE, um roteador ativa apenas os *top-$k$* especialistas dentre $N_e$, reduzindo FLOPs por token mantendo alta capacidade paramétrica (com o custo de manter todos os especialistas em VRAM).
5. **Decodificação:** os *logits* finais $\mathbf{z} \in \mathbb{R}^{|\mathcal{V}|}$ passam por `softmax` com temperatura $\tau$:

$$p_v = \frac{\exp(z_v / \tau)}{\sum_{u \in \mathcal{V}} \exp(z_u / \tau)}$$

Para chamada de *skills* no SEP (JSON estrito), adota-se $\tau \in [0, 0{,}1]$ combinada a decodificação restrita por gramática (*structured outputs*).

### 2.3 Pilha Python Determinística e Orquestração Multi-Agente

| Camada | Bibliotecas de Referência | Função no SEP-GPT |
| :--- | :--- | :--- |
| Computação Numérica | `numpy`, `scipy` | Álgebra linear esparsa, FFT, EDOs e otimização |
| *Solvers* de Rede | `pandapower`, `OpenDSS`, `PyPSA` | Fluxo de potência, curto-circuito, séries temporais e expansão |
| Contratos de *Skills* | `pydantic` | Validação de esquemas de entrada/saída, limites físicos e unidades |
| Orquestração | `LangGraph`, `CrewAI` | Grafos de estado cíclicos, *handoffs*, persistência e portões HITL |
| Observabilidade | `langfuse` | Rastreamento de *traces*, latência, custo de tokens e auditoria |

Um contrato mínimo de *skill* em `pydantic` bloqueia entradas fisicamente impossíveis antes mesmo de invocar o *solver*:

```python
from pydantic import BaseModel, Field, Literal

class PowerFlowInput(BaseModel):
    case_id: str = Field(..., description="Identificador da topologia no repositório OT")
    method: Literal["nr", "fdlf"] = "nr"
    max_iter: int = Field(default=30, ge=5, le=200)
    tol_pu: float = Field(default=1e-6, gt=0.0, le=1e-2)
    base_mva: float = Field(default=100.0, gt=0.0)
```

### 2.4 Infraestrutura Local, Quantização, VRAM e Segregação DMZ/Purdue

No setor elétrico, dados topológicos, registros SCADA e relatórios de perturbação não podem ser enviados livremente para nuvens públicas. A inferência local exige dimensionar a memória de vídeo (**VRAM**), composta por:

$$\text{VRAM}_{\text{total}} \approx \text{VRAM}_{\text{pesos}} + \text{VRAM}_{\text{KV}} + \text{VRAM}_{\text{overhead}}$$

onde, para um modelo com $N_p$ bilhões de parâmetros e $b$ bytes por parâmetro ($\approx 2$ para FP16, $\approx 1$ para FP8/INT8, $\approx 0{,}55$ para AWQ-4/Q4\_K\_M incluindo escalas):

$$\text{VRAM}_{\text{pesos}}\;[\text{GB}] \approx N_p \cdot b$$

e o *KV cache* (sem GQA ou com $n_{kv}$ cabeças de chave/valor, $N_l$ camadas, dimensão $d_h$, lote $B$, sequência $L$ e precisão $b_{kv}$ bytes) é dado por:

$$\text{VRAM}_{\text{KV}}\;[\text{GB}] = \frac{2 \cdot N_l \cdot n_{kv} \cdot d_h \cdot B \cdot L \cdot b_{kv}}{10^9}$$

**Servidores `/v1` compatíveis com OpenAI API:**

- **Ollama:** ideal para prototipagem local, bancadas de laboratório e implantação simples em formato **GGUF** (CPU+GPU híbrido).
- **vLLM:** ideal para produção em centros de controle/DMZ com múltiplos agentes concorrentes, pois usa *PagedAttention*, *continuous batching* e quantização **AWQ/FP8** em GPUs NVIDIA.

**Segregação DMZ/Purdue:** agentes LLM residem na **Zona Nível 3.5 (IT/OT DMZ)** ou Nível 4 (Corporativo), recebendo espelhos unidirecionais (*data diodes* ou APIs *read-only*) da rede OT (Níveis 0–2). Qualquer recomendação de comando retorna apenas por portão **HITL** autenticado.

---

## 3. Diagrama em Blocos — Teoria Aplicada à Prática

```mermaid
flowchart LR
    A["Dados OT / Normas\n(SCADA, GIS, PRODIST)"] -->|Espelhamento read-only\nData Diode| B["DMZ Nível 3.5\nOrquestrador LangGraph"]
    B -->|Prompt + Contexto RAG| C["Servidor LLM Local /v1\n(Ollama ou vLLM)"]
    C -->|JSON validado\nPydantic| D["Skills Determinísticas\n(pandapower / OpenDSS / PyPSA)"]
    D -->|Resultados verificados\nV, I, ΔP, limites| E{"Portão HITL\nEngenheiro / Operador"}
    E -->|Aprovado| F["Ação / Relatório Auditável\n(Trace Langfuse)"]
    E -->|Rejeitado| B
```

O diagrama evidencia que o servidor LLM **nunca** atua diretamente sobre relés ou disjuntores nem calcula fluxos de potência internamente: ele coordena chamadas JSON tipadas para *solvers* determinísticos e submete a síntese ao portão HITL.

![Estimativa de VRAM para Inferência Local](../assets/images/fig-01-transformer-sep-pipeline.svg)

---

## 4. Exemplos Práticos e Numéricos Resolvidos

### Exemplo 0.1 (Aplicação Fundamental) — Dimensionamento de VRAM para Modelo 8B Local

**Enunciado:** Uma distribuidora deseja hospedar na DMZ (Nível 3.5) um modelo Transformer *decoder-only* de $N_p = 8\times 10^9$ parâmetros para triagem de alarmes em português, com $N_l = 32$ camadas, $n_{kv} = 8$ cabeças KV (arquitetura GQA), dimensão por cabeça $d_h = 128$, contexto máximo $L = 8\,192$ tokens, lote simultâneo $B = 4$ requisições e *KV cache* em FP16 ($b_{kv} = 2$ bytes). Compare o uso de VRAM dos pesos + *KV cache* em **FP16** ($b = 2{,}0$ B/parâm.) e em **AWQ-4** ($b = 0{,}56$ B/parâm.), considerando *overhead* fixo de ativações/CUDA de $2{,}0\text{ GB}$. Verifique se ambos cabem em uma única GPU de $24\text{ GB}$.

**Resolução passo a passo:**

1. **Cálculo do *KV cache* (independente da quantização dos pesos):**

$$\text{VRAM}_{\text{KV}} = \frac{2 \times 32 \times 8 \times 128 \times 4 \times 8\,192 \times 2}{10^9}$$

Numerador: $2 \times 32 = 64$; $64 \times 8 = 512$; $512 \times 128 = 65\,536$; $65\,536 \times 4 = 262\,144$; $262\,144 \times 8\,192 = 2\,147\,483\,648$; multiplicando por $2$ bytes: $4\,294\,967\,296\text{ B}$.

$$\text{VRAM}_{\text{KV}} = \frac{4\,294\,967\,296}{10^9} = 4{,}29\text{ GB}$$

*(Em $\text{GiB} = 2^{30}$ bytes, corresponde exatamente a $4{,}00\text{ GiB}$.)*

2. **Cenário A — Pesos em FP16 ($b = 2{,}0$ B/parâm.):**

$$\text{VRAM}_{\text{pesos, FP16}} = 8 \times 2{,}0 = 16{,}00\text{ GB}$$

$$\text{VRAM}_{\text{total, FP16}} = 16{,}00 + 4{,}29 + 2{,}00 = 22{,}29\text{ GB}$$

3. **Cenário B — Pesos em AWQ-4 ($b = 0{,}56$ B/parâm.):**

$$\text{VRAM}_{\text{pesos, AWQ-4}} = 8 \times 0{,}56 = 4{,}48\text{ GB}$$

$$\text{VRAM}_{\text{total, AWQ-4}} = 4{,}48 + 4{,}29 + 2{,}00 = 10{,}77\text{ GB}$$

**Interpretação:** ambos cabem em uma GPU de $24\text{ GB}$, porém o cenário FP16 opera com apenas $1{,}71\text{ GB}$ de folga (risco de erro *Out-Of-Memory* em picos de contexto). O modelo AWQ-4 reduz a pegada para $10{,}77\text{ GB}$, liberando mais de $13\text{ GB}$ para aumentar o lote $B$ ou hospedar um segundo modelo de *embeddings* para RAG na mesma placa.

---

### Exemplo 0.2 (Aplicação Realista / Projeto) — Orçamento de Latência de Atenção e Escolha de Servidor `/v1`

**Enunciado:** Em um centro de operação, um agente precisa gerar uma recomendação técnica de $O = 200$ tokens a partir de um *prompt* de contexto com $L_p = 4\,000$ tokens em um modelo denso de $N_p = 14\times 10^9$ parâmetros quantizado em **FP8** ($b = 1{,}0$ B/parâm.) servido em uma GPU com largura de banda de memória efetiva $BW = 900\text{ GB/s}$ (eficiência de $70\%$). Estime a taxa máxima teórica de geração (*decode*, *memory-bound*) para um único usuário ($B=1$) e para um lote $B=8$ em *vLLM* (com *continuous batching*), além do tempo total de geração de $O = 200$ tokens.

**Resolução passo a passo:**

1. **Tamanho do modelo lido a cada passo de decodificação:**

$$M_{\text{pesos}} = 14 \times 1{,}0 = 14{,}0\text{ GB}$$

2. **Largura de banda efetiva da GPU:**

$$BW_{\text{ef}} = 0{,}70 \times 900 = 630\text{ GB/s}$$

3. **Tempo mínimo por passo de decodificação (leitura dos pesos para gerar 1 token por requisição no lote):**

$$t_{\text{step}} \approx \frac{M_{\text{pesos}}}{BW_{\text{ef}}} = \frac{14{,}0}{630} = 0{,}02222\text{ s} = 22{,}2\text{ ms}$$

4. **Vazão e latência para $B=1$ (usuário único):**
   - Taxa individual: $\text{TPS}_1 = 1 / 0{,}02222 = 45{,}0\text{ tokens/s}$.
   - Tempo de geração para $O = 200$ tokens (desprezando *prefill*): $T_{\text{gen},1} = 200 \times 0{,}02222 = 4{,}44\text{ s}$.

5. **Vazão agregada para $B=8$ (com *continuous batching* no vLLM, supondo leve sobrecusto de $15\%$ pela leitura do *KV cache*):**

$$t_{\text{step},8} \approx 1{,}15 \times 22{,}2 = 25{,}6\text{ ms}$$

$$\text{TPS}_{\text{agregado},8} = \frac{8}{0{,}0256} \approx 312{,}5\text{ tokens/s}$$

$$T_{\text{gen},8} = 200 \times 0{,}0256 = 5{,}12\text{ s}$$

**Interpretação:** aumentar o atendimento concorrente em $8\times$ eleva a latência individual em apenas $15\%$ ($4{,}44\text{ s} \rightarrow 5{,}12\text{ s}$), enquanto multiplica a vazão global por quase $7\times$ ($45 \rightarrow 312{,}5\text{ tok/s}$). Isso justifica o uso de **vLLM** (sobre **Ollama**) quando múltiplos agentes de contingência, proteção e alarmes compartilham a mesma GPU na DMZ.

---

![Acurácia Factual com Camada CIM/CGMES](../assets/images/fig-07-cim-layer-accuracy.svg)

### Aprofundamento Metodológico e Perspectiva Sênior

Na engenharia de sistemas de potência, o erro mais caro ao adotar LLMs é confundir **fluência linguística** com **consistência física**. Como regra arquitetural madura (*solver-grounded design*), toda arquitetura SEP-GPT deve impor uma fronteira tripartida: (1) o LLM interpreta o pedido, decompõe sub-tarefas e redige a síntese; (2) a *skill* determinística em Python executa a física e devolve evidências numéricas estruturadas; e (3) um **portão de verificação determinístico** (regras fixas, não um segundo LLM) confronta cada número citado no texto final contra o JSON do *solver* antes da exibição ao engenheiro.

### Atualização de Fronteira (Out–Dez 2026)

- **Camada semântica CIM/CGMES (`arXiv:2611.20026v1`, 15 nov 2026):** a arquitetura *CONDUCTOR* demonstrou que acoplar uma camada CIM compartilhada entre o agente LLM e os *solvers* eleva a acurácia factual de **55% para 97%** em 37 tarefas nas redes CIGRE MV e IEEE 30 barras, carregando modelos PEGASE de 9.241 barras em $\le 1\text{ s}$.
- **Eficiência de *tool calls* (`arXiv:2611.12125v2`, 12 nov 2026):** o método *CARE-PO* (com afiliação da China Southern Power Grid) propõe otimização controlável do custo de chamadas externas a ferramentas em agentes LLM, reduzindo latência e consumo em *loops* longos.

### Laboratório Prático (Google Colab)

Execute os experimentos de contratos `pydantic`, dimensionamento de VRAM e varredura paralela no notebook [lab01_cap00_cap05_pydantic_ybus_nr_n1.ipynb](../colab/lab01_cap00_cap05_pydantic_ybus_nr_n1.ipynb).

---

## 5. Boas Práticas, Limitações e Armadilhas

{: .warning }
> **Armadilha clássica:** permitir que o LLM execute aritmética crítica (como conversão de bases $\text{pu}$, impedâncias ou cálculo de queda de tensão) em texto livre. Sempre delegue qualquer cálculo numérico a uma *skill* Python determinística validada por `pydantic`.

{: .important }
> **Segurança OT (Purdue):** nunca posicione chaves de API ou agentes com acesso de escrita na VLAN dos IEDs (Nível 1/2). Toda comunicação deve atravessar a DMZ (Nível 3.5) com logs imutáveis no `langfuse`.

---

## 6. Exercícios Propostos

1. **(Conceitual)** Explique por que a atenção causal escalada divide o produto $\mathbf{Q}\mathbf{K}^\top$ por $\sqrt{d_k}$ e qual seria o efeito numérico nos gradientes durante o treinamento se essa normalização fosse omitida.
2. **(Cálculo)** Um modelo de $32\text{B}$ parâmetros possui $N_l = 64$, $n_{kv} = 8$, $d_h = 128$ e contexto $L = 16\,384$ com $B = 2$ requisições e *KV cache* FP16. Calcule a VRAM total exigida em AWQ-4 ($b = 0{,}56$ B/parâm.) e FP8 ($b = 1{,}0$ B/parâm.), considerando *overhead* de $3\text{ GB}$, e determine o número mínimo de GPUs de $24\text{ GB}$ necessário em cada caso.
3. **(Projeto / Multi-Agente)** Escreva um esquema `pydantic` completo para uma *skill* de cálculo de curto-circuito trifásico que rejeite tensões nominais negativas, potências de base nulas e ângulos de fase fora do intervalo $[-180^\circ, 180^\circ]$, incluindo um campo de auditoria `operator_approved: bool` para o portão HITL.
