# Aula 8.2, Parte 1: Corrigir o requisito primeiro, depois o código

**No vídeo:** Requisito errado, código certo: a ordem da correção com IA

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

Requisito errado, código certo: 34 testes passam, o programa cumpre a regra aprovada, e a regra não serve. Esta parte corrige na ordem certa com o AI-DLC: primeiro o requisito, depois um teste que falha e só então o código. O caso é o do projeto integrador do curso, uma ferramenta de linha de comando que sugere a prioridade de cada tarefa (exemplo).

Nesta parte você vê:
- como saber se o erro está no código ou na regra;
- dois caminhos num projeto terminado: voltar a uma etapa ou abrir um trabalho novo;
- a regra nova decidida em duas perguntas, uma delas com a conta errada no exemplo;
- o preço da regra por escrito, em critérios com data, o aviso embaixo da regra velha e a cópia que ficou sem ele;
- a falha prevista no plano, o teste novo no código antigo e oito linhas de código;
- três pontos do revisor, cada um com um destino, e nenhum só como risco aceito;
- o que ainda sobra: o limite da regra e a leitura do código que envelheceu.

Exercício: hoje é 10 de janeiro, com a regra nova, e você anota "Renovar até 20/12" para o fim do ano. Que prioridade a tarefa recebe?

Laboratório: aidlc-workflows v2.11.4 (commit 61fdb12) no Claude Code; o repositório suporta outros ambientes. Os testes antigos com as duas regras e o programa com outra data de hoje foram rodados pelo curso, fora do AI-DLC. A volta à etapa e a comparação da leitura com o código vêm da documentação e não foram executadas.

## Reproduza

Quatro comandos de leitura para ver o destino de cada aviso do revisor no seu projeto, no PowerShell, na pasta que tem a pasta aidlc. Eles mostram as etapas do último trabalho, o estado de cada aviso, quantos ficaram como risco aceito e as regras guardadas. Não rodam o agente e não mudam nenhum arquivo. Testados com o AI-DLC 2.11.4, no Windows PowerShell 5.1 e no PowerShell 7; em outra versão, o formato dos arquivos pode mudar.

```powershell
# No PowerShell, na pasta do seu projeto (a que tem a pasta aidlc). Só leitura: nenhum arquivo muda.
$trabalho = Get-ChildItem aidlc/spaces/default/intents -Directory | Sort-Object Name | Select-Object -Last 1

# 1. As etapas do plano do último trabalho (x é feita, S é pulada)
Get-ChildItem $trabalho.FullName -File -Filter aidlc-state.md | Select-String '^- \[(.)\] (\S+) .*EXECUTE' -Encoding utf8 | ForEach-Object { $_.Matches[0].Groups[1].Value + ' ' + $_.Matches[0].Groups[2].Value }

# 2. O estado de cada aviso do revisor, da primeira à última revisão
Get-ChildItem $trabalho.FullName -Recurse -File -Filter review-*.md | Sort-Object FullName | Select-String '^\| (R-\d+) \| (\w+) \|.*\| (New|Unresolved|Resolved|Rejected|Accepted)' -Encoding utf8 | ForEach-Object { (Split-Path (Split-Path (Split-Path $_.Path)) -Leaf) + ' ' + $_.Filename + ' ' + $_.Matches[0].Groups[1].Value + ' ' + $_.Matches[0].Groups[3].Value }

# 3. Quantos avisos ficaram só como risco aceito
$auditoria = Get-ChildItem $trabalho.FullName -Recurse -File -Filter *.md | Where-Object { $_.Directory.Name -eq 'audit' }
@($auditoria | Select-String '"status":"Accepted risk"' -AllMatches | ForEach-Object { $_.Matches }).Count

# 4. As regras que as suas correções deixaram no projeto
Get-ChildItem aidlc/spaces/default/memory -File -Filter project.md | Select-String '\(learned ' -Encoding utf8 | ForEach-Object { $_.Line }
```

O bloco é o mesmo da descrição do vídeo. Ele foi testado por script em 25/12/2026, numa pasta limpa: a instalação, a configuração e o `aidlc doctor`. O pedido ao agente não entra no teste.

## Exercício

Hoje é dez de janeiro, com a regra nova. Você anota para o fim do ano: renovar até vinte de dezembro. Que prioridade essa tarefa recebe?

<details><summary>Uma boa resposta</summary>

Alta, com prazo vencido. O último vinte de dezembro passou há vinte e um dias, e o programa não sabe que a tarefa é nova. A regra que acerta a conta atrasada erra a tarefa do próximo dezembro. Antes do código, procure o preço da regra nova.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): docs/guide/11-session-management.md, docs/guide/05-scopes-and-depth.md e a etapa Reverse Engineering
- laboratório: Claude Code, sessão 3 do projeto integrador, 25/12/2026 (consultados em 25/12/2026)
