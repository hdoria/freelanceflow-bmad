# Reconciliação: AGENTS.md contra PRD e addendum

Entrada: AGENTS.md (bloco bmad:context, verificado em 75148cc). Alvos: `prd.md` e `addendum.md` desta pasta. Fatos do código conferidos em `src/types/index.ts`, `src/context/AppContext.tsx`, `src/lib/storage.ts` e `src/components/`.

## 1. Convenções e restrições do AGENTS.md

| Item | Onde está / situação | Observação |
|---|---|---|
| Persistência só via `saveState`/`loadState` (chave `freelancer-kanban-data`) | Respeitado. PRD NFR-1 ("mecanismo de persistência existente") e FR-15; addendum §1 (último item) e §2 (`charges` em `AppState`) | PRD fica em nível de capacidade, correto. Nada propõe `localStorage` direto nem chave nova. |
| Chave separada `app-language` | Não citada; irrelevante | Nenhuma funcionalidade nova toca idioma além de NFR-4. Sem lacuna. |
| Mudança de estado só por action no reducer | Respeitado. Addendum §3 define `CREATE_CHARGE`, `MARK_CHARGE_RECEIVED`, `UNMARK_CHARGE_RECEIVED`, `UNDO_CHARGE`, `ARCHIVE/UNARCHIVE_CLIENT`; cálculo de congelamento dentro do reducer | Coerente com a convenção. Derivados (§2) são funções puras, não escrevem estado. |
| Tempo em segundos | Respeitado. Addendum §2: `ChargeItem.seconds`, divisão por 3600 em `toCharge` | PRD usa "tempo" sem unidade, adequado. |
| Datas em ms | Respeitado. Addendum §2: `createdAt: number`, `receivedAt: number \| null` | Não diz "ms" explicitamente, mas segue o padrão `number`. Sem contradição. |
| `timeSpent` não inclui timer em andamento | Respeitado. PRD §3 (Tempo registrado, Timer ativo), FR-6, FR-8, UJ-2; addendum §4 (primeiro item) | Fato confirmado no código (`STOP_TIMER`/`START_TIMER` somam o elapsed). |
| Default em `getDefaultState`, merge raso no `loadState` | Respeitado. Addendum §1 (último item) e §2 (`charges: []` em `getDefaultState`; `archived` opcional) | Confere com `loadState` (`{...getDefaultState(), ...parsed}`). FR-14 (dados antigos sem erro) é coberto por esse desenho. |
| Textos en/pt em `LanguageContext.tsx` | Respeitado. PRD NFR-4; addendum §4 (Textos) | Confere: o arquivo existe em `src/context/`. |
| shadcn via CLI (`components.json`) | Respeitado. Addendum §4 (Componentes) | Correto que fique só no addendum. |
| Testes com vitest em `src/**/*.test.ts(x)`; placeholder não prova nada | Respeitado. PRD NFR-2 ("cobertas por testes automatizados"); addendum §4 (Testes) | Confere: só existe `src/test/example.test.ts`. |
| Linha de base de lint (3 erros) e aviso de chunk no build | Ausente | Contexto de execução, não requisito de produto. Não é lacuna do PRD. |

## 2. Fatos do código citados no PRD

| Afirmação | Situação | Observação |
|---|---|---|
| §1: receita única = tempo vezes taxa, somada, nunca diminui | Confere | `getTotalRevenue` soma `getTaskRevenue` de todas as tarefas. |
| §1: horas sem cliente aparecem como zero | Confere | `getTaskRate` devolve 0 sem cliente nem taxa própria. |
| §4.2 FR-5: "receita total" no cabeçalho | Confere | `Header.tsx` linha 24 e 61. |
| §4 (4.1): "o caminho existente de apagar solta as Tarefas e deixa o dinheiro sem dono" | Confere | `DELETE_CLIENT` zera `clientId` das tarefas. |
| §4.3: "o app não guarda sessões individuais de tempo" (e §6) | Confere | `timeEntries` existe em `AppState` e nenhuma action o grava. |
| §10 pergunta 2: interface exibe `$` | Confere | `Header`, `TaskCard`, `TaskDetailPanel`, `AddTaskDialog`. |
| §10 pergunta 8: dois Clientes de exemplo | Confere | `DEFAULT_CLIENTS`: Acme Corp e TechStart. |
| FR-14: A cobrar inicial = receita anterior das Tarefas faturáveis | Consistente | Mesma fórmula (tempo vezes taxa efetiva), sem cobranças. |

## 3. Fatos do código citados no addendum §1

| Afirmação | Situação | Observação |
|---|---|---|
| `Client` tem `id`, `name`, `hourlyRate`, `color`, sem arquivamento | Confere | |
| `Task`: `clientId: string \| null`, `isBillable`, `hourlyRate: number \| null`, `timeSpent` em segundos | Confere | |
| `getTaskRate`: tarefa, senão cliente, senão 0 | Confere, com nuance | Usa `\|\|`: taxa própria 0 é tratada como ausente e cai para a do cliente; idem taxa de cliente 0 vira 0. Ver lacuna 3. |
| `getTaskRevenue` devolve 0 se não faturável | Confere | |
| `getTotalRevenue` só o `Header` usa | Confere | Único consumidor em `components/`. |
| `ADD/UPDATE/DELETE_CLIENT` existem e nenhum componente despacha | Confere | Busca em `src/components` sem ocorrência de despacho. |
| `DELETE_CLIENT` remove o cliente e zera `clientId` das tarefas | Confere | |
| "`DELETE_TASK` remove a tarefa sem qualquer efeito colateral" | **Fato incorreto** | Também zera `activeTimer` quando o timer ativo é dessa tarefa. Relevante para FR-9 (apagar Tarefa) e para o aviso de FR-6. |
| `timeEntries` nunca gravado | Confere | |
| "`timeSpent` só cresce em `STOP_TIMER`/`START_TIMER` e `UPDATE_TASK_TIME`" | Confere em parte | Correto para crescimento por tempo. Mas `UPDATE_TASK` aceita `Partial<Task>` e pode sobrescrever `timeSpent` (para menos). Nenhum componente faz isso hoje; `UPDATE_TASK_TIME` também não é despachado por nenhum componente. |
| "hoje não há caminho que reduza `timeSpent`" (§2) | Confere na UI, não no reducer | Ver linha acima. O `max(0, ...)` defensivo já está justificado; só a justificativa deveria citar `UPDATE_TASK`. |
| UI formata `$` fixo em `Header.tsx`, `TaskCard.tsx`, `TaskDetailPanel.tsx` | Incompleto | Também em `AddTaskDialog.tsx` (linhas 226 e 231). |
| `loadState` faz merge raso | Confere | |

## 4. Lacunas

Nenhuma contradição entre o PRD/addendum e as convenções do AGENTS.md. Todas as convenções que se aplicam estão respeitadas. Itens reais, em ordem de prioridade:

1. **Addendum §1, fato incorreto sobre `DELETE_TASK`.** O reducer limpa `activeTimer` se a tarefa apagada estava com timer ativo. Corrigir a frase evita que a arquitetura ignore esse efeito ao tratar FR-9 (apagar Tarefa com Itens de cobrança) e FR-6.
2. **PRD não diz o que acontece com a receita por Tarefa já exibida.** `TaskCard.tsx` (inclui o elapsed do timer) e `TaskDetailPanel.tsx` (linha 66) mostram receita da Tarefa como tempo vezes taxa, somando tempo já cobrado. FR-5 remove só o total do cabeçalho e FR-13 acrescenta tempo cobrado/A cobrar só no detalhe. Falta decidir se o valor do cartão e do detalhe continua, muda ou some, senão a UI mostra dois números concorrentes (e o do cartão inclui o Timer ativo, que SM-C2 e FR-6 excluem do A cobrar). Decisão de capacidade, cabe ao PRD (ou pergunta em aberto).
3. **Taxa zero.** FR-1 aceita taxa maior ou igual a zero e o Glossário diz "taxa própria da Tarefa, se houver". No código `getTaskRate` trata taxa própria 0 como ausente. Registrar no addendum (ou fixar no PRD) se taxa própria 0 significa "sem taxa própria" ou "gratuita"; afeta a Taxa efetiva e o valor congelado.
4. **Addendum §1, ajustes menores de fato.** Citar `AddTaskDialog.tsx` na lista de `$` fixo; anotar que `UPDATE_TASK` (Partial) pode alterar `timeSpent` e que `UPDATE_TASK_TIME` não é despachado por componente.
5. **FR-6, gatilho de saída do aviso.** Diz que o aviso some "ao parar o timer". `START_TIMER` em outra Tarefa também comita o tempo da anterior sem passar por `STOP_TIMER`. A consequência testável deveria cobrir "timer deixa de estar ativo naquela Tarefa", seja por parar ou por trocar.
