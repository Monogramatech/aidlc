# AI-DLC: o agente faz, você decide

Os comandos e as respostas dos exercícios do curso **"AI-DLC: o agente faz, você decide"**, do canal MonogramaTech no YouTube
(playlist "Curso de AI-DLC: desenvolvimento com agentes de IA, da ideia ao deploy").
O curso ensina o AI-DLC (AI-Driven Development Life Cycle) da AWS para programadores de qualquer stack, a partir do repositório
[awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) na versão 2.11.4. Toda tela do agente nos vídeos saiu de uma
execução real.

Curso independente, sem vínculo com a AWS. AWS e os nomes de ferramentas citados são marcas dos seus donos.

## O que você precisa

- Windows com PowerShell: os comandos de instalação usam o instalador oficial do `aidlc-workflows`, que é um script PowerShell;
- Git;
- um harness de agente. O curso usa o Claude Code, já instalado e autenticado. O `aidlc-workflows` também suporta Kiro CLI, Kiro IDE,
  Codex CLI, Cursor, opencode e GitHub Copilot; a ordem não é ranking.

Rodar o agente consome o seu plano ou a sua API.

## Comece aqui

```powershell
git clone https://github.com/Monogramatech/aidlc.git
```

Depois abra o README da parte (`aulas/<parte>/README.md`) e siga o bloco "Reproduza", num PowerShell sem administrador.
Ele promete os mesmos passos, a mesma estrutura de arquivos e as mesmas paradas para a sua aprovação. O texto do agente muda a cada
execução.

## As partes

| Parte | Tema | Reproduza | Exercícios |
| --- | --- | --- | --- |
| [0.1 · Parte 1](aulas/0.1-parte-1/) | Do assistente de código ao ciclo auditável | sim | 1 |
| [0.2 · Parte 1](aulas/0.2-parte-1/) | Um pedido, cinco fases | — | 1 |
| [1.1 · Parte 1](aulas/1.1-parte-1/) | As cinco fases e o que cada uma entrega | — | 1 |
| [1.1 · Parte 2](aulas/1.1-parte-2/) | As 33 etapas sem decorar: o que cada uma consome e produz | — | 1 |
| [1.2 · Parte 1](aulas/1.2-parte-1/) | Onze escopos, da correção de bug ao trabalho regulado | — | 1 |
| [1.3 · Parte 1](aulas/1.3-parte-1/) | Catorze agentes, um maestro e um motor | — | 1 |
| [1.4 · Parte 1](aulas/1.4-parte-1/) | Gates, aprovação e o que o agente nunca decide sozinho | — | 1 |
| [2.1 · Parte 1](aulas/2.1-parte-1/) | Instalar, configurar o harness e conferir com o doctor | — | 1 |
| [2.2 · Parte 1](aulas/2.2-parte-1/) | Spaces, intents e o registro de cada trabalho | — | 1 |
| [3.1 · Parte 1](aulas/3.1-parte-1/) | Capturar a intenção e definir o escopo | — | 1 |
| [3.1 · Parte 2](aulas/3.1-parte-2/) | Viabilidade, rascunhos de tela e a passagem para a Inception | — | 1 |
| [4.1 · Parte 1](aulas/4.1-parte-1/) | Requisitos que um agente consegue seguir | — | 1 |
| [4.1 · Parte 2](aulas/4.1-parte-2/) | Histórias de usuário, personas e critérios de aceite | — | 1 |
| [4.2 · Parte 1](aulas/4.2-parte-1/) | Design de domínio: componentes e decisões registradas | — | 1 |
| [4.2 · Parte 2](aulas/4.2-parte-2/) | Units of Work e contratos: o que dá para construir separado | — | 1 |
| [4.3 · Parte 1](aulas/4.3-parte-1/) | Bolts, o comando de verificação e o segundo gate | — | 1 |
| [4.4 · Parte 1](aulas/4.4-parte-1/) | Engenharia reversa e as práticas do time | — | 1 |
| [5.1 · Parte 1](aulas/5.1-parte-1/) | Design funcional, requisitos não funcionais e infraestrutura | — | 1 |
| [5.2 · Parte 1](aulas/5.2-parte-1/) | O plano de código, a geração e o esqueleto que anda | — | 1 |
| [5.2 · Parte 2](aulas/5.2-parte-2/) | O checkpoint da Unit: verificar, aprovar ou pedir mudança | — | 1 |
| [5.3 · Parte 1](aulas/5.3-parte-1/) | Build and Test, o pipeline de CI e o terceiro gate | — | 1 |
| [6.1 · Parte 1](aulas/6.1-parte-1/) | Pipeline de deploy, ambientes e a execução do deploy | — | 1 |
| [6.2 · Parte 1](aulas/6.2-parte-1/) | Observabilidade, incidentes, desempenho e o laço de volta | — | 1 |
| [7.1 · Parte 1](aulas/7.1-parte-1/) | Uma correção vira regra: memória, regras e sensores | — | 1 |
| [7.2 · Parte 1](aulas/7.2-parte-1/) | Os padrões da empresa dentro do AI-DLC | — | 1 |
| [7.3 · Parte 1](aulas/7.3-parte-1/) | Retomar, refazer e pular: o registro que permite voltar | — | 1 |
| [8.1 · Parte 1](aulas/8.1-parte-1/) | Da ideia à especificação | — | 1 |
| [8.1 · Parte 2](aulas/8.1-parte-2/) | Do plano ao código verificado | — | 1 |
| [8.1 · Parte 3](aulas/8.1-parte-3/) | A retrospectiva do ciclo | sim | 1 |
| [8.2 · Parte 1](aulas/8.2-parte-1/) | Corrigir o requisito primeiro, depois o código | sim | 1 |
| [9.1 · Parte 1](aulas/9.1-parte-1/) | O que levar para um projeto real | sim | 1 |

Cada pasta tem um README com o que a parte mostra, o bloco "Reproduza", os exercícios com uma boa resposta e as fontes.

## Licenças

- O código está sob a licença MIT: veja [LICENSE](LICENSE).
- Os textos (os README, os comandos comentados e as respostas dos exercícios) estão sob a CC BY 4.0: veja
  [LICENSE-CC-BY-4.0](LICENSE-CC-BY-4.0). Pode reutilizar e adaptar, citando a fonte: "AI-DLC: o agente faz, você decide", canal MonogramaTech.
