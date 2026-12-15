# Aula 5.2, Parte 1: O plano de código, a geração e o esqueleto que anda

**No vídeo:** Código gerado por IA com aprovação: o plano, os testes e o esqueleto

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

No plano de código do servidor, a pessoa pediu três mudanças antes de aprovar. Uma delas: os testes de desempenho na AWS emulada só avisam, sem parar a verificação. Esta parte abre a geração de código de cada Unit na Construction, na execução real do curso.

Nesta parte você vê:
- o plano de código que vem antes de qualquer arquivo: os passos ligados aos requisitos, o resumo e as três saídas da pergunta;
- por que a geração não começa antes da sua aprovação, e o que a pessoa mudou no plano do servidor;
- o contrato de testes: testar depois de cada camada, o piso de 80% do escopo feature e quem julga o piso;
- o subagente desenvolvedor, novo a cada Unit, e o que o resumo e a revisão contam depois (o maestro e o subagente, como na Aula 1.3);
- o esqueleto que anda: a primeira Unit, verificada e aprovada antes das outras.

11.4 (commit 61fdb12) no Claude Code 2.1.329 e 2.1.330, com o Sonnet 5.5, as sessões 4 a 6 da execução da Aula 0.2 (20/11/2026); o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados é um exemplo.

## Reproduza

Esta parte não tem bloco próprio: ela lê as sessões 4 a 6 da execução da Aula 0.2. Numa execução sua, a geração de código de cada Unit grava o plano, as instruções de teste, o resumo do código e a revisão em aidlc/spaces/default/intents/(pasta do trabalho)/construction/(Unit)/code-generation/, e o código fica na raiz do projeto. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

O resumo do plano da infraestrutura trazia duas chaves técnicas que nenhum requisito pedia. Por que isso vem no resumo que você aprova?

<details><summary>Uma boa resposta</summary>

O que nada pede é decisão sua. A definição manda pôr numa linha própria do resumo, com a contagem primeiro, antes de qualquer código. Onde mudar o esquema é difícil de desfazer, ali é a sua única chance de dizer não. Era a chave provisória da Aula 4.2, e trocá-la recria as tabelas.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): core/aidlc-common/stages/construction/code-generation.md, as regras padrão (org.md: Walking Skeleton e Testing Posture), docs/guide/glossary.md e 05-scopes-and-depth.md
- laboratório: Claude Code 2.1.329 e 2.1.330 com o Sonnet 5.5, sessões 4 a 6 de 20/11/2026 (consultados em 23/11/2026)
