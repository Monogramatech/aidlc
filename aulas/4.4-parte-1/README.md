# Aula 4.4, Parte 1: Engenharia reversa e as práticas do time

**No vídeo:** IA em projeto que já existe: engenharia reversa e as práticas do time

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

O agente terminou a leitura do código com um aviso: registrou a leitura como completa, mas leu a fundo só parte do projeto. Esta parte mostra o AI-DLC num projeto que já tem código, numa sessão real do curso com o próprio app de chamados, só com o código.

Nesta parte você vê:
- como o AI-DLC decide que o projeto já tem código, e quando a sua palavra vence;
- a engenharia reversa: o que ela lê, os nove documentos que escreve e onde a leitura fica guardada;
- por que conferir o registro do que foi lido, e como uma correção sua vira regra do projeto;
- a descoberta das práticas do time: o que sai da evidência, o que ela pergunta e o que vai para a memória;
- por que, aqui, a evidência não poupou perguntas: dez no arquivo, contra cinco no projeto novo.

11.4 (commit 61fdb12) no Claude Code 2.1.330, com o Sonnet 5.5, no escopo classic, sessão de 22/11/2026; o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados e o time são exemplos.

## Reproduza

Esta parte não tem bloco próprio: a sessão usou uma cópia do app de chamados do curso, só com o código, que não vai ao repositório. Num projeto seu que já tenha código, peça com /aidlc classic e o seu pedido; a engenharia reversa grava os documentos em aidlc/spaces/default/codekb/(repositório)/, e a descoberta de práticas grava as práticas aprovadas em aidlc/spaces/default/memory/. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

O que muda numa Inception quando o projeto já tem código? Uma pista: a primeira rodada de requisitos perguntou o fuso horário do período.

<details><summary>Uma boa resposta</summary>

As etapas seguintes partem da leitura. A análise de requisitos abriu com o que o código já diz, e perguntou só o resto. A pergunta do fuso veio da leitura: Brasília na tela, horário universal no servidor. Um chamado fechado na última noite do mês pode cair no seguinte. E cabe a você conferir o registro da leitura antes de confiar nela.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): core/aidlc-common/stages/initialization/workspace-detection.md, inception/reverse-engineering.md e inception/practices-discovery.md, core/aidlc-common/protocols/stage-protocol-learnings.md e docs/guide/05-scopes-and-depth.md
- laboratório: Claude Code 2.1.330 com o Sonnet 5.5, sessão de 22/11/2026 (consultados em 22/11/2026)
