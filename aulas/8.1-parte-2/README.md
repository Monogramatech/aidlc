# Aula 8.1, Parte 2: Do plano ao código verificado

**No vídeo:** Do plano ao código verificado com o AI-DLC: um projeto do zero

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

32 testes passando e uma revisão que disse "pronto", com cinco pontos em aberto que a tela de aprovação não mostrou. Esta parte faz a Construction inteira do projeto integrador do curso: uma ferramenta de linha de comando que lê uma lista de tarefas e sugere a prioridade de cada uma (exemplo).

Nesta parte você vê:
- as 19 pendências da Parte 1 virando respostas antes do código, e o resumo em que corrigir custou uma frase;
- o plano de código: as escolhas que ninguém decidiu e as regras que ficaram sem teste;
- os testes das regras escritos antes do código, falhando e depois passando;
- o checkpoint: os cinco pontos no arquivo da revisão, o pedido de mudança e os 20 minutos até a aprovação voltar;
- a frase "Aprovação registrada" sem uma pergunta antes, e o que conferir no plano;
- a verificação final, com 12 de 13 metas cumpridas, e quatro listas passadas pelo programa pronto.

Laboratório: aidlc-workflows v2.11.4 (commit 61fdb12) no Claude Code, com o Sonnet 5.6, numa sessão de 24/12/2026; o repositório suporta outros harnesses, e o curso usa um, sem ranking.

## Reproduza

Esta parte não tem bloco próprio: ela continua o projeto da Parte 1. No seu projeto, com a Inception aprovada, abra o Claude Code na mesma pasta e peça /aidlc para seguir até a Construction. As paradas são do mesmo tipo; as perguntas, os textos e os tempos mudam. Antes de cada aprovação, abra o arquivo da revisão da etapa, na pasta reviews. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

Imagine um teste do tempo com mil linhas iguais, e o programa termina em menos de um segundo. O que ele mediu?

<details><summary>Uma boa resposta</summary>

Uma tarefa só. O programa junta as repetidas, como na terceira lista, e esse teste nunca mede mil tarefas. O revisor viu isso nos requisitos, antes do código. Depois, uma pergunta propôs mil tarefas diferentes, e a resposta escolheu três medições: vale a do meio. E o teste do projeto confere se saíram mil tarefas. É a pergunta da Parte 1, agora para os testes: que código errado ele deixaria passar?

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): docs/guide/05-scopes-and-depth.md, docs/guide/12-cli-commands.md, docs/guide/13-customization.md e core/aidlc-common/stages/construction/code-generation.md
- laboratório: Claude Code com o Sonnet 5.6, sessão 2 do projeto integrador, de 24/12/2026 (consultados em 24/12/2026)
