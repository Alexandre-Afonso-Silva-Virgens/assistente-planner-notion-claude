# Resultados dos testes

Testes feitos com o Claude, em uma mesma conversa, com dados fictícios. As respostas 3 e 5 já usam a versão ajustada das skills.

## 1. esclarecer-objetivo

**Prompt:** Quero montar um portfólio de UX/UI, mas não sei por onde começar.

**Perguntas da skill:**

1. Quantos projetos você quer mostrar?
2. Para que vai usar o portfólio?
3. Quando quer começar e até quando precisa terminar?
4. Quantas horas livres você tem por semana?

**Respostas usadas no teste:** 3 projetos, para me candidatar a estágio, de 04/01/2027 a 28/02/2027, 7 horas por semana.

**Resultado:**

| Objetivo | Critério de sucesso | Motivo | Início | Prazo | Horas por semana | Status |
|---|---|---|---|---|---|---|
| Montar um portfólio de UX/UI com 3 projetos | 3 estudos de caso publicados em uma página e revisados por 2 pessoas | Candidatar-se a vagas de estágio | 04/01/2027 | 28/02/2027 | 7 | Não iniciada |

O prazo dá 8 semanas, ou 56 horas. É possível, mas com pouca folga. Posso registrar na base **Objetivos**?

**Conferência:** fez 4 perguntas, o limite da skill, e o critério pode ser respondido com "sim" ou "não".

## 2. criar-plano-de-acao

**Prompt:** Transforme esse objetivo em um plano de ação.

**Resultado:**

| Tarefa | Etapa | Horas | Prioridade | Depende de |
|---|---|---|---|---|
| Definir público e critérios do portfólio | 1. Preparação | 2 | Alta | - |
| Selecionar os 3 projetos | 1. Preparação | 2 | Alta | Definir público e critérios |
| Definir a estrutura do estudo de caso | 1. Preparação | 3 | Alta | Selecionar os 3 projetos |
| Projeto 1 - Reunir pesquisa e evidências | 2. Projeto 1 | 4 | Alta | Definir a estrutura |
| Projeto 1 - Escrever o estudo de caso | 2. Projeto 1 | 3 | Alta | Pesquisa do projeto 1 |
| Projeto 1 - Finalizar as telas | 2. Projeto 1 | 6 | Média | Estudo de caso do projeto 1 |
| Projeto 2 - Reunir pesquisa e evidências | 3. Projeto 2 | 4 | Alta | Definir a estrutura |
| Projeto 2 - Escrever o estudo de caso | 3. Projeto 2 | 3 | Alta | Pesquisa do projeto 2 |
| Projeto 2 - Finalizar as telas | 3. Projeto 2 | 6 | Média | Estudo de caso do projeto 2 |
| Projeto 3 - Reunir pesquisa e evidências | 4. Projeto 3 | 4 | Média | Definir a estrutura |
| Projeto 3 - Escrever o estudo de caso | 4. Projeto 3 | 3 | Média | Pesquisa do projeto 3 |
| Projeto 3 - Finalizar as telas | 4. Projeto 3 | 6 | Média | Estudo de caso do projeto 3 |
| Publicar o portfólio em uma página | 5. Publicação | 2 | Alta | Telas do projeto 3 |
| Pedir feedback a 2 pessoas | 5. Publicação | 1 | Alta | Publicar o portfólio |
| Aplicar os ajustes do feedback | 5. Publicação | 4 | Alta | Pedir feedback |

- **Horas previstas:** 53
- **Horas disponíveis:** 56
- **Primeira tarefa:** Definir público e critérios do portfólio

**Conferência:** 5 etapas, nenhuma tarefa acima de 6 horas, e o total cabe no prazo.

## 3. adaptar-a-rotina

**Prompt:** Encaixe o plano na minha rotina: 1 hora de segunda a quinta e 3 horas no sábado. Não posso na sexta nem no domingo.

**Resultado:**

| Semana | Tarefas e horas | Total |
|---|---|---|
| 1 (04 a 10/01) | Público e critérios (2h), selecionar projetos (2h), estrutura (3h) | 7h |
| 2 (11 a 17/01) | Projeto 1: pesquisa (4h), estudo de caso (3h) | 7h |
| 3 (18 a 24/01) | Projeto 1: telas (6h). Projeto 2: pesquisa (1h) | 7h |
| 4 (25 a 31/01) | Projeto 2: pesquisa (3h), estudo de caso (3h), telas (1h) | 7h |
| 5 (01 a 07/02) | Projeto 2: telas (5h). Projeto 3: pesquisa (2h) | 7h |
| 6 (08 a 14/02) | Projeto 3: pesquisa (2h), estudo de caso (3h), telas (2h) | 7h |
| 7 (15 a 21/02) | Projeto 3: telas (4h). Publicar (2h), pedir feedback (1h) | 7h |
| 8 (22 a 28/02) | Aplicar os ajustes do feedback (4h) | 4h |

- **Término:** 25/02/2027
- **Folga até o prazo:** 3 horas

**Conferência:** nenhuma semana passa de 7 horas, sexta e domingo ficam livres, e todas as tarefas terminam até o prazo registrado no Planner.

**Ajuste:** a versão dia a dia teria 44 linhas, por isso a skill passou a agrupar por semana.

## 4. antecipar-obstaculos

O prompt e o resultado estão na [demonstração prática do README](../README.md#demonstração-prática).

**Conferência:** citou as provas e o retrabalho, e cada obstáculo tem prevenção e alternativa.

## 5. revisar-progresso

**Prompt:** Vamos simular uma revisão em 31/01/2027. De 15 tarefas, concluí 6. Outras 2 já venceram porque tive provas. Revise meu progresso.

**Resultado:**

- **Progresso:** 6 de 15 tarefas (40%)
- **Situação:** Atenção
- **Horas:** faltam 33, disponíveis 28. É preciso cortar 5 horas ou conseguir mais tempo.
- **Avanços:** preparação e projeto 1 concluídos.
- **Dificuldades:** as provas atrasaram a pesquisa e o estudo de caso do projeto 2.
- **Próximos passos:**
  1. Reduzir em 5 horas as telas dos projetos 2 e 3, até 01/02.
  2. Terminar a pesquisa do projeto 2, até 04/02.
  3. Escrever o estudo de caso do projeto 2, até 06/02.

Você já tem um projeto pronto, e o atraso ainda pode ser recuperado. Posso registrar na base **Revisões**?

**Conferência:** calculou 40%, classificou como "Atenção" e definiu 3 próximos passos com data. O cálculo supõe que as 6 tarefas concluídas são as primeiras do plano e que as 2 vencidas ainda não começaram.

**Ajuste:** a primeira versão da skill não comparava as horas, então não mostraria que o plano deixou de caber no prazo.
