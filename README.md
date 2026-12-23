# Assistente de Planejamento de Objetivos com Notion e Claude

## Apresentação

Este projeto é um assistente que ajuda a transformar uma ideia em um objetivo com plano, datas e acompanhamento.

**Problema que resolve:** muitos objetivos ficam parados porque são vagos, não cabem na rotina ou não têm um plano para os imprevistos. O assistente orienta cada uma dessas fases, e o Planner no Notion guarda tudo em um só lugar.

**Objetivo usado como exemplo (fictício):** montar um portfólio de UX/UI com 3 projetos em 8 semanas, com 7 horas livres por semana.

## Ferramentas e recursos

| Ferramenta | Recursos utilizados | Para que serve |
|---|---|---|
| Notion | Bases de dados, relações, fórmula, template, visualizações e botão | Registrar e acompanhar o objetivo |
| Claude | 5 skills com instruções próprias, em arquivos `SKILL.md` | Esclarecer, planejar e revisar |

### Como funciona

1. A pessoa conta o objetivo ao assistente.
2. A skill adequada faz perguntas e devolve o resultado em tabela.
3. A pessoa confere e registra no Planner.
4. Nas revisões, o status das tarefas volta para o assistente, que sugere os próximos passos.

## Estrutura do Planner

### Bases de dados e propriedades

| Base | Propriedades principais | Dados de exemplo |
|---|---|---|
| Objetivos | Critério de sucesso, motivo, início, prazo, horas por semana, status, progresso | [objetivos.csv](dados/objetivos.csv) |
| Tarefas | Etapa, prazo, horas, prioridade, status, depende de | [tarefas.csv](dados/tarefas.csv) |
| Obstáculos | Probabilidade, impacto, sinal de alerta, prevenção, alternativa, status | [obstaculos.csv](dados/obstaculos.csv) |
| Revisões | Data, avanços, dificuldades, próximo passo, situação | [revisoes.csv](dados/revisoes.csv) |

### Relações

- **Tarefas, Obstáculos e Revisões → Objetivos:** cada registro pertence a um objetivo.
- **Tarefas → Tarefas:** a propriedade "Depende de" mostra o que precisa ser feito antes.
- **Progresso:** fórmula em Objetivos com a porcentagem de tarefas concluídas.

### Template, visualizações e botão

- **Template "Revisão quinzenal":** avanços, dificuldades e próximo passo.
- **Quadro:** tarefas agrupadas por status.
- **Calendário:** tarefas por prazo.
- **Botão "Nova tarefa":** cria uma tarefa com status "Não iniciada".

![Planner no Notion](imagens/planner.png)

## Skills criadas

| Skill | Descrição | Função |
|---|---|---|
| [esclarecer-objetivo](skills/esclarecer-objetivo/SKILL.md) | Transforma uma ideia vaga em objetivo claro | Definir resultado, prazo e critério de sucesso |
| [criar-plano-de-acao](skills/criar-plano-de-acao/SKILL.md) | Divide o objetivo em etapas e tarefas | Definir horas, prioridades e dependências |
| [adaptar-a-rotina](skills/adaptar-a-rotina/SKILL.md) | Encaixa as tarefas no tempo livre | Definir datas possíveis de cumprir |
| [antecipar-obstaculos](skills/antecipar-obstaculos/SKILL.md) | Prevê dificuldades | Criar prevenção e alternativas |
| [revisar-progresso](skills/revisar-progresso/SKILL.md) | Compara o planejado com o realizado | Definir os próximos passos |

## Demonstração prática

**Skill testada:** `antecipar-obstaculos`

**Prompt:**

> Meu objetivo é montar um portfólio de UX/UI com 3 projetos até 28/02/2027. Tenho 7 horas livres por semana, estou em período de provas e costumo refazer as telas muitas vezes. O que pode dar errado e qual é o plano B?

**Resultado:**

| Obstáculo | Probabilidade | Impacto | Sinal de alerta | Prevenção | Alternativa |
|---|---|---|---|---|---|
| Provas ocupam as horas do portfólio | Alta | Alto | Menos de 4 horas livres na semana | Marcar as datas das provas e adiantar a pesquisa antes delas | Fazer só as tarefas de prioridade Alta naquela semana |
| Refazer as telas muitas vezes | Alta | Médio | Terceira versão da mesma tela | Limitar a 2 rodadas de ajuste por projeto | Publicar a versão atual e anotar as melhorias |
| Folga curta no plano | Média | Alto | Uma tarefa passa para a semana seguinte | Revisar o plano a cada 2 semanas | Reduzir o número de telas do projeto 3 |
| Feedback chega tarde | Média | Médio | Nenhuma resposta após 2 dias | Combinar a data com as 2 pessoas antes de publicar | Pedir a outra pessoa da turma |

**Atenção primeiro:** as provas. Elas têm probabilidade e impacto altos e, com 7 horas por semana, perder uma semana é difícil de recuperar.

**Como foi testado:** as cinco skills foram aplicadas pelo Claude em uma mesma conversa, seguindo as instruções de cada arquivo. As respostas completas estão em [testes/resultados.md](testes/resultados.md).

**Ajustes feitos após os testes:**

- `adaptar-a-rotina`: a agenda dia a dia ficava com 44 linhas. Agora, planos com mais de 2 semanas são mostrados por semana.
- `revisar-progresso`: a revisão não comparava as horas que faltam com as disponíveis. Agora avisa quando o plano não cabe mais no prazo.

## Privacidade

Todos os dados deste repositório são fictícios. O link do Planner original não foi compartilhado.
