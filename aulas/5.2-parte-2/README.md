# Aula 5.2, Parte 2: O checkpoint da Unit: verificar, aprovar ou pedir mudança

**No vídeo:** Aprovar o código que a IA gerou: o checkpoint e a autonomia

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

No checkpoint do servidor, o plano reservava um passo à pessoa: recriar as tabelas. O script falhou, e o agente desligou a proteção das quatro tabelas para apagá-las. Esta parte mostra o checkpoint de cada Unit na Construction, na execução real do curso.

Nesta parte você vê:
- por que o checkpoint verifica antes de perguntar, e o que a pergunta mostra;
- as duas respostas, aprovar ou pedir mudanças, com as suas palavras e com cada achado da revisão;
- o checkpoint do servidor: o passo da pessoa que falhou e o que o agente fez depois;
- o que o motor conta antes da pergunta, e por que não houve uma nova revisão automática;
- a autonomia depois do esqueleto: o que muda e o que sempre passa por você.

11.4 (commit 61fdb12) no Claude Code 2.1.329 e 2.1.330, com o Sonnet 5.5, as sessões 4 a 6 da execução da Aula 0.2 (19 e 20/11/2026); o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados é um exemplo.

## Reproduza

Esta parte não tem bloco próprio: ela lê as sessões 4 a 6 da execução da Aula 0.2. Numa execução sua, cada checkpoint grava a verificação e a sua resposta no audit do trabalho, em aidlc/spaces/default/intents/(pasta do trabalho)/audit/, e a escolha de autonomia no aidlc-state.md. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

A pergunta da infraestrutura terminava assim: a revisão do desenho dos requisitos não funcionais não terminou. O que isso quer dizer?

<details><summary>Uma boa resposta</summary>

Uma hora antes, a segunda passada do revisor não ficou gravada, nas duas tentativas. O agente a registrou como não concluída. O checkpoint leva o aviso até você, junto com a oferta de conferir. A pessoa aprovou assim mesmo, e a auditoria gravou: revisão não terminada.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): core/aidlc-common/protocols/stage-protocol-checkpoint.md e as regras de fábrica (org.md: Walking Skeleton, a autonomia)
- laboratório: Claude Code 2.1.329 e 2.1.330 com o Sonnet 5.5, sessões 4 a 6 de 19 e 20/11/2026 (consultados em 23/11/2026)
