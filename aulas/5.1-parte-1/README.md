# Aula 5.1, Parte 1: Design funcional, requisitos não funcionais e infraestrutura

**No vídeo:** Design antes do código com IA: regras, requisitos e infraestrutura

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

Antes de o servidor ganhar uma linha de código, a pessoa acrescentou dois requisitos de operação: logs que seguem uma requisição de ponta a ponta, e um roteiro para o alarme. Esta parte abre as etapas de desenho de cada Unit na Construction, na execução real do curso.

Nesta parte você vê:
- por que a Construction faz uma Unit de cada vez, e como trocar para uma etapa de cada vez;
- as quatro etapas de desenho, quando cada uma roda, e o ciclo de perguntas, resumo, documentos e revisão;
- o design funcional do servidor: nove perguntas, três documentos e o que a revisão achou;
- os requisitos não funcionais, com a observabilidade entrando como requisito antes do código;
- o desenho dos requisitos e da infraestrutura, e os pontos graves que a revisão pegou antes de existir o código do servidor.

11.4 (commit 61fdb12) no Claude Code 2.1.329 e 2.1.330, com o Sonnet 5.5, as sessões 4 a 6 da execução da Aula 0.2 (19 e 20/11/2026); o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados é um exemplo.

## Reproduza

Esta parte não tem bloco próprio: ela lê as sessões 4 a 6 da execução da Aula 0.2. Numa execução sua, cada Unit grava as etapas de desenho em aidlc/spaces/default/intents/(pasta do trabalho)/construction/(Unit)/, com as perguntas, os documentos e as revisões de cada etapa. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

Em que etapa entra responder em menos de dois segundos?

<details><summary>Uma boa resposta</summary>

Nos requisitos não funcionais do servidor. A meta já vinha da Inception, como na Aula 4.1, e aqui ganhou o detalhe do que entra na conta. Vale até para a primeira requisição, depois de a função ficar parada. O desenho listou o que gasta esse tempo, e a etapa de teste mede, na Aula 5.3.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): core/aidlc-common/stages/construction/functional-design.md, nfr-requirements.md, nfr-design.md e infrastructure-design.md, core/aidlc-common/stages/inception/delivery-planning.md, docs/guide/04-phases-and-stages.md
- laboratório: Claude Code 2.1.329 e 2.1.330 com o Sonnet 5.5, sessões 4 a 6 de 19 e 20/11/2026 (consultados em 22 e 23/11/2026)
