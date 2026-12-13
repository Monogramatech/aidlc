# Aula 4.3, Parte 1: Bolts, o comando de verificação e o segundo gate

**No vídeo:** Plano de entrega com IA: Bolts e o comando que verifica cada pedaço

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

O plano de entrega cortou três Units of Work em cinco Bolts. Na Construction, o registro não tem nenhum evento de Bolt: o motor percorreu as Units. Esta parte abre a última etapa da Inception, a Delivery Planning, na execução real do curso.

Nesta parte você vê:
- por que a etapa pergunta: o mapa das Units diz o que vem antes, e o que entregar primeiro é julgamento humano;
- o que é um Bolt e o que o plano registra para cada um: o que o deixa pronto, a hipótese, a demonstração e o que vem antes;
- por que o motor da Construction segue as Units, e para quem serve o plano de Bolts;
- o comando de verificação: adiado num projeto novo, proposto e aprovado no primeiro checkpoint, o mesmo em toda Unit;
- a checagem da passagem para a Construction, quem libera essa passagem e por que conferir a data do arquivo.

11.4 (commit 61fdb12) no Claude Code, com o Sonnet 5.5, as sessões 3 a 6 da execução da Aula 0.2 (19 e 20/11/2026); o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados e o time são exemplos.

## Reproduza

Esta parte não tem bloco próprio: ela lê as sessões 3 a 6 da execução da Aula 0.2. Numa execução sua, a Delivery Planning grava o plano de Bolts, a alocação, os riscos e o mapa de dependências externas em aidlc/spaces/default/intents/(pasta do trabalho)/inception/delivery-planning/, e a checagem da passagem em verification/phase-check-inception.md. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

Por que o comando de verificação precisa da sua aprovação, em vez de o agente escolher na hora de verificar?

<details><summary>Uma boa resposta</summary>

Sem você, quem construiu escolheria a régua depois de ver o trabalho. E um comando mais estreito passaria. Com a sua aprovação, o comando fica gravado e vale para todo checkpoint. Trocar exige uma decisão nova sua, mesmo quando a Construction continua automaticamente, como na Aula 1.4. Na falha do esqueleto, o agente escreveu que não tinha reduzido o comando. O script mudou de novo depois, e o relatório final contou.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): core/aidlc-common/stages/inception/delivery-planning.md e docs/guide/glossary.md
- laboratório: Claude Code 2.1.329 e 2.1.330 com o Sonnet 5.5, sessões 3 a 6 de 19 e 20/11/2026 (consultados em 22/11/2026)
