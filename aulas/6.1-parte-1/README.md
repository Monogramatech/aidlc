# Aula 6.1, Parte 1: Pipeline de deploy, ambientes e a execução do deploy

**No vídeo:** Do código ao ambiente com IA: entrega contínua e o caminho de volta

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

Até a Operation, o projeto não tinha nenhum commit. O primeiro saiu na implantação, com 767 arquivos, e ganhou a marca de último estado bom. Esta parte mostra as três primeiras etapas da Operation, na execução real do curso.

Nesta parte você vê:
- a entrega contínua: onde a implantação mora, como marcar o último estado bom, como reverter e o que fazer quando a fumaça falha;
- o ambiente recriado do zero, e as metas que a etapa de testes não pôde provar;
- a implantação: o primeiro commit, a marca, a checagem de saúde e o que ficou para a próxima aula;
- o roteiro de reversão, escrito antes do primeiro problema.

11.4 (commit 61fdb12) no Claude Code 2.1.330, com o Sonnet 5.5, o fim da sessão 6 e a sessão 7 da execução da Aula 0.2 (20/11/2026), na AWS emulada pelo LocalStack; o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados é um exemplo.

## Reproduza

Esta parte não tem bloco próprio: ela lê o fim da sessão 6 e a sessão 7 da execução da Aula 0.2. Numa execução sua, as etapas da Operation gravam os documentos em aidlc/spaces/default/intents/(pasta do trabalho)/operation/, uma pasta por etapa. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

O que um roteiro de reversão precisa dizer para servir às três da manhã?

<details><summary>Uma boa resposta</summary>

Uma boa resposta, no roteiro desta execução: quando usar, que falha leva a que passo, e o que conferir antes de reverter. Depois, os passos, do caso comum ao estado inconsistente, e o primeiro commit, que não tem para onde voltar. E o que a reversão não faz.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): core/aidlc-common/stages/operation/deployment-pipeline.md, environment-provisioning.md e deployment-execution.md
- laboratório: Claude Code 2.1.330 com o Sonnet 5.5, sessões 6 e 7 de 20/11/2026 (consultados em 23/11/2026)
