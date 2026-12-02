---
title: "Addendum: FreelanceFlow, carteira por cliente"
created: 2026-12-01
updated: 2026-12-01
---

# Addendum ao PRD: FreelanceFlow, carteira por cliente

Material que informa arquitetura e implementação, mas não pertence ao PRD. Nada aqui é requisito: é ponto de partida para `bmad-architecture` e para as histórias. Fatos do código conferidos em `src/types/index.ts`, `src/context/AppContext.tsx` e `src/lib/storage.ts` no commit `8f8755e`.

## 1. Fatos do código que condicionam o desenho

- `Client` tem `id`, `name`, `hourlyRate`, `color`. Não tem campo de arquivamento.
- `Task` tem `clientId: string | null`, `isBillable`, `hourlyRate: number | null` (taxa própria, sobrepõe a do cliente) e `timeSpent` em segundos.
- `getTaskRate` devolve a taxa da tarefa, senão a do cliente, senão 0. O teste é por valor verdadeiro (`if (task.hourlyRate)`), então taxa própria 0 cai para a do cliente; o Glossário do PRD adota essa mesma regra. `getTaskRevenue` devolve 0 para tarefa não faturável. `getTotalRevenue` soma tudo e só o `Header` usa.
- `ADD_CLIENT`, `UPDATE_CLIENT` e `DELETE_CLIENT` existem no reducer e nenhum componente os despacha. `DELETE_CLIENT` remove o cliente e zera `clientId` das tarefas.
- `DELETE_TASK` remove a tarefa e zera `activeTimer` se o timer era dela, descartando o tempo do timer ativo. Não toca em mais nada.
- `timeEntries` existe em `AppState` e nunca é gravado. `timeSpent` cresce em `STOP_TIMER` e em `START_TIMER` (que comita o timer anterior). `UPDATE_TASK_TIME` soma `additionalTime`, mas nenhum componente o despacha. `UPDATE_TASK` aceita `Partial<Task>` e poderia alterar `timeSpent`; nenhuma UI faz isso hoje.
- A UI formata dinheiro com `$` fixo (`Header.tsx`, `TaskCard.tsx`, `TaskDetailPanel.tsx`, `AddTaskDialog.tsx`).
- `TaskCard.tsx` calcula a receita da tarefa somando o timer em andamento; `TaskDetailPanel.tsx` calcula tempo vezes taxa. Os dois passam a mostrar A cobrar (PRD FR-13).
- `loadState` faz merge raso do salvo sobre o default: campo novo em `AppState` precisa de default em `getDefaultState`; campo novo em `Client` precisa ser tratado como opcional ou normalizado na carga.

## 2. Esboço de modelo (não normativo)

```ts
interface Client {
  id: string; name: string; hourlyRate: number; color: string;
  archived?: boolean;            // ausente = ativo (dados antigos)
}

type ChargeStatus = 'charged' | 'received';

interface ChargeItem {
  taskId: string;                // pode apontar para tarefa apagada
  taskTitle: string;             // título congelado
  seconds: number;               // tempo cobrado desta tarefa
  rate: number;                  // taxa efetiva congelada
  amount: number;                // arredondado a 2 casas, congelado
}

interface Charge {
  id: string; clientId: string;
  status: ChargeStatus;
  createdAt: number; receivedAt: number | null;
  items: ChargeItem[];
}

// AppState ganha: charges: Charge[]  (default [] em getDefaultState)
```

Derivados (não persistidos):

- `chargedSeconds(task) = soma de item.seconds em todas as Charges com item.taskId === task.id`
- `unbilledSeconds(task) = max(0, task.timeSpent - chargedSeconds(task))`
- `toCharge(client) = soma, nas tarefas faturáveis do cliente, de unbilledSeconds x getTaskRate / 3600`
- `charged(client)` e `received(client)` = soma de `amount` por status.

O `max(0, ...)` é defensivo: nenhuma UI reduz `timeSpent` hoje, mas `UPDATE_TASK` aceitaria. Se a arquitetura quiser garantir NFR-2, o reducer pode recusar `timeSpent` abaixo do tempo cobrado.

## 3. Carga de dados antigos (FR-14)

- `charges` ausente no salvo: o merge raso com `getDefaultState` entrega `[]`.
- `archived` ausente em `Client`: tratar como `false` na leitura, sem reescrever o salvo.
- Nenhuma conversão de `timeSpent`: sem Charges, todo o tempo é A cobrar, e o valor coincide com o antigo `getTaskRevenue` por cliente.
- Os clientes do seed continuam como estão (ver pergunta 8 do PRD).

## 4. Mapa Glossário para código

| Termo do PRD | Nome sugerido no código |
|---|---|
| Cobrança | `Charge` |
| Item de cobrança | `ChargeItem` |
| A cobrar | `toCharge` / `unbilledSeconds` |
| Cobrado | `charged` (status `'charged'`) |
| Recebido | `received` (status `'received'`) |
| Taxa efetiva | `getTaskRate` |
| Tempo registrado | `Task.timeSpent` |
| Timer ativo | `AppState.activeTimer` |
| Cliente arquivado | `Client.archived === true` |

## 5. Actions sugeridas

- `ARCHIVE_CLIENT` / `UNARCHIVE_CLIENT` (ou `UPDATE_CLIENT` com `archived`).
- `CREATE_CHARGE { clientId, taskIds }`: o reducer calcula segundos, taxa e valor no momento, para que o congelamento não dependa da UI.
- `MARK_CHARGE_RECEIVED { chargeId }` / `UNMARK_CHARGE_RECEIVED { chargeId }`.
- `UNDO_CHARGE { chargeId }`: só com status `charged`.
- `DELETE_CLIENT` continua no reducer, mas não é exposto na UI. Recomendação: fazer o reducer recusar cliente com tarefas ou cobranças, porque o comportamento atual (zerar `clientId`) orfana o dinheiro e quebraria a Carteira se alguém voltar a despachá-lo.

## 6. Pontos de atenção para a arquitetura

- **Tarefa com timer ativo no momento da cobrança:** `timeSpent` já exclui o tempo em andamento, então `CREATE_CHARGE` congela só o registrado. Não parar o timer automaticamente.
- **Tarefa trocada de cliente depois de cobrada:** a Charge continua do cliente antigo; `unbilledSeconds` passa ao cliente novo. Consistente com a regra "Tempo cobrado é por tarefa".
- **Convivência com sessões de tempo (segunda aposta):** quando `timeEntries` passar a ser gravado, `ChargeItem` pode ganhar referência às sessões cobradas. Os itens por tarefa criados na v1 continuam válidos como itens sem sessão; a regra "tempo cobrado da tarefa = soma dos itens" se mantém.
- **Testes:** as regras de NFR-2 cabem como testes de unidade do reducer e dos derivados em vitest (`src/**/*.test.ts`). O teste placeholder atual não cobre nada.
- **Textos:** novos rótulos em `src/context/LanguageContext.tsx`, en e pt.
- **Componentes:** novos componentes shadcn via CLI (`components.json`), não à mão.
