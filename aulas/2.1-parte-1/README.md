# Aula 2.1, Parte 1: Instalar, configurar o harness e conferir com o doctor

**No vídeo:** Instalar o AI-DLC na versão certa: instalador, config e doctor

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

Antes do primeiro pedido, o AI-DLC conferiu a máquina e o projeto: zero problemas e dois avisos. Esta parte mostra cada passo que deixou a pasta assim, no Windows, na versão 2.11.4 do curso.

Nesta parte você vê:
- o instalador pelo endereço da versão, e por que o PowerShell pede a liberação de script só naquela janela;
- onde o AI-DLC se instala e como ele entra no PATH da sua conta;
- como conferir, voltar e prender a versão (aidlc version, aidlc use, aidlc config --pin), e por que não rodar aidlc update durante o curso;
- a configuração do projeto para o Claude Code, com uma identidade Git neutra e o perfil de modelos equilibrado;
- como ler o aidlc doctor: o que cada aviso quer dizer e quando ele some.

Laboratório: aidlc-workflows v2.11.4 (commit 61fdb12) no Windows PowerShell, as saídas de terminal da Aula 0.1 (18/11/2026); o repositório suporta outros harnesses, e o curso usa o Claude Code, sem ranking.

## Reproduza

Os comandos desta parte são os da Aula 0.1, testados numa pasta limpa em 18/11/2026 (Windows PowerShell, sem administrador). Abra um PowerShell novo depois da instalação. Rodar o agente consome o seu plano ou a sua API.

## Exercício

Você instalou o AI-DLC no Windows, e o terminal do seu editor não acha o comando aidlc. Por quê, e o que fazer?

<details><summary>Uma boa resposta</summary>

O instalador pôs a pasta no PATH da conta. Mas um terminal ou um editor que já estava aberto guarda o PATH antigo. Feche o programa de vez e abra de novo: uma aba nova não basta. Se outro comando aidlc vier antes, o instalador diz qual. Outra saída é rodar o comando pelo caminho completo, na pasta do aidlc dentro dos dados da sua conta.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): docs/guide/18-install-and-lifecycle.md, docs/guide/01-getting-started.md e docs/guide/15-troubleshooting.md
- laboratório: Windows PowerShell, saídas de terminal de 18/11/2026 (consultados em 22/11/2026)
