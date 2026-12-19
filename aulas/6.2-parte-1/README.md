# Aula 6.2, Parte 1: Observabilidade, incidentes, desempenho e o laço de volta

**No vídeo:** Alarmes, incidentes e o próximo ciclo com IA: o fim da Operation

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

Depois de cada verificação, onze alarmes acendiam sem avisar ninguém. A pessoa respondeu com uma regra escrita para lê-los, sem mudar os alarmes. Esta parte mostra as quatro últimas etapas da Operation, na execução real do curso.

Nesta parte você vê:
- a observabilidade: a regra para o ruído conhecido, quem olha os alarmes e quando, as metas de serviço e o rastreamento;
- a resposta a incidentes: níveis, papéis, contatos que a etapa não inventou, registro e metas de recuperação;
- a validação de desempenho, quando o ambiente não serve para medir;
- o laço de volta: deriva, custo, os itens para a próxima Ideation, as observações de uso e o fim da execução.

11.4 (commit 61fdb12) no Claude Code 2.1.330, com o Sonnet 5.5, o fim da sessão 7 da execução da Aula 0.2 (20/11/2026), na AWS emulada pelo LocalStack; o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados é um exemplo.

## Reproduza

Esta parte não tem bloco próprio: ela lê o fim da sessão 7 da execução da Aula 0.2. Numa execução sua, as etapas da Operation gravam os documentos em aidlc/spaces/default/intents/(pasta do trabalho)/operation/, uma pasta por etapa. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

Um item do laço de volta diz que o alarme dispara e ninguém fica sabendo. Como isso vira a frase de abertura de uma nova execução?

<details><summary>Uma boa resposta</summary>

Um pedido com o problema e a evidência. Os alarmes disparam e ninguém recebe aviso; o documento dos alarmes mostra onze acesos depois de cada verificação. E o resultado que você quer: aviso só fora das verificações, sem o ruído dos testes. Esse pedido abre uma nova Ideation, como na Aula 3.1.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): core/aidlc-common/stages/operation/observability-setup.md, incident-response.md, performance-validation.md e feedback-optimization.md
- laboratório: Claude Code 2.1.330 com o Sonnet 5.5, sessão 7 de 20/11/2026 (consultados em 23/11/2026)
