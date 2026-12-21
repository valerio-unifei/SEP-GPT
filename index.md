---
layout: default
title: "Início — SEP-GPT"
nav_order: 1
permalink: /
---

# SEP-GPT: Agentes Inteligentes no Setor Elétrico
{: .fs-9 }

Um guia tranquilo e pé no chão sobre como colocar **equipes de assistentes de IA** para trabalhar lado a lado com engenheiros em toda a vida de um sistema elétrico: desde planejar quanto vai custar a energia lá na frente até lidar com avalanche de alarmes e religar a rede depois de um apagão.
{: .fs-6 .fw-300 }

**Autores:** Carlos Henrique Valério de Moraes e Zulmar Soares Machado Jr — Universidade Federal de Itajubá (UNIFEI)

![Capa do livro SEP-GPT: Agentes Inteligentes no Setor Elétrico](assets/images/capa-sep-gpt.jpg){: style="max-width: 480px; width: 100%; height: auto; display: block; margin: 1.5rem auto; border-radius: 8px; box-shadow: 0 4px 18px rgba(0,0,0,0.18);" }

---

## Qual é a ideia deste livro (em português claro)?

Se você já ouviu alguém dizer que *"a inteligência artificial vai resolver tudo no setor elétrico sozinha"*, respira fundo e desconfia um pouquinho. A IA de texto é ótima para ler manuais, organizar ideias e conversar — mas ninguém em sã consciência quer uma IA "chutando" se o transformador vai aguentar um curto-circuito.

Por isso, em vez de tratar a IA como uma bola de cristal, este livro apoia tudo em **quatro combinados muito simples**:

1. **Ferramentas que não chutam:** a IA conversa e planeja, mas quem faz as contas sérias são programas tradicionais e confiáveis (fluxo de potência, curto-circuito, despacho, proteção, análise de óleo e oscilografia) — conferidos antes por um "porteiro" automático que barra pedido absurdo.
2. **Trabalho em equipe (multi-agentes):** em vez de um único "faz-tudo" sobrecarregado, cada assistente cuida da sua especialidade e passa a bola na hora certa, às vezes treinando quietinho nos bastidores (*shadow mode*, só olhando e comparando com o operador real).
3. **Boa memória (consulta às fontes certas):** antes de opinar, os assistentes consultam normas técnicas (ONS, ANEEL/PRODIST, IEEE, IEC, ABNT/NBR) e o mapa oficial da rede — como fazer prova com consulta, só que bem mais rápido.
4. **Um ser humano sempre no comando:** a IA fica separada da rede física por um "vidro de proteção" (segregação IT/OT). Ela sugere, resume e alerta, mas quem aperta o botão de verdade é sempre um **profissional responsável** (aprovação humana, ou *HITL*).

---

## Mapa do Livro — O que você vai encontrar em cada capítulo

Pense nesta tabela como o cardápio do restaurante: você pode ler na ordem (do mais leve ao mais prático) ou ir direto ao prato que precisa hoje.

| Capítulo | Título | Do que trata, sem enrolação | Figuras | Prática |
| :--- | :--- | :--- | :--- | :--- |
| **Cap. 0** | [Fundamentos Computacionais, LLMs, Transformers GPT e Infraestrutura Local](docs/cap-00-fundamentos-llms-infra.html) | O que é uma IA de texto, como ela lê por dentro, por que usar Python nas contas e quanta memória de placa de vídeo ela ocupa | Diagrama + Fig. 01 e Fig. 07 | 2 exemplos de padaria + exercícios |
| **Cap. 1** | [Orquestração de Mercados, Leilões e Coordenação Hidrotérmica](docs/mod-01-planejamento/cap-01-mercados-leiloes-hidrotermica.html) | Quanto vale a água no reservatório, preço da energia, leilões, contratos e gás natural | Diagrama + Fig. 02 | 2 exemplos + exercícios |
| **Cap. 2** | [Governança Regulatória, Tarifação e Restrições de Expansão](docs/mod-01-planejamento/cap-02-governanca-regulatoria-tarifacao.html) | Regras do ONS e PRODIST, tarifas branca/verde/azul, bandeiras, contratos de uso da rede e cortes de geração | Diagrama + Fig. 08 | 2 exemplos + exercícios |
| **Cap. 3** | [Expansão de Geração, Cascata Hidráulica, Térmica, Renováveis e LDES](docs/mod-01-planejamento/cap-03-expansao-geracao-ldes.html) | Hidrelétricas, térmicas, eólica, solar, nuclear e formas de guardar energia por muito tempo (H₂/NH₃ e baterias gigantes) | Diagrama + Fig. 09 | 2 exemplos + exercícios |
| **Cap. 4** | [Planejamento da Eletrificação da Demanda e Cargas Flexíveis](docs/mod-01-planejamento/cap-04-eletrificacao-cargas-flexiveis.html) | Carros elétricos (V1G/V2G), *data centers* de IA famintos por energia e fábricas de hidrogênio flexíveis | Diagrama + Fig. 10 | 2 exemplos + exercícios |
| **Cap. 5** | [Modelagem Matricial, Fluxo de Potência e Contingências no Projeto](docs/mod-02-projeto-rede/cap-05-modelagem-matricial-fluxo-contingencias.html) | Como o computador monta a rede, calcula tensões e testa o que acontece se uma linha cair (*N*−1) | Diagrama + Fig. 11 | 2 exemplos + exercícios |
| **Cap. 6** | [Projeto de Linhas de Transmissão, Eletrônica de Potência e Compensação](docs/mod-02-projeto-rede/cap-06-linhas-eletronica-facts-hvdc.html) | Cabos, barriga da linha (flecha), quanto o vento ajuda a resfriar o fio (DLR), FACTS e linhas em corrente contínua (HVDC) | Diagrama + Fig. 12 | 2 exemplos + exercícios |
| **Cap. 7** | [Engenharia Dinâmica, Baixa Inércia e *Grid-Forming*](docs/mod-02-projeto-rede/cap-07-dinamica-baixa-inercia-gfm.html) | Como a rede reage quando falta "peso girando" (inércia) e como inversores modernos ajudam a segurar a frequência | Diagrama + Fig. 03 | 2 exemplos + exercícios |
| **Cap. 8** | [Coordenação de Proteções, QEE, Aterramento e *Arc Flash*](docs/mod-02-projeto-rede/cap-08-protecoes-qee-aterramento-arc-flash.html) | Fazer o relé certo atuar na hora certa, qualidade de energia, aterramento seguro e proteção contra arco elétrico | Diagrama + Fig. 04 | 2 exemplos + exercícios |
| **Cap. 9** | [EMS/DMS/SCADA Orquestrados, Estimação de Estado e FPO](docs/mod-03-operacao-ot/cap-09-ems-dms-scada-estimacao-fpo.html) | Como limpar medições mentirosas, saber o estado real da rede e sugerir o despacho mais econômico em modo sombra | Diagrama + Fig. 13 | 2 exemplos + exercícios |
| **Cap. 10** | [Subestações Digitais, Interoperabilidade e Cibersegurança OT](docs/mod-03-operacao-ot/cap-10-subestacoes-digitais-ciberseguranca-ot.html) | Como os equipamentos "conversam" por rede digital (IEC 61850), relógio super preciso (PTP) e proteção contra invasores | Diagrama + Fig. 14 | 2 exemplos + exercícios |
| **Cap. 11** | [Taxonomia, Supressão de *Alarm Flood* e Correlação Causal](docs/mod-04-alarmes-diagnostico/cap-11-taxonomia-alarm-flood-causal.html) | Como domar uma avalanche de 140 alarmes em 10 minutos sem esconder o que importa — e sem cair em pegadinhas de texto | Diagrama + Fig. 15 | 2 exemplos + exercícios |
| **Cap. 12** | [Orquestração de *Black Start*, Microgrids, VPP e FLISR](docs/mod-04-alarmes-diagnostico/cap-12-black-start-microgrids-vpp-flisr.html) | Como religar tudo depois de um apagão, isolar trechos com defeito e manter hospitais vivos com baterias | Diagrama + Fig. 16 | 2 exemplos + exercícios |
| **Cap. 13** | [Comissionamento, Ensaios e Análise Pós-Falta (RAP)](docs/mod-04-alarmes-diagnostico/cap-13-comissionamento-ensaios-rap.html) | Testes antes de ligar, leitura de registros de falta (COMTRADE/SOE) e montagem do relatório pós-evento | Diagrama + Fig. 17 | 2 exemplos + exercícios |
| **Cap. 14** | [Gestão de Ativos CBM/RCM e Confiabilidade](docs/mod-05-manutencao-resiliencia/cap-14-gestao-ativos-cbm-rcm.html) | Exame de "sangue" do transformador (gases no óleo), risco de falha e onde gastar o orçamento de manutenção | Diagrama + Fig. 06 | 2 exemplos + exercícios |
| **Cap. 15** | [Perdas Técnicas, Não Técnicas e Auditoria de Balanços](docs/mod-05-manutencao-resiliencia/cap-15-perdas-tecnicas-nao-tecnicas.html) | Diferença entre energia perdida por esquentar fio e energia sumida por fraude/erro de leitura — sem acusar inocente | Diagrama + Fig. 18 | 2 exemplos + exercícios |
| **Cap. 16** | [Resiliência Climática, *War-Gaming* e Governança de Frota de Agentes](docs/mod-05-manutencao-resiliencia/cap-16-resiliencia-climatica-governanca-agentes.html) | Como preparar a rede para tempestades extremas e testar se a frota de agentes continua confiável depois de cada atualização | Diagrama + Fig. 05 | 2 exemplos + exercícios |

---

## Como ler as unidades e os exemplos sem se confundir

- **Unidades conhecidas:** usamos o padrão do dia a dia da engenharia elétrica (watts, MW, MWh, volts, kV, segundos e R$/MWh), sempre avisando quando houver conversão.
- **Números didáticos:** os valores dos exemplos resolvidos foram escolhidos para deixar o raciocínio cristalino — em projeto real, troque sempre pelos dados verdadeiros de placa, medição de campo e normas vigentes.

## Laboratórios Práticos (Google Colab)

Quer colocar a mão na massa direto no navegador, sem instalar nada e **sem precisar de chave de API**? Todos os notebooks ficam na pasta `colab/`:

- `colab/lab01_cap00_cap05_pydantic_ybus_nr_n1.ipynb` — Porteiro `pydantic`, memória de placa de vídeo, rede elétrica básica e teste se uma linha cai (*N*−1).
- `colab/lab02_cap01_cap04_hidrotermica_ev_datacenter.ipynb` — Despacho hidrotérmico, VPL, Tarifa Verde vs. Azul e agendamento de carros elétricos (V1G).
- `colab/lab03_cap06_cap08_dlr_rocof_protecao.ipynb` — Capacidade de linhas (SIL/DLR), reação de frequência (RoCoF) e coordenação de relés.
- `colab/lab04_cap09_cap13_wls_alarm_flood_comtrade.ipynb` — Limpeza de medições mentirosas (WLS), erro de relógio (PTP), filtro contra pegadinhas de texto e distância de falta.
- `colab/lab05_cap14_cap16_dga_perdas_resiliencia.ipynb` — Gases no óleo do transformador (DGA), perdas na rede, retorno de inspeções e curva de resiliência.

## Arquivos de Apoio

- [Glossário Técnico e Símbolos](docs/glossario.html)
- [Cheatsheet de Equações e Contratos](docs/cheatsheet.html)
- [Referências Bibliográficas e Normas](docs/referencias.html)
- [Sobre os Autores](docs/autores.html)
