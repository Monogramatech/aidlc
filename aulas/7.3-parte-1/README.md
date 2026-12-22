# Aula 7.3, Parte 1: Retomar, refazer e pular: o registro que permite voltar

**No vídeo:** Fechou a conversa? O agente continua de onde parou

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

Esta execução atravessou dezenove conversas, e em dezessete das dezoito retomadas o motor disse ao agente onde o trabalho tinha parado. Esta parte mostra o que guarda a posição, o que guarda a história e como a retomada acontece.

Nesta parte você vê:
- o arquivo de estado: as seções, as caixas de cada etapa e a etapa fora do plano;
- a auditoria: o que ela registra, o turno humano, o nome do Git e por que a trava de escrita não é segurança;
- a retomada nas conversas novas, o que se perde e a ordem de leitura;
- refazer, pular e recomeçar, pelo guia.

11.4 (commit 61fdb12) no Claude Code, com o Sonnet 5.5, a execução da Aula 0.2 inteira (18 a 20/11/2026), na AWS emulada pelo LocalStack; o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados é um exemplo.

## Reproduza

Esta parte não tem bloco próprio: ela lê a execução da Aula 0.2. Numa execução sua, o arquivo de estado fica em aidlc/spaces/(space)/intents/(pasta do trabalho)/aidlc-state.md, e a auditoria na pasta audit ao lado. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

O arquivo de estado se corrompeu no meio do trabalho. Dá para saber em que etapa você estava?

<details><summary>Uma boa resposta</summary>

Dá. O guia diz que a auditoria permite reconstruir o estado, pelos eventos de começo e de fim de cada etapa. E os dois vão para o Git, como a Aula 2.2 mostrou. A história que reconstrói a posição viaja junto com o projeto.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): docs/guide/10-state-and-audit.md, 11-session-management.md e 12-cli-commands.md, core/aidlc-common/protocols/stage-protocol-recovery.md e core/tools/aidlc-orchestrate.ts
- laboratório: Claude Code com o Sonnet 5.5, execução de 18 a 20/11/2026 (consultados em 23/11/2026)
