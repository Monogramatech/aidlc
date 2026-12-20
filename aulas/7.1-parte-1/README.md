# Aula 7.1, Parte 1: Uma correção vira regra: memória, regras e sensores

**No vídeo:** Quando a sua correção vira regra: memória, regras e checagens do agente

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

Uma correção feita num gate virou uma linha na memória do projeto, e a etapa seguinte já recebeu essa regra. Esta parte abre o mecanismo, com a sessão da Aula 4.4 e a execução das Aulas 3 a 6.

Nesta parte você vê:
- as camadas de regras: as de fábrica, as do time, as do projeto e as de cada fase, e por que elas se somam;
- a pergunta depois da correção, as três respostas e por que nenhuma muda as regras de fábrica;
- a linha gravada, o evento na auditoria e a etapa seguinte que já recebe a regra;
- as checagens: o que são, as seis que só avisam, a que falhou na primeira etapa e o gate que abriu assim mesmo.

11.4 (commit 61fdb12) no Claude Code 2.1.330, com o Sonnet 5.5, a sessão da Aula 4.4 (22/11/2026) e a execução das Aulas 3 a 6 (18 a 20/11/2026); o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados é um exemplo.

## Reproduza

Esta parte não tem bloco próprio: ela lê a sessão da Aula 4.4 e a execução da Aula 0.2. Numa execução sua, as regras do time e do projeto ficam em aidlc/spaces/(space)/memory/ (team.md e project.md), e cada regra aprendida deixa um evento na auditoria do trabalho. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

Você corrige um nome de campo errado num documento. O agente vai perguntar se você quer guardar a correção?

<details><summary>Uma boa resposta</summary>

Não. O guia diz que correção pontual, como um nome errado, não vira pergunta. Quem julga é a leitura do agente, sem lista de palavras-chave. No plano de entrega, os pedidos mudavam o conteúdo do plano, como a tabela de urgência. E, se quiser guardar algo, peça: ele guarda sem perguntar e diz onde.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): docs/guide/09-rules-and-the-learning-loop.md, docs/guide/12-cli-commands.md, core/aidlc-common/protocols/stage-protocol-learnings.md e core/tools/aidlc-lib.ts
- laboratório: Claude Code com o Sonnet 5.5, sessão da Aula 4.4 de 22/11/2026 e execução de 18 a 20/11/2026 (consultados em 23/11/2026)
