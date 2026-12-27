# Aula 8.1, Parte 3: A retrospectiva do ciclo

**No vídeo:** Retrospectiva de um projeto com agente de IA em 3 perguntas

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

Em 31 de dezembro, uma conta vencida está no topo da lista. No dia seguinte, sem ninguém pagar, ela vai para o fim: os 34 testes passam, o programa cumpre a regra escrita, e o aviso estava no arquivo de uma revisão. Esta parte faz a retrospectiva do projeto integrador do curso, uma ferramenta de linha de comando que sugere a prioridade de cada tarefa (exemplo), a partir do registro que o AI-DLC deixou.

Nesta parte você vê:
- as 19 revisões das duas sessões, todas "pronto", os 75 pontos dentro delas e o destino de cada um;
- onde um gate evitou um erro: seis furos e quem achou cada um;
- dois pontos graves aceitos como risco: um voltou como pergunta, o outro chegou ao programa;
- onde o agente assumiu algo: a pendência dada como decidida com resposta em parte, e o contrário, a que segue aberta no texto e já foi decidida;
- o tempo, as linhas e os tokens de cada trecho, sem inventar uma comparação com o trabalho à mão;
- três ajustes para o próximo ciclo, cada um ligado a um fato do registro.

Exercício: nenhum ponto foi grave, todos seguiram como risco aceito, e o time quer tirar as revisões. Você concorda?

Laboratório: aidlc-workflows v2.11.4 (commit 61fdb12) no Claude Code; o repositório suporta outros ambientes. A retrospectiva é uma prática proposta pelo curso, não uma etapa do AI-DLC. O programa pronto foi rodado pelo curso com outra data de hoje, fora do AI-DLC.

## Reproduza

Quatro comandos de leitura para começar a retrospectiva do seu projeto, no PowerShell, na pasta que tem a pasta aidlc. Eles contam as revisões por veredito, os pontos graves, as decisões nos gates e os riscos aceitos. Não rodam o agente e não mudam nenhum arquivo. Testados com o AI-DLC 2.11.4, no Windows PowerShell 5.1 e no PowerShell 7; em outra versão, o formato dos arquivos pode mudar.

```powershell
# No PowerShell, na pasta do seu projeto (a que tem a pasta aidlc). Só leitura: nenhum arquivo muda.
$revisoes = Get-ChildItem aidlc -Recurse -File -Filter review-*.md

# 1. Quantas revisões, por veredito (READY é pronto)
$revisoes | Select-String 'Verdict:\*\* (\S+)' | ForEach-Object { $_.Matches[0].Groups[1].Value } | Group-Object -NoElement

# 2. Os pontos graves novos de cada revisão
$revisoes | Select-String '^\| R-\d+ \| (Critical|Major) .*\| New \|$' | ForEach-Object { $_.Path.Replace("$PWD\", '') + ' ' + $_.Line.Substring(2, 4) }

# 3. Aprovações e pedidos de mudança nos gates, pela auditoria
$auditoria = Get-ChildItem aidlc -Recurse -File -Filter *.md | Where-Object { $_.Directory.Name -eq 'audit' }
$auditoria | Select-String '^\*\*Event\*\*: (GATE_APPROVED|GATE_REJECTED)' | ForEach-Object { $_.Matches[0].Groups[1].Value } | Group-Object -NoElement

# 4. Pontos que seguiram como risco aceito
($auditoria | Select-String '"status":"Accepted risk"' -AllMatches | ForEach-Object { $_.Matches }).Count
```

O bloco é o mesmo da descrição do vídeo. Ele foi testado por script em 24/12/2026, numa pasta limpa: a instalação, a configuração e o `aidlc doctor`. O pedido ao agente não entra no teste.

## Exercício

Num ciclo, nenhum ponto foi grave, e todos seguiram como risco aceito. O time quer tirar as revisões do próximo. Você concorda?

<details><summary>Uma boa resposta</summary>

Ainda não. A nota menor é do revisor, e o estrago pode ser maior. A barra no fim do caminho era um ponto menor. E ela faria o programa gravar um arquivo com o nome errado. Antes de decidir, abra cada ponto aceito e veja no código o que aconteceu com ele. Se nenhum fez diferença, teste um plano mais leve num trabalho pequeno. E compare pelo uso: sem revisor, o próximo registro não terá pontos para contar.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): docs/guide/05-scopes-and-depth.md, docs/guide/07-interaction-modes.md, core/agents/aidlc-architecture-reviewer-agent.md e core/aidlc-common/stages/operation/feedback-optimization.md
- laboratório: Claude Code, sessões 1 e 2 do projeto integrador, de 22 a 24/12/2026 (consultados em 24/12/2026)
