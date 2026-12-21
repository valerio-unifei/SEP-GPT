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

## 1. Antes de tudo: respira fundo e vem comigo

Se você abriu este capítulo esperando uma chuva de letras gregas, matrizes gigantes e fórmulas capazes de assustar até um disjuntor de alta tensão, pode soltar os ombros: **hoje não vai ter nada disso**.

A nossa missão aqui é bem simples. Antes de sair ligando agentes inteligentes em subestações, leilões de energia e alarmes de centro de controle, a gente precisa entender — com calma, café na mão e zero mistério — o que diabos é uma **LLM**, como ela "lê" e "pensa" por dentro, por que ela **não** deve fazer conta de cabeça no setor elétrico e que computador a gente precisa para rodar tudo isso sem passar vergonha (e sem estourar a memória da placa de vídeo).

Ao terminar esta leitura, você vai conseguir explicar em uma conversa de corredor:

- O que é uma LLM (e por que ela é muito mais parecida com um estagiário extremamente bem-informado do que com uma calculadora científica).
- Como funciona, em passos bem tranquilos, a arquitetura chamada **Transformer GPT**.
- Por que a gente combina a inteligência "de texto" da IA com programas tradicionais de computador que **não chutam número**.
- Quanto de memória de placa de vídeo (VRAM) um modelo local ocupa — usando apenas multiplicação e soma de padaria — e por que o computador da IA nunca pode ter acesso direto ao botão de desligar a cidade.

---

## 2. O que é uma LLM (e por que ela não é uma calculadora)

**LLM** vem do inglês *Large Language Model*, que em português vira **Modelo Grande de Linguagem**. Traduzindo ainda mais: é um programa de computador que leu uma quantidade absurda de textos — livros, artigos, códigos, manuais — e ficou absurdamente bom em **adivinhar qual é a próxima palavra** que faz mais sentido em uma frase.

Se eu disser *"Quem não tem cão, caça com..."*, seu cérebro já completou *"gato"* antes mesmo de terminar a frase. Uma LLM faz exatamente isso, só que para qualquer assunto: de receita de bolo a norma de subestação.

Para chegar nesse nível, ela passa por três etapas, quase como a formação de um profissional:

1. **Pré-treinamento (a leitura compulsiva):** imagina trancar alguém em uma biblioteca gigante por anos, sem Netflix, só lendo texto e tentando adivinhar a próxima palavra escondida no final de cada frase. Errou? A gente ajusta um pouquinho os "parafusos internos" (os famosos **parâmetros**). Acertou? Ótimo, segue para a próxima página. Depois de bilhões de tentativas, o programa pega o jeito de como as ideias se conectam.
2. **Ajuste fino com exemplos (a aula prática):** um recém-formado que leu a biblioteca inteira sabe muita coisa, mas às vezes fala demais ou responde fora do formato que você pediu. Nessa etapa, mostramos pares prontos de "pergunta → resposta bem organizada", como *"Quando o engenheiro pedir um resumo em tabela, responda em tabela"*.
3. **Alinhamento (a etiqueta profissional):** por fim, ensinamos bom senso: ser educado, não inventar coisa quando não tem certeza e recusar pedidos perigosos. Se você perguntar *"Devo fechar esse disjuntor às cegas?"*, um modelo alinhado não diz *"Vai lá, confia no seu coração!"*.

### Os três grandes limites da LLM no setor elétrico

Aqui entra o puxão de orelha amigo que evita desastre:

- **Ela não é uma calculadora confiável:** como a LLM trabalha por probabilidade (qual palavra *parece* combinar melhor), ela pode escrever *"2 + 2 = 4"* com toda segurança do mundo e, logo depois, errar uma conta de queda de tensão porque um número *pareceu* bonito na frase. No setor elétrico, "parecer certo" não paga a conta nem evita apagão.
- **Memória de curto prazo limitada (janela de contexto):** pensa na mesa de trabalho da IA. A **janela de contexto** é o tamanho dessa mesa. Se você jogar cinco mil relatórios de alarme em cima dela de uma vez, os papéis do meio acabam escorregando para debaixo da pasta e ela esquece detalhes importantes. É como tentar lembrar o que estava na página 47 de uma apostila enquanto lê a página 300.
- **Um pouquinho de imprevisibilidade:** mesmo pedindo para ela ser bem "certinha" e repetitiva, pequenas diferenças de cálculo no computador podem fazê-la trocar uma palavra aqui ou ali. Moral da história: **texto bonito, deixa com a LLM; conta elétrica séria, deixa com o programa matemático.**

---

## 3. Como funciona um Transformer GPT (sem trauma)

Quando você ouve alguém falar *"arquitetura Transformer GPT"* em uma reunião, parece nome de robô gigante que luta contra alienígenas. Na prática, é só uma linha de montagem muito bem organizada que recebe uma frase, entende as relações entre as palavras e devolve a próxima palavra.

Vamos caminhar por cada estação dessa linha de montagem, uma por uma:

1. **Tokenização (quebrar em pedacinhos):** computadores não leem palavras como a gente. Primeiro, eles cortam o texto em pedacinhos chamados **tokens** — que podem ser palavras inteiras, sílabas ou sinais de pontuação. A palavra *"transformador"*, por exemplo, pode ser quebrada em *"trans"*, *"forma"* e *"dor"*. Cada pedacinho ganha um número de crachá, como se fosse uma senha de fila de banco.
2. **Embeddings (colocar no mapa de significados):** só o número da senha não ajuda muito. Então o modelo transforma cada pedacinho em uma lista de números que funciona como um **endereço em um mapa**. Nesse mapa, coisas parecidas ficam morando no mesmo bairro: *"tensão"*, *"corrente"* e *"subestação"* moram na mesma rua; *"pipoca"* e *"cachorro"* moram lá do outro lado da cidade.
3. **Atenção multi-cabeça (quem conversa com quem):** essa é a grande sacada do Transformer. Imagina a frase: *"O disjuntor da linha abriu porque ele detectou um curto"*. Você sabe na hora que *"ele"* se refere ao *"disjuntor"* (ou ao relé ligado a ele), e não à *"linha"*. O mecanismo de **atenção** faz todas as palavras "olharem" para as palavras anteriores para descobrir quem tem a ver com quem. E por que **multi-cabeça**? Porque em vez de um único detetive lendo a frase, há vários detetives ao mesmo tempo: um olha gramática, outro olha quem causou o quê, outro olha números e datas. Só tem uma regra de ouro: no GPT, cada palavra só pode olhar para trás — ela não pode espiar as palavras futuras (afinal, seria trapaça no jogo de adivinhar a próxima palavra!).
4. **Camadas residuais e normalização (o rascunho que não se perde):** conforme o texto passa por vários andares de processamento, o modelo sempre soma o que ele acabou de aprender com o que já sabia no andar anterior, como alguém que vai fazendo anotações na margem do texto original em vez de apagar tudo e reescrever do zero. E a normalização garante que os números internos não fiquem nem gigantescos nem minúsculos demais.
5. **FFN densa vs. MoE (fábrica inteira vs. time de especialistas):** depois que as palavras conversaram entre si, o texto passa por uma etapa de "digestão individual". No modelo clássico (**FFN densa**), toda a equipe da empresa é chamada para responder até a pergunta mais simples — mesmo que seja só para confirmar o horário do almoço. Já no modelo **MoE** (*Mixture of Experts*, ou mistura de especialistas), existe um recepcionista esperto na porta que olha a pergunta e chama só dois ou três especialistas daquela área. Isso deixa o trabalho mais rápido, mesmo que o prédio inteiro precise continuar lá ocupando espaço.
6. **Decodificação (escolher a próxima palavra):** no final, o modelo entrega uma lista de apostas: *"a chance de a próxima palavra ser 'abriu' é 70%, 'fechou' é 20%, 'banana' é 0,0001%"*. Um botão chamado **temperatura** controla o quanto o modelo gosta de improvisar. Para escrever poema, temperatura alta ajuda a criar ideias malucas. Para preencher uma ficha técnica do setor elétrico, a gente zera ou quase zera a temperatura — ninguém quer criatividade artística na hora de informar se o transformador está em sobrecarga.

---

## 4. A dupla imbatível: IA para conversar, Python para calcular

Uma regra que vai aparecer no livro inteiro é esta: **não peça para a LLM fazer conta de engenharia**. Em vez disso, dê ferramentas confiáveis para ela usar.

Pense em um chefe de cozinha muito bom em montar cardápio e coordenar pedidos, mas péssimo em usar balança de olho. A solução não é demitir o chefe — é colocar uma balança digital e um cronômetro na bancada dele.

No nosso projeto **SEP-GPT**, a bancada tem ferramentas em **Python** divididas em quatro funções muito claras:

| Papel na Bancada | Exemplos de Ferramentas | Explicação Simples |
| :--- | :--- | :--- |
| **Fazer as contas certas** | `numpy`, `scipy`, `pandapower`, `OpenDSS`, `PyPSA` | São as "calculadoras científicas" do setor elétrico. Elas calculam fluxo de potência, curto-circuito e otimização com precisão de verdade. |
| **Conferir se o pedido faz sentido** | `pydantic` | É o porteiro chato (no bom sentido!). Ele barra pedido absurdo antes de chegar na calculadora, tipo pedir uma tensão negativa ou dividir por zero. |
| **Coordenar os assistentes** | `LangGraph`, `CrewAI` | É o quadro de tarefas da equipe: diz quem faz o quê primeiro, para quem passar a bola depois e onde parar para pedir aprovação de um humano. |
| **Guardar o histórico para auditoria** | `langfuse` | É a caixa-preta do avião. Registra o que foi perguntado, quanto tempo demorou e qual ferramenta foi chamada, para ninguém dizer depois *"mas eu nunca falei isso!"*. |

Um exemplo bem curtinho de "porteiro" usando `pydantic`:

```python
from pydantic import BaseModel, Field, Literal

class PedidoFluxo(BaseModel):
    nome_da_rede: str = Field(..., description="Qual rede elétrica vamos simular")
    metodo: Literal["nr", "fdlf"] = "nr"
    max_tentativas: int = Field(default=30, ge=5, le=200)
```

Em português claro: esse pedacinho de código garante que, se a IA tentar mandar um método inventado (como *"chute_qualitativo"*) ou um número doido de tentativas (como `-10`), o porteiro barra na hora e devolve o recado para a IA corrigir.

---

## 5. Onde essa IA mora: memória da placa de vídeo e segurança

No setor elétrico, ninguém sai colando mapa da subestação e registro de falha em site aleatório na internet. Por isso, em muitos casos, a gente quer rodar o modelo **dentro de casa** (em um servidor local).

### Entendendo a VRAM (a "bancada" da placa de vídeo)

Para a IA trabalhar rápido, o modelo inteiro precisa morar na memória da placa de vídeo, chamada **VRAM**. Pense na VRAM como o tamanho de uma cozinha industrial:

- Os **pesos do modelo** são as panelas e geladeiras que ficam lá o tempo todo. Quanto mais inteligente/grande é o modelo, mais espaço eles ocupam.
- O **KV cache** (memória da conversa atual) são os pratos em cima do balcão enquanto os pedidos estão abertos. Quanto mais longa a conversa ou mais gente pedindo ao mesmo tempo, mais balcão ocupa.
- A **folga operacional** (o *overhead*) é o corredor livre para ninguém tropeçar e derrubar a panela de sopa no chão.

E o que é **quantização** (aquelas siglas estranhas como `FP16`, `FP8`, `GGUF`, `AWQ-4`)? É uma forma inteligente de **comprimir** os números do modelo para eles ocuparem menos espaço — parecido com guardar uma receita dizendo *"uma pitada"* em vez de *"0,004832 quilogramas"*. Perde-se um tiquinho minúsculo de precisão, mas o modelo passa a caber em um computador bem mais barato.

### Ollama vs. vLLM: qual garçom escolher?

Para conversar com o modelo local, usamos um servidor que funciona como o **garçom** entre os nossos programas Python e a placa de vídeo (geralmente usando um endereço padrão que termina em `/v1`):

- **Ollama:** é o garçom amigável de café pequeno. Fácil de instalar, ótimo para estudar no notebook, testar ideias e rodar modelos no formato **GGUF**.
- **vLLM:** é o garçom ninja de restaurante lotado. Dá um pouquinho mais de trabalho para configurar, mas atende vários agentes ao mesmo tempo sem embaralhar os pratos e aproveita muito melhor placas de vídeo grandes (usando quantização como **AWQ** e **FP8**).

### Segregação IT/OT (o muro que protege a rede elétrica)

Na engenharia elétrica, a gente separa o mundo do escritório (**IT**, onde ficam e-mail, planilhas e IA) do mundo da operação física (**OT**, onde ficam relés, sensores e disjuntores). Esse desenho em camadas costuma ser chamado de **modelo Purdue**.

A regra é simples e não tem exceção: **a IA fica em uma sala intermediária (a DMZ)**, olhando apenas uma **cópia somente leitura** dos dados que vêm da subestação — como se estivesse atrás de um vidro à prova de balas. Ela pode analisar, avisar e sugerir um plano, mas **nunca** aperta o botão sozinha. Quem gira a chave é sempre um **ser humano responsável** (o famoso **portão HITL**, de *Human-in-the-Loop*).

---

## 6. Diagrama em Blocos — Tudo funcionando junto na prática

```mermaid
flowchart LR
    A["Dados da Rede e Normas\n(só cópia para leitura)"] -->|Vidro de proteção\nDMZ| B["Coordenador\n(organiza os passos)"]
    B -->|Faz a pergunta| C["Servidor LLM Local\n(Ollama ou vLLM)"]
    C -->|Pedido conferido\npelo porteiro Pydantic| D["Calculadoras Python\n(fazem a conta de verdade)"]
    D -->|Resultado exato\nsem chute| E{"Aprovação Humana\n(Portão HITL)"}
    E -->|Sim, aprovado!| F["Ação / Relatório\ncom histórico salvo"]
    E -->|Não, refaz!| B
```

Repare na beleza da simplicidade: a IA lê e propõe, o Python calcula sem inventar número, e o ser humano tem sempre a palavra final antes de qualquer coisa virar ação no mundo real.

![Estimativa de VRAM para Inferência Local](../assets/images/fig-01-transformer-sep-pipeline.svg)

---

## 7. Dois exemplos práticos (só conta de padaria, prometo!)

### Exemplo 0.1 (Bem direto) — O modelo de 8 bilhões cabe na minha placa de vídeo de 24 GB?

**Situação:** Uma distribuidora comprou uma placa de vídeo com **24 GB de VRAM** e quer rodar um modelo local de **8 bilhões de parâmetros** para ajudar a resumir alarmes. Queremos comparar duas versões do mesmo modelo: a versão "gordinha" (sem compressão, onde cada parâmetro ocupa **2 bytes**) e a versão "comprimida" (onde cada parâmetro ocupa cerca de **0,56 byte**, como no formato AWQ-4). Para os dois casos, reserve **4,3 GB** para o balcão das conversas abertas e **2,0 GB** de corredor livre para o computador não engasgar.

**Vamos fazer a conta devagar e entender o porquê:**

1. **Espaço fixo (conversa + folga):** independentemente da versão, precisamos de `4,3 + 2,0 = 6,3 GB`. Esse espaço é sagrado: se faltar, o programa trava com erro de falta de memória.
2. **Versão "gordinha" (2 bytes por parâmetro):** como o modelo tem 8 bilhões de parâmetros, `8 × 2 = 16,0 GB` só para guardar o modelo. Somando com o espaço fixo: `16,0 + 6,3 = 22,3 GB`.
   - *Cabe em 24 GB?* Cabe, mas fica com apenas `24,0 - 22,3 = 1,7 GB` de sobra. É igual entrar no elevador com a plaquinha piscando *"peso máximo!"* — funciona, mas não convida mais ninguém.
3. **Versão comprimida (0,56 byte por parâmetro):** agora multiplicamos `8 × 0,56 = 4,48 GB` para guardar o modelo. Somando com o espaço fixo: `4,48 + 6,3 = 10,78 GB`.
   - *Cabe em 24 GB?* Cabe com folga gigante: sobram `24,0 - 10,78 = 13,22 GB` livres!

**Conclusão prática:** a versão comprimida deixa você atender mais gente ao mesmo tempo e ainda ter espaço sobrando na mesma placa de vídeo para outras ferramentas de busca.

---

### Exemplo 0.2 (Mais realista) — Quantos segundos eu vou esperar pela resposta?

**Situação:** Um modelo local tem **14 GB** de tamanho (já comprimido em formato FP8) e roda em uma placa de vídeo que consegue ler cerca de **630 GB por segundo** da própria memória na prática. Toda vez que o modelo escreve **uma nova palavra/pedacinho (token)**, a placa precisa dar uma "passada de olho" nos 14 GB do modelo. Se a resposta completa tiver **200 pedacinhos**, quanto tempo o operador vai esperar?

**Vamos fazer a conta em palavras simples:**

1. **Tempo para escrever 1 pedacinho:** se a placa lê 630 GB em 1 segundo, para ler 14 GB ela gasta `14 ÷ 630 ≈ 0,022 segundo` — ou seja, cerca de **22 milissegundos** (um piscar de olhos bem rápido).
2. **Velocidade por segundo:** em 1 segundo (1.000 ms), cabem cerca de `1 ÷ 0,022 ≈ 45` pedacinhos de texto por segundo. Isso é bem mais rápido do que um ser humano consegue ler.
3. **Tempo total para 200 pedacinhos:** basta multiplicar `200 × 0,022 = 4,4 segundos`.

**E se 8 engenheiros perguntarem ao mesmo tempo?** Usando um servidor preparado como o **vLLM**, a placa aproveita a mesma leitura dos 14 GB para avançar o texto das 8 pessoas quase de uma vez só. Mesmo com um pequeno atraso extra (digamos, uns 15% a mais pelo trabalho de organizar os 8 pedidos), cada resposta sai em torno de `4,4 × 1,15 ≈ 5,1 segundos` — e não em `8 × 4,4 = 35 segundos`! É por isso que, em equipe, o garçom ninja faz tanta diferença.

---

## 8. Como dar "fatos reais" para a IA não chutar

![Acurácia Factual com Camada CIM/CGMES](../assets/images/fig-07-cim-layer-accuracy.svg)

Pense em uma prova com consulta vs. sem consulta. Quando a gente pergunta algo sobre uma rede elétrica para uma LLM e só manda o nome dos equipamentos (tipo *"Usina Sol Nascente"*), ela pode cair na pegadinha de achar que é painel solar — mesmo que na vida real seja um gerador a diesel com um nome poético!

### Novidades recentes da área (out–dez 2026), explicadas sem enrolação

- **Dar um "cadastro oficial" para a IA ler (`arXiv:2611.20026v1`, 15 nov 2026):** no projeto *CONDUCTOR*, os pesquisadores ligaram o assistente diretamente a uma camada de dados oficial da rede (chamada **CIM/CGMES**). O resultado foi de cair o queixo: o índice de acertos de fatos da rede pulou de **55% (quase cara ou coroa!) para 97%**, mesmo em redes enormes com milhares de barras.
- **Ensinar a IA a não gastar ferramenta à toa (`arXiv:2611.12125v2`, 12 nov 2026):** o método *CARE-PO* (com participação da China Southern Power Grid) ajuda o agente a escolher melhor *quando* chamar uma ferramenta externa, economizando tempo e processamento em vez de sair apertando todos os botões do painel sem necessidade.

### Laboratório Prático (Google Colab)

Quer ver o porteiro `pydantic`, o cálculo de espaço de placa de vídeo e uma simulação elétrica simples rodando de verdade no navegador? Abra o notebook [lab01_cap00_cap05_pydantic_ybus_nr_n1.ipynb](../colab/lab01_cap00_cap05_pydantic_ybus_nr_n1.ipynb).

---

## 9. Cuidados importantes para não passar aperto

{: .warning }
> **Nunca confie em conta de cabeça da IA:** se a resposta tiver um número importante (corrente, tensão, custo, ajuste de proteção), esse número **tem** que sair de um programa matemático confiável — nunca da imaginação do texto.

{: .important }
> **Mantenha o vidro de proteção ligado:** inteligência artificial nenhuma deve ficar na mesma rede interna dos equipamentos físicos da subestação. Separação de rede e aprovação humana não são "frescura": são cinto de segurança.

---

## 10. Exercícios tranquilos para fixar a ideia

1. **(Conversa de café)** Com suas próprias palavras, explique a diferença entre pedir para uma LLM *"escrever um resumo de um relatório de falta"* e pedir para ela *"calcular se o transformador vai aguentar o curto-circuito"*. Em qual das duas ela é craque e em qual ela precisa de ajuda?
2. **(Conta de padaria)** Um computador tem uma placa de vídeo de **16 GB de VRAM**. Você quer testar um modelo de **7 bilhões de parâmetros** comprimido (cerca de **0,6 byte por parâmetro**), reservando **3 GB** para as conversas abertas e **2 GB** de folga. Esse modelo cabe na placa? Quanto espaço sobra (ou falta)?
3. **(Mão na massa de imaginação)** Pense em uma tarefa do seu dia a dia (pode ser no setor elétrico ou até organizar as compras do mês). Se você montasse uma equipe com *uma IA para conversar*, *um porteiro para barrar pedidos absurdos* e *uma calculadora Python*, qual seria o papel de cada um?
