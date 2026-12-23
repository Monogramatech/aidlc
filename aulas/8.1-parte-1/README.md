# Aula 8.1, Parte 1: Da ideia à especificação

**No vídeo:** Da ideia à especificação com o AI-DLC: um projeto do zero

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

Uma frase de pedido virou uma especificação com 28 requisitos e 19 pontos ainda sem decisão, antes de qualquer linha de código. Esta parte começa o projeto integrador do curso: uma ferramenta de linha de comando que lê uma lista de tarefas e sugere a prioridade de cada uma (exemplo).

Nesta parte você vê:
- o plano do escopo mvp num projeto novo: 12 etapas na Ideation e na Inception, 8 que rodaram e 4 que ficaram de fora, cada uma com o motivo na auditoria;
- a diferença entre pendência e suposição, e uma pendência que entrou por engano;
- a virada do ano: o critério de aceite que um código errado passaria, e o caso que faltava;
- os três componentes, a data que chega de fora, uma Unit, um Bolt e o comando de verificação;
- quem respondeu: o que a auditoria registra sobre um turno humano, e o que ela não prova.

Aviso: nesta execução, outro agente respondeu às perguntas e aos gates, no lugar de uma pessoa. O vídeo conta isso no começo e explica no fim o que muda. No seu projeto, quem responde é você.

Laboratório: aidlc-workflows v2.11.4 (commit 61fdb12) no Claude Code, com o Sonnet 5.5 e o 5.6, numa sessão de 22 e 23/12/2026; o repositório suporta outros harnesses, e o curso usa um, sem ranking.

## Reproduza

Esta parte não tem bloco próprio. Num projeto seu, vazio, ponha o documento do produto dentro do projeto e o do ambiente técnico em aidlc/spaces/default/knowledge/aidlc-shared/; depois peça no Claude Code /aidlc-mvp e uma frase com a sua ideia. As paradas são do mesmo tipo; as perguntas, os textos e as etapas condicionais mudam. Leia cada revisão antes de responder ao gate. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

Hoje é dois de janeiro, e a tarefa diz pagar até vinte e oito de dezembro, sem o ano. Pela regra, qual é a prioridade?

<details><summary>Uma boa resposta</summary>

Baixa. Sem o ano, vale o ano atual, e o vinte e oito de dezembro deste ano ainda está longe. Só que a conta pode ter vencido há cinco dias. Um código que cumpre a regra manda esse prazo perdido para o fim da lista. Era o ponto grave da última revisão. O revisor pediu para confirmar com a pessoa se esse é o resultado esperado. A resposta foi aprovar, e o ponto ficou gravado como risco aceito. É o tipo de decisão que só enxerga quem lê a revisão.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): docs/guide/05-scopes-and-depth.md, docs/guide/07-interaction-modes.md, docs/guide/17-skills.md, core/scopes/aidlc-mvp.md e core/knowledge/aidlc-shared/audit-format.md
- laboratório: Claude Code com o Sonnet 5.5 e o 5.6, sessão 1 do projeto integrador, de 22 e 23/12/2026 (consultados em 23/12/2026)
