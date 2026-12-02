# Relatório de validação: PRD FreelanceFlow, carteira por cliente

- **PRD:** `_bmad-output/planning-artifacts/prds/prd-freelanceflow-bmad-2026-12-01/prd.md` (com `addendum.md`)
- **Rubrica:** `.claude/skills/bmad-prd/assets/prd-validation-checklist.md`
- **Executado em:** 2026-12-02T02:17:26Z
- **Nota:** Regular (Fair)

## Veredito geral

O PRD tem tese clara (separar o dinheiro em A cobrar, Cobrado e Recebido por Cliente, com valor congelado), Glossário forte, FRs com consequências testáveis e escopo honesto, inclusive o desvio do brief sobre a unidade de cobrança. O risco está na regra que o próprio PRD elege como a mais crítica: NFR-2 (conservação de valor) é contradita por FR-11 e pelo arredondamento de NFR-3, e alguns limites de FR-7 e FR-8 deixam o "pronto" ambíguo justamente onde as histórias e os testes automatizados vão se apoiar.

Nota sobre a nota: nenhuma dimensão ficou thin ou broken (quatro strong, três adequate). O grau Regular vem só do achado high em NFR-2 versus FR-11. Resolvido esse ponto, o PRD sobe para Bom ou Excelente. Só o revisor da rubrica rodou nesta validação, sem revisores extras.

## Vereditos por dimensão

- Prontidão para decisão: adequate
- Substância sobre teatro: strong
- Coerência estratégica: strong
- Clareza de pronto: adequate
- Honestidade de escopo: strong
- Usabilidade a jusante: adequate
- Adequação de forma: strong

## Achados por severidade

### Critical (0)

Nenhum.

### High (1)

**[Clareza de pronto]** NFR-2 é contradita por FR-11 (§5 NFR-2, §4.3 FR-11)
NFR-2 diz que "desfazer Cobrança só move valor entre A cobrar, Cobrado e Recebido, sem criar nem perder dinheiro" e que a soma dos três valores de um Cliente só muda com tempo não cobrado ou Taxa efetiva. FR-11 diz que, ao desfazer, o tempo "volta a ser A cobrar nas Tarefas que ainda existem e são faturáveis, valorizado pela Taxa efetiva atual". Três casos quebram a conservação no próprio ato de desfazer: (1) taxa mudou depois da Cobrança: Cobrado cai pelo valor congelado e A cobrar sobe por outro valor; (2) Tarefa apagada ou desmarcada como faturável: o valor some dos três estados; (3) Tarefa trocou de Cliente depois de cobrada: Cobrado cai no Cliente antigo e A cobrar sobe no novo (o addendum §6 confirma que "`unbilledSeconds` passa ao cliente novo"). Como NFR-2 manda cobrir essas regras com testes, a história de testes vai falhar ou alguém vai escolher a regra no código, sem decisão de produto.
Fix: decidir e escrever uma das duas: a) NFR-2 lista "desfazer Cobrança" como exceção, que reavalia pela Taxa efetiva atual e pode mudar ou mover a soma entre Clientes, e FR-11 ganha consequências testáveis para os três casos; b) FR-11 só é permitido enquanto todas as Tarefas da Cobrança existem, são faturáveis, do mesmo Cliente e com a mesma Taxa efetiva, senão o app recusa e explica. Marcar a escolha com `[ASSUMPTION]` se não for confirmada.

### Medium (6)

**[Prontidão para decisão]** Pergunta 1 sem opções nem recomendação (§10 pergunta 1, §6, §8.2)
O PRD diz que a falta de exportar e importar é "o maior risco do produto" e que "Bloqueia o fechamento de escopo dos épicos", mas não oferece alternativas para o decisor escolher. A `[NOTE FOR PM]` de §8.2 só diz que, se for requisito, "entra antes dos épicos como nova funcionalidade".
Fix: listar 2 ou 3 opções com custo e risco de uma linha cada (por exemplo: a) exportar JSON manual e importar substituindo tudo; b) só exportar, sem importar; c) fora da v1 com aviso permanente na Carteira de que os dados vivem só neste navegador) e marcar a recomendada.

**[Prontidão para decisão]** Pergunta 2 não se declara bloqueante e omite a interação com idiomas (§10 pergunta 2, FR-4, NFR-4)
A triagem do memlog trata o símbolo de moeda como bloqueante de épicos, mas o texto de §10 não diz isso; quem lê só o PRD não sabe. Além disso, NFR-4 exige português e inglês, o que abre uma terceira opção (símbolo e formato por idioma) que a pergunta não menciona.
Fix: acrescentar "Bloqueia os épicos" à pergunta 2 e listar as opções: `R$` fixo, `$` fixo, ou símbolo e formato numérico seguindo o idioma escolhido.

**[Clareza de pronto]** "Exatamente" conflita com o arredondamento por Item (§4.3 FR-8, §5 NFR-3)
FR-8 diz que "o A cobrar do Cliente diminui e o Cobrado aumenta exatamente pelo total da Cobrança". Mas A cobrar é calculado sem arredondar (tempo vezes taxa, FR-4), enquanto cada Item é "arredondado a duas casas no momento da cobrança e guardado assim" (NFR-3). A queda de A cobrar e a alta de Cobrado diferem em até meio centavo por Item, e um teste literal de FR-8 ou de NFR-2 falha.
Fix: definir a regra de comparação, por exemplo: "o Cobrado aumenta exatamente pelo total guardado; o A cobrar diminui pelo mesmo total com tolerância de 0,005 por Item", ou arredondar também o A cobrar por Tarefa a duas casas antes de somar e declarar isso em NFR-3.

**[Clareza de pronto]** FR-8 tem dois critérios de seleção incompatíveis (§4.3 FR-8, §4.1 FR-1)
O enunciado oferece Tarefas "com valor A cobrar maior que zero"; a primeira consequência oferece Tarefas "com Tempo registrado maior que o Tempo cobrado". Com a `[ASSUMPTION]` de FR-1 ("Taxa zero é válida"), uma Tarefa de Cliente com taxa zero tem tempo não cobrado e valor zero: entra por um critério e fica fora pelo outro.
Fix: escolher um critério e repeti-lo nos dois lugares; se Tarefas de valor zero puderem ser cobradas (para registrar trabalho gratuito como entregue), dizer isso explicitamente.

**[Clareza de pronto]** Alerta de Horas sem cliente usa tempo total, não tempo não cobrado (§3 "Horas sem cliente", §4.2 FR-7)
O Glossário define Horas sem cliente como "Tempo registrado em Tarefas faturáveis sem Cliente vinculado" e FR-7 dispara com "Tempo registrado maior que zero". A interface atual permite desvincular o Cliente de uma Tarefa (`TaskDetailPanel.tsx`, opção `none` que grava `clientId: null`). Uma Tarefa já cobrada por inteiro e depois desvinculada fica no alerta para sempre, e vinculá-la de novo não gera A cobrar nenhum, o que contradiz a promessa de FR-7 de que o tempo "passa a contar em A cobrar desse Cliente".
Fix: basear o Glossário e FR-7 em tempo não cobrado (Tempo registrado menos Tempo cobrado) maior que zero, e mostrar esse tempo no alerta.

**[Usabilidade a jusante]** Tempo não cobrado sem termo no Glossário (§3, FR-7, FR-8, FR-11, FR-13, NFR-2)
O mesmo conceito aparece como "tempo não cobrado" (FR-7, FR-8, NFR-2), "tempo A cobrar" (FR-13, misturando um estado de dinheiro com tempo) e "Tempo registrado menos Tempo cobrado" (FR-4, Glossário "A cobrar"). O addendum o chama de `unbilledSeconds`. Histórias e testes vão nomear isso de três jeitos.
Fix: acrescentar ao Glossário "Tempo não cobrado: Tempo registrado menos Tempo cobrado de uma Tarefa" e usar só esse termo; em FR-13, trocar "tempo A cobrar" por "Tempo não cobrado".

### Low (8)

**[Clareza de pronto]** Oráculo de FR-14 não é observável na versão anterior (§4.4 FR-14)
"o A cobrar de cada Cliente é igual à receita que a versão anterior mostrava para as Tarefas faturáveis daquele Cliente". A versão anterior não mostra receita por Cliente; o cartão arredonda a zero casas e inclui o timer em andamento (`TaskCard.tsx`, `currentRevenue`).
Fix: escrever o oráculo como cálculo: "igual à soma de tempo vezes Taxa efetiva das Tarefas faturáveis do Cliente nos dados carregados", como já faz o addendum §3.

**[Clareza de pronto]** Data de recebimento sem fonte definida (§4.3 FR-10, UJ-3)
FR-10 diz que "a data de recebimento é registrada", sem dizer se é a data do clique ou uma data informada. UJ-3 ("Dez dias depois, o dinheiro cai na conta") sugere que a data real do pagamento importa, e ela pode ser anterior à marcação.
Fix: fixar "data do dia da marcação" ou "data informada pelo freelancer, padrão hoje", e marcar com `[ASSUMPTION]`.

**[Clareza de pronto]** Aviso de Timer ativo sem destino para Tarefa sem Cliente (§4.2 FR-6)
"a Carteira exibe, no Cliente dessa Tarefa, um aviso". Para Tarefa faturável sem Cliente com Timer ativo, não há Cliente onde mostrar.
Fix: dizer que o aviso aparece junto ao alerta de FR-7, ou que não aparece.

**[Clareza de pronto]** NFR-6 por adjetivo (§5 NFR-6)
"sem atraso perceptível" não é um limite. Aceitável para os stakes, mas a história de performance não terá critério de aceite.
Fix: dar um limite simples, por exemplo "a Carteira abre em menos de 200 ms com 50 Clientes, 500 Tarefas e 200 Cobranças em um notebook comum".

**[Honestidade de escopo]** Decisão de dinheiro feita sem marca (§4.3 FR-11)
"valorizado pela Taxa efetiva atual" é uma escolha de produto com efeito no valor (ver o achado high) e não traz `[ASSUMPTION]` nem entra em §11, ao contrário de escolhas menores como a cor do Cliente.
Fix: marcar com `[ASSUMPTION]` e indexar em §11, ou trocar pela regra decidida no achado high.

**[Honestidade de escopo]** `status: final` com dois bloqueantes abertos (frontmatter, §10)
O PRD se declara final enquanto as perguntas 1 e 2 bloqueiam os épicos. Não é erro, mas induz quem lê só o frontmatter a seguir direto para histórias.
Fix: acrescentar ao §0 uma linha "Pronto para UX e arquitetura; épicos aguardam as perguntas 1 e 2 de §10".

**[Usabilidade a jusante]** "Total da Cobrança" usado sem definição (FR-8, FR-10, FR-11, FR-12)
O Glossário define o valor do Item, mas não o total da Cobrança. É óbvio (soma dos Itens), mas é o valor que move Cobrado e Recebido.
Fix: acrescentar à entrada "Cobrança" do Glossário: "Total: soma dos valores dos seus Itens de cobrança".

**[Usabilidade a jusante]** Formato de valor sem regra por idioma (UJ-2, FR-4, NFR-4)
UJ-2 mostra "A cobrar 3.480" sem casas decimais e com ponto de milhar, FR-4 exige "duas casas decimais", e NFR-4 exige português e inglês. Separador decimal e de milhar ficam sem dono.
Fix: resolver junto com a pergunta 2 e ajustar o exemplo de UJ-2 para o formato escolhido.

## Notas mecânicas

- **IDs:** FR-1 a FR-15, UJ-1 a UJ-5, NFR-1 a NFR-6, SM-1 a SM-4 e SM-C1 a SM-C2, todos contíguos e únicos. Referências a FR, §6, §10 e perguntas 3 e 9 resolvem.
- **Índice de suposições:** ida e volta completas: 17 `[ASSUMPTION]` inline, 17 entradas em §11, uma para uma. A tag de FR-11 é a da necessidade do desfazer, não a da reavaliação pela taxa atual.
- **Rastreabilidade de métricas:** SM-1 valida FR-4, FR-5, FR-8, FR-9, FR-10 e NFR-2, mas não FR-11, que é justamente o FR que pode quebrar a conservação. Incluir FR-11 em SM-1 depois de resolver o achado high.
- **Rastreabilidade de jornadas:** FR-6 não declara jornada (o caso de borda está em UJ-2); FR-1, último bullet, repete FR-15. Ambos já apontados no polish (ST-13, ST-5) e não aplicados.
- **Caixa dos termos:** a deriva fora dos FRs ("na carteira" em UJ-1, UJ-4 e UJ-5; "a cobrar" em §1 e UJ-4; "tarefa" em UJ-1) é a sobra conhecida do polish; não é repetida como achado.
- **Fatos de código do addendum:** conferidos em `HEAD` (`41c4671`; `src/` sem mudança desde `8f8755e`): `Client` sem arquivamento; `getTaskRate` testa `if (task.hourlyRate)`, então taxa própria 0 cai para a do Cliente; `DELETE_CLIENT` filtra o Cliente e zera `clientId`; nenhum componente despacha `ADD_CLIENT`, `UPDATE_CLIENT`, `DELETE_CLIENT` nem `UPDATE_TASK_TIME`; `getTotalRevenue` só no `Header`; `$` fixo em `Header.tsx`, `TaskCard.tsx`, `TaskDetailPanel.tsx` e `AddTaskDialog.tsx`; `TaskCard.tsx` soma o timer em andamento; `loadState` faz merge raso; vitest inclui `src/**/*.{test,spec}.{ts,tsx}` e o único teste é `src/test/example.test.ts`. Tudo confere.
- **Observação sem achado:** o `Header` também mostra horas faturáveis totais (`totalBillableHours`); FR-5 só trata da receita. Se a UX for redesenhar o cabeçalho, vale dizer se esse número fica.

## Arquivos de revisão

- `review-rubric.md` (único revisor desta validação)
- `review-polish.md` existe na pasta, mas é do passo de polish da criação, não desta validação; não entrou na síntese.
