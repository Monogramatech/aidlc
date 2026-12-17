# Aula 5.3, Parte 1: Build and Test, o pipeline de CI e o terceiro gate

**No vídeo:** Testes que falham com tudo passando: o Build and Test e o CI com IA

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

Todos os comandos de build e teste passaram. Mesmo assim, a etapa de testes da solução terminou com a palavra falhou. Esta parte mostra o fim da Construction, na execução real do curso.

Nesta parte você vê:
- o Build and Test: os testes das três Units juntas, a estratégia de teste (mínima, padrão, abrangente) e a matriz que confere meta por meta;
- por que a etapa falha com todos os comandos passando, e o que conta como meta sem verificação;
- a falha aceita pela pessoa, com o motivo por escrito, sem afrouxar a meta nem o código;
- as perguntas da integração contínua (CI), respondidas por quem trabalha sozinho;
- o terceiro gate de verificação, da Construction para a Operation, e as exceções que seguem adiante.

11.4 (commit 61fdb12) no Claude Code 2.1.330, com o Sonnet 5.5, a sessão 6 da execução da Aula 0.2 (20/11/2026); o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados é um exemplo.

## Reproduza

Esta parte não tem bloco próprio: ela lê a sessão 6 da execução da Aula 0.2. Numa execução sua, o Build and Test grava os resultados e a matriz de metas em aidlc/spaces/default/intents/(pasta do trabalho)/construction/build-and-test/, o CI em construction/ci-pipeline/, e a checagem da fronteira em verification/. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

Uma Unit não terminou a geração de código. O que o Build and Test faz?

<details><summary>Uma boa resposta</summary>

Ele não começa. A definição diz que ele roda uma vez, depois que todas as etapas de todas as Units terminam. E a primeira checagem do terceiro gate: todas as Units construídas e testadas. Uma Unit pela metade trava a passagem para a Operation.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): core/aidlc-common/stages/construction/build-and-test.md, ci-pipeline.md e code-generation.md (os volumes por estratégia)
- laboratório: Claude Code 2.1.330 com o Sonnet 5.5, sessão 6 de 20/11/2026 (consultados em 23/11/2026)
