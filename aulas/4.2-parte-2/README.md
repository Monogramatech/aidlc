# Aula 4.2, Parte 2: Units of Work e contratos: o que dá para construir separado

**No vídeo:** Units of Work e contratos com IA: o que dá para construir separado

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

Numa das perguntas, a pessoa não escolheu opção: escreveu que o Terraform só entraria na camada de Construction. O agente viu duas leituras nessa frase e perguntou de novo. Esta parte abre a geração das Units of Work e o desenho dos contratos, na execução real do curso.

Nesta parte você vê:
- o que é uma Unit of Work e quando uma Unit depende de outra;
- as nove perguntas da etapa, duas delas nascidas no caminho: o corte por camada contra o esqueleto, e a resposta ambígua;
- o grafo das três Units, o mapa das histórias e o que o revisor achou fora do grafo;
- os contratos: o dono, as rotas, quem usa o app, os erros e a chave contra chamado duplicado;
- duas perguntas do contrato que nasceram da revisão anterior, e o que a Construction fez com os achados.

11.4 (commit 61fdb12) no Claude Code, com o Sonnet 5.5, a sessão 3 da execução da Aula 0.2 (19/11/2026); o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados é um exemplo.

## Reproduza

Esta parte não tem bloco próprio: ela lê a sessão 3 da execução da Aula 0.2. Numa execução sua, a geração das Units grava as Units, o mapa de dependências, o mapa das histórias e a rastreabilidade em aidlc/spaces/default/intents/(pasta do trabalho)/inception/units-generation/, e os contratos em inception/contract-design/, cada uma com a revisão em reviews/. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

Imagine que duas Units dependem uma da outra. O que isso diz sobre o corte?

<details><summary>Uma boa resposta</summary>

O corte não separou as duas. Cada uma precisa da outra para passar nos testes, e nenhuma pode vir primeiro. Como entre os componentes da Parte 1, as setas entre Units não podem fechar um ciclo. Uma checagem automática confere o bloco das dependências, no gate da etapa. Uma saída é juntar as duas numa Unit; outra é levar a parte comum para uma Unit nova. Nesta execução, apareceu uma dependência ao contrário. A infraestrutura cria as tabelas, mas o formato vem da Unit das regras, que depende da infraestrutura. O revisor apontou isso nas Units, e de novo nos contratos. Na Construction, a infraestrutura criou as tabelas com uma chave provisória. Depois, a Unit das regras trocou o formato nos arquivos da infraestrutura, fora da própria pasta.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): core/aidlc-common/stages/inception/units-generation.md e contract-design.md, docs/guide/glossary.md
- laboratório: Claude Code 2.1.329 com o Sonnet 5.5, sessão 3 de 19/11/2026 (consultados em 22/11/2026)
