# Reconciliação: brainstorm-intent.md contra PRD e addendum

Fonte: `_bmad-output/brainstorming/brainstorm-dinheiro-e-clientes-2026-11-23/brainstorm-intent.md`
Alvos: `prd.md`, `addendum.md` (mesma pasta). Nenhum dos dois foi editado.

## Tabela

| Item da fonte | Onde está no PRD/addendum | Observação |
|---|---|---|
| 1. Público: freelancer por hora com vários clientes | PRD §2 | Refletido. |
| 1. Dinheiro vive em planilha, conversa e memória, longe das horas | PRD §1 ("substitui a planilha paralela"), SM-3 | Refletido. "Conversa e memória" só implícito. |
| 1. Não sabe quanto tem a receber, de quem | PRD §2.1, FR-4, FR-5 | Refletido. |
| 1. Esquece de cobrar porque cobrar segue o calendário do cliente (fechamento, NF), não o dele | PRD §2.1 (JTBD contextual), UJ-2; §7 exclui regras por ciclo; §10 Q5 | Parcial. Aparece só como JTBD e cenário. Nenhum FR ou SM trata o esquecimento: a Carteira é passiva e, sem período, não separa "o mês fechado" do cliente (ver Lacunas 1). |
| 1. Juntar horas, descrever e calcular dá trabalho; cobrança vai para "semana que vem" | FR-8 (total antes de confirmar), SM-C1; texto de cobrança em §7 (segunda aposta) | Parcial. Esforço de calcular é atacado; o de descrever fica na segunda aposta, o que é coerente. UJ-2 diz "seleciona todas", mas FR-8 não exige seleção em lote. |
| 1. Necessidade de fundo: sentir que o trabalho virou dinheiro garantido, sem lembrar sozinho | PRD §1 (último parágrafo), §2.1 emocional | Refletida como texto. Sem FR, SM nem critério que a verifique; "garantido" não é distinguido de "cobrado". |
| 1. Separar trabalhado, cobrado, recebido por cliente; app mistura num número só | PRD §1, FR-4, FR-5, glossário | Refletido. "Trabalhado" vira A cobrar + Cobrado + Recebido; não há total "trabalhado" explícito (aceitável). |
| 2. Cliente fixo por falta de UI, não de modelo; ADD/UPDATE/DELETE_CLIENT sem dispatch; só Header usa getTotalRevenue | Addendum §1; PRD FR-1 a FR-3, FR-5 | Refletido. |
| 2. `TimeEntry` existe, `timeEntries` nunca gravado; sem data não há "a receber em novembro" nem "atrasado" | Addendum §1; PRD §6 (sem sessões), §7 (período, vencimento) | Refletido. |
| 2. Receita = timeSpent x taxa somada para sempre; sem estado cobrado/pago; total nunca diminui | PRD §1, FR-4 | Refletido no Header. Persiste em TaskCard (ver Lacunas 2). |
| 2. `timeSpent` não inclui timer em andamento | Glossário (Tempo registrado, Timer ativo), FR-6, FR-8, UJ-2, addendum §4 | Refletido. |
| 2. DELETE_CLIENT zera clientId e orfana o dinheiro | FR-3 (fora de escopo), §8.2, addendum §1 e §3 | Refletido. Addendum só sugere "avaliar recusar", não exige proteção do reducer. |
| 2. `getTaskRate` devolve 0 sem cliente e esconde trabalho sem dono | FR-7, UJ-4, SM-2, addendum §1 | Refletido. Nota: com taxa própria na tarefa e sem cliente, `getTaskRate` não devolve 0; FR-7 já cobre pois alerta por tarefa sem cliente. |
| 2. Taxa alterada reescreve o passado; cobrança passada imutável | FR-2, FR-9, SM-4, NFR-3 | Refletido. |
| 2. Sem backend: saída é texto ou PDF; `loadState` com merge raso exige default em `getDefaultState` | NFR-1, §7 (PDF fora), FR-14; addendum §1 e §2 | Refletido. PDF fora do v1 é decisão do PRD, mais restrita que a fonte; não contradiz. |
| 3. Direção: cadastro de clientes na UI + total por cliente em três estados, só localStorage, sem fatura formal | PRD §0, §1, §8.1, NFR-1 | Refletido. |
| 3. Por quê: cliente não existe de verdade, sem isso ninguém usa feature de dinheiro | PRD §1 (parcial); FR-1 | O "porquê" não é repetido (PRD §0 declara não repetir). Aceitável. |
| 3. Por quê: valor alto, esforço baixo; dependência encadeada (cliente antes de dinheiro; sem status não há "não cobrado") | Ausente no PRD (só no brainstorm) | Racional de priorização não carregado. Baixa relevância para o PRD. |
| 3. Cadastro mínimo: nome e taxa | FR-1 | Refletido (cor automática como `[ASSUMPTION]`). |
| 3. Status de cobrança independente da coluna do quadro | FR-4 ("mover entre colunas não altera"), §4.3, SM-C1 | Refletido. |
| 3. Arquivar em vez de apagar, mantendo histórico | FR-3, UJ-5, SM-4 | Refletido. |
| 4. Segunda aposta: fechamento do mês por cliente, congela taxas e horas, gera texto WhatsApp/e-mail | PRD §7 (uma linha), §6 | Parcial. Nomeada, mas não dita a dependência explícita de "primeira aposta + gravar timeEntries por sessão" nem o "imutável". §6 cita sessões; §7 cita dependência de período/vencimento. |
| 4. Depois: previsão e risco, concentração por cliente, vencimento por prazo de pagamento | PRD §7 | Refletido. Sem registro de que dependem das duas apostas. |
| 4. Compatibilidade da primeira aposta com a segunda (timeEntries futuros) | Ausente | Addendum não diz como Charge/ChargeItem por tarefa coexistirá com sessões (Lacunas 4). |
| 5. Q1 definição de "cobrado" (hora, Done, aprovada) | PRD §10 Q4 | Refletido; v1 assume marcação manual. |
| 5. Q2 ciclo varia por cliente | PRD §10 Q5 | Refletido. |
| 5. Q3 aceita registrar pagamento à mão | PRD §10 Q6 | Refletido. |
| 5. Q4 perder localStorage aceitável ou exportar/importar | PRD §6, §8.2, §10 Q1 | Refletido; tratado como maior risco. |
| 6. Fora: NF, e-mail, multi-moeda, banco, sync, unidade não-hora | PRD §2.2, §7 | Refletido por completo. |
| 7. Critério: cadastrar, editar, arquivar pela UI | FR-1 a FR-3, SM-3 | Refletido. |
| 7. Critério: três estados por cliente, não número único | FR-4, FR-5, SM-1 | Refletido. |
| 7. Critério: marcar cobradas e depois recebidas altera totais sem depender da coluna | FR-8, FR-10, FR-4 | Refletido, mas em granularidade de Tarefa inteira, não "horas" (PRD §6 admite). |
| 7. Critério: horas sem cliente visíveis, não "R$ 0" | FR-7, SM-2 | Refletido só na Carteira (Lacunas 2). |
| 7. Critério: mudar taxa não altera horas já cobradas | FR-2, FR-9, SM-4 | Refletido. |
| 7. Critério: arquivar preserva histórico financeiro | FR-3, SM-4 | Refletido. |
| Contradições | n/a | Nenhuma contradição direta encontrada. |

## Lacunas (priorizadas)

1. Média. "Cobrar segue o calendário do cliente" é a causa do esquecimento na fonte, mas só vira JTBD e UJ-2. Sem período (§7) e com cobrança por Tarefa inteira (§4.3, §6), a Carteira não consegue mostrar "o que fechou neste mês do cliente". UJ-2 ("no dia de fechamento ... a cobrar 3.480 ... seleciona todas") sugere que o fechamento funciona, quando em Tarefa longa o valor mistura meses. Sugestão: registrar em §6 ou UJ-2 que o v1 não separa por período, ou ajustar o texto da UJ. Hoje §6 só cobre o caso de "só horas de novembro".
2. Média. Critério da fonte "horas sem cliente não aparecem como R$ 0" e o problema "número único que nunca diminui" são tratados só na Carteira e no Header (FR-5, FR-7). `TaskCard.tsx` usa `getTaskRevenue` (confirmado no código) e continuará exibindo receita acumulada por Tarefa, inclusive Tarefa sem cliente com valor 0 e Tarefa já cobrada. O PRD não diz o que acontece com esse número no cartão nem no painel de detalhe (FR-13 só adiciona cobrado/a cobrar no detalhe).
3. Baixa. Necessidade emocional ("dinheiro garantido, sem lembrar sozinho") está só no texto de visão e JTBD. Nenhum SM, FR ou critério de UX a persegue (por exemplo, destaque de Clientes com A cobrar parado). Se a intenção é só orientar UX, basta uma nota de UX; hoje a Carteira é passiva.
4. Baixa. Segunda aposta: o PRD nomeia o fechamento mas não registra que ele depende da primeira aposta e de gravar `timeEntries` por sessão, nem que o fechamento é imutável. O addendum não aponta como `ChargeItem` por tarefa convive com cobrança por sessão depois. Registrar como ponto de atenção para a arquitetura.
5. Baixa. Racional de priorização (valor alto/esforço baixo, dependência encadeada) não está no PRD. Aceitável pelo §0, que declara não repetir o raciocínio.
6. Baixa. `DELETE_CLIENT` segue no reducer; addendum só diz "avaliar recusar cliente com tarefas ou cobranças". A fonte descreve o risco de orfanar dinheiro; vale decidir na arquitetura em vez de deixar em aberto.
