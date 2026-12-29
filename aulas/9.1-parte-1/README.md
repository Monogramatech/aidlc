# Aula 9.1, Parte 1: O que levar para um projeto real

**No vídeo:** Guia de bolso do AI-DLC: escopo, gates e o que guardar

Vídeo da playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy", no canal MonogramaTech no YouTube.

## O que esta parte mostra

Guia de bolso do AI-DLC: como escolher o tamanho do plano, em que gates abrir os arquivos e o que guardar do projeto. A última aula do curso junta três execuções completas (um app de chamados, um priorizador de tarefas e a correção de uma regra dele, exemplos) e mostra um fato: de 12 pedidos de mudança, 10 vieram antes de o código mudar.

Nesta parte você vê:
- três perguntas para escolher o escopo: até onde o trabalho vai, quanto falta decidir e quanto custa errar;
- em que etapas a resposta mudou o trabalho nas três execuções;
- três gates em que vale abrir os arquivos, por escolha do curso, sem deixar de ler os outros;
- uma regra errada, escrita e aprovada em seis etapas;
- cinco documentos com a mesma regra e um só com o aviso de que ela mudou;
- um caminho para a primeira semana, tirado do guia do AI-DLC;
- as versões novas, e por que prender o projeto na versão dele.

Exercício: um colega ouviu falar do AI-DLC e pergunta o que é. Responda em duas frases, sem abrir a sigla.

Laboratório: aidlc-workflows v2.11.4 (commit 61fdb12) no Claude Code; o repositório suporta outros ambientes. Os números saem do registro das três execuções e valem para elas. O curso não rodou o roteiro da primeira semana nem a v2.12.0: o que o vídeo diz deles vem do guia e da nota da versão, lidos em 26/12/2026.

## Reproduza

Três comandos de leitura, no PowerShell, na pasta que tem a pasta aidlc: a versão instalada e se há outra mais nova, as etapas em que a resposta pediu mudança e os documentos que citam uma regra. Não rodam o agente, não atualizam nada e não mudam nenhum arquivo do projeto. No projeto do curso, a busca por "30 dias" traz nove documentos do priorizador, e cinco deles escrevem a regra inteira: abra cada um para ver. Testados com o AI-DLC 2.11.4, no Windows PowerShell 5.1 e no PowerShell 7.

```powershell
# No PowerShell, na pasta do seu projeto (a que tem a pasta aidlc). Só leitura: nada é atualizado e nenhum arquivo do projeto muda.

# 1. A versão instalada e se já há uma mais nova (o comando só confere, não instala)
aidlc version
aidlc update --check

# 2. Em que etapas a resposta no gate pediu mudança
$auditoria = Get-ChildItem aidlc -Recurse -File -Filter *.md | Where-Object { $_.Directory.Name -eq 'audit' }
$auditoria | Select-String '^\*\*Event\*\*: GATE_REJECTED' -Context 0,3 -Encoding utf8 | ForEach-Object { ($_.Context.PostContext | Select-String '^\*\*Stage\*\*: (\S+)').Matches[0].Groups[1].Value } | Group-Object -NoElement | Sort-Object Count -Descending

# 3. Os documentos que ainda citam uma regra: troque o texto entre aspas pelo da sua
$texto = '30 dias'
Get-ChildItem aidlc/spaces -Recurse -File -Filter *.md | Where-Object { $_.FullName -notmatch 'audit|reviews|aidlc-engine' } | Select-String -SimpleMatch $texto -List -Encoding utf8 | ForEach-Object { $_.Path.Replace("$PWD\", '') }
```

O bloco é o mesmo da descrição do vídeo. Ele foi testado por script em 26/12/2026, numa pasta limpa: a instalação, a configuração e o `aidlc doctor`. O pedido ao agente não entra no teste.

## Exercício

Um colega ouviu falar do AI-DLC e pergunta o que é. Responda em duas frases, sem abrir a sigla.

<details><summary>Uma boa resposta</summary>

Um agente propõe e escreve, etapa por etapa, na ordem que um motor guarda. Nas paradas, a pessoa decide, e a decisão fica num arquivo. Compare com a primeira definição, a da Aula 0.1: um ciclo de desenvolvimento guiado por IA. Ela diz o que é. A nova diz quem faz o quê. Se a sua resposta deixou a pessoa de fora, volte às paradas. Em cada uma delas, a decisão é sua.

</details>

## Fontes

- awslabs/aidlc-workflows v2.11.4 (commit 61fdb12, 13/11/2026): docs/guide/workflow-profiles.md, 04-phases-and-stages.md, onboarding.md, 18-install-and-lifecycle.md, facilitator-guide.md e docs/harness-engineering
- CHANGELOG.md da v2.12.0 (09/12/2026)
- laboratório: Claude Code, as três execuções completas do curso, novembro e dezembro de 2026 (consultados em 26/12/2026)
