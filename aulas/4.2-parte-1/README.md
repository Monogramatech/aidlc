# Aula 4.2, Parte 1: Design de domínio: componentes e decisões registradas

**No vídeo:** Design de domínio com IA: componentes, decisões e quem decide

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

Três vezes nesta etapa, o agente recomendou uma opção, e a pessoa escolheu outra. Uma dessas escolhas criou um perfil novo no app, e o revisor voltou a ela. Esta parte abre o desenho do domínio, na execução real do curso.

Nesta parte você vê:
- quando o desenho do domínio roda, quem lidera e quem revisa;
- as sete perguntas, cada uma com o rótulo de quem decide e uma opção recomendada pelo agente;
- o catálogo de componentes, o diagrama de quem chama quem, o dono de cada dado e o grafo sem ciclo;
- as oito decisões de arquitetura registradas, com contexto, alternativas e consequências;
- a revisão de arquitetura, com seis achados, e o aviso escrito antes da aprovação.

11.4 (commit 61fdb12) no Claude Code, com o Sonnet 5.5, a sessão 3 da execução da Aula 0.2 (19/11/2026); o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados é um exemplo.

## Reproduza

Esta parte não tem bloco próprio: ela lê a sessão 3 da execução da Aula 0.2. Numa execução sua, o desenho do domínio grava as perguntas, os componentes, as decisões e a rastreabilidade em aidlc/spaces/default/intents/(pasta do trabalho)/inception/domain-design/, e a revisão em reviews/. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

A fila precisa carregar em até dois segundos, com 200 chamados abertos. Que decisões deste desenho põem essa meta em risco, e por quê?

<details><summary>Uma boa resposta</summary>

A urgência calculada a cada leitura, com as regras lidas do banco a cada cálculo. Cada carga da fila recalcula todos os chamados abertos. E o componente de chamados busca o tipo de cliente de cada chamado, um por um. O revisor apontou esse risco num dos achados menores. Na Construction, a fila leu regras e clientes uma vez por carga. A meta não passou no emulador, mas a função levou cerca de 32 milissegundos.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): core/aidlc-common/stages/inception/domain-design.md
- laboratório: Claude Code 2.1.329 com o Sonnet 5.5, sessão 3 de 19/11/2026 (consultados em 22/11/2026)
