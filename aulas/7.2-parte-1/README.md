# Aula 7.2, Parte 1: Os padrões da empresa dentro do AI-DLC

**No vídeo:** Os documentos do seu time no AI-DLC: conhecimento e catálogo

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

A primeira pergunta do agente já chegou respondida: seis pontos que vieram de um documento do time, para a pessoa só confirmar. Esta parte mostra os dois jeitos de pôr o que o time já escreveu dentro do trabalho, com uma sessão nova.

Nesta parte você vê:
- a pasta de conhecimento do space: a pasta compartilhada, a pasta de um agente e por que ela entra sem cadastro;
- o catálogo de documentos: o comando que cataloga, a cópia do time, o índice do AI-DLC e o aviso de que nome e texto de documento valem como dado;
- a análise de requisitos que confere as perguntas com o documento, a premissa que o agente tomou sem perguntar e onde ela aparece;
- o glossário na pasta do agente de produto, a palavra do time no trabalho e a pergunta no gate para saber o que a etapa usou;
- a diferença entre conhecimento e regra, e a faxina de cada trimestre.

11.4 (commit 61fdb12) no Claude Code, com o Sonnet 5.5, numa sessão de 07/12/2026 com um documento de padrões e um glossário (exemplos); o repositório suporta outros harnesses, e o curso usa um, sem ranking. O app de chamados é um exemplo.

## Reproduza

Esta parte não tem bloco próprio: os dois arquivos da sessão são exemplos do curso. Num projeto seu, ponha um arquivo em aidlc/spaces/(space)/knowledge/aidlc-shared/ (vale para todos os agentes) ou numa pasta com o nome exato de um agente; para catalogar um documento do time, peça no Claude Code /aidlc knowledge onboard e o caminho do arquivo, e confira com /aidlc knowledge list. A instalação e a configuração do AI-DLC 2.11.4 estão testadas na descrição da Aula 0.1. Rodar o agente consome o seu plano ou a sua API.

## Exercício

Você cria a pasta do glossário com o nome curto, produto, em vez do nome completo do agente de produto. O que acontece?

<details><summary>Uma boa resposta</summary>

O glossário não entra. O guia pede o nome exato do agente de produto. Com outro nome, o AI-DLC ignora a pasta sem avisar. Por isso, confira no gate de uma etapa do agente de produto, com a pergunta da sessão. Se o glossário não aparecer, revise o nome da pasta.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): docs/guide/08-knowledge.md, core/aidlc-common/protocols/stage-protocol.md e core/tools/aidlc-orchestrate.ts
- laboratório: Claude Code com o Sonnet 5.5, sessão da Aula 7.2 de 07/12/2026 e as listas de leitura da execução de 18 a 20/11/2026 (consultados em 07/12/2026)
