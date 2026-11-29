# Aula 2.2, Parte 1: Spaces, intents e o registro de cada trabalho

**No vídeo:** O que o AI-DLC grava no seu projeto: a pasta aidlc, spaces e intents

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

Depois da execução da Aula 0.2, a pasta aidlc do projeto guardava um trabalho só, com as 32 etapas concluídas. Esta parte abre essa pasta e mostra onde cada coisa ficou guardada.

Nesta parte você vê:
- as duas pastas que o AI-DLC cria: a do motor, na pasta do harness, e a pasta neutra aidlc;
- o space default: o método do time, o conhecimento e o registro de cada trabalho;
- o intent: um trabalho por pasta, com o estado, a auditoria e uma pasta por fase;
- o que vai para o Git e o que fica só na sua máquina (os cursores e o rascunho da execução);
- por que o nome do arquivo de auditoria merece cuidado.

11.4 (commit 61fdb12) no Claude Code, com o Sonnet 5.5, a cópia final da execução da Aula 0.2 (20/11/2026); o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados é um exemplo.

## Reproduza

Esta parte não tem bloco próprio: ela lê a pasta aidlc da execução da Aula 0.2. Numa execução sua, a pasta fica em aidlc/spaces/default/intents/ do seu projeto. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

Com o seu trabalho no meio, você faz o commit de tudo. Uma colega clona o repositório. Ela já está no seu trabalho?

<details><summary>Uma boa resposta</summary>

Ainda não. Ela tem o trabalho inteiro, mas o cursor do trabalho ativo ficou na sua máquina. Ela escolhe o trabalho pelo nome, e ele segue da etapa onde você parou, porque o estado foi no commit. Se ela não escolher, o AI-DLC pergunta qual.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): docs/guide/03-spaces-and-intents.md, docs/guide/10-state-and-audit.md e AGENTS.md
- laboratório: Claude Code 2.1.327 a 2.1.330 com o Sonnet 5.5, cópia final de 20/11/2026 (consultados em 22/11/2026)
