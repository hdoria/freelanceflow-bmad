# Reconciliação: brief-freelanceflow-bmad-2026-11-23 (brief.md + .memlog.md) contra PRD e addendum

Alvo: `prd.md` e `addendum.md` desta pasta. Legenda: refletido, parcial, ausente, contradito.

## Tabela

| Item da fonte | Onde está no PRD/addendum | Observação |
|---|---|---|
| Problema: receita única `timeSpent` x taxa que só cresce, nada diminui quando o cliente paga | PRD §1 | Refletido quase literal. |
| Problema: cliente não existe de verdade (ADD/UPDATE/DELETE no reducer sem componente; seed fixo) | Addendum §1; PRD FR-1, §10 Q8 | Refletido. |
| Problema: horas sem cliente valem R$ 0 silenciosamente | PRD §1, FR-7, UJ-4 | Refletido. |
| Problema: cobrança por planilha/memória, vai para "semana que vem" | PRD §1, §2.1 (JTBD contextual) | Refletido como motivação. Não há mecanismo que ataque o "esquecer" (ver Lacuna 2). |
| Solução 1: cadastro de clientes (criar, editar, arquivar; nome e taxa; arquivar em vez de apagar) | FR-1, FR-2, FR-3, §4.1 | Refletido. PRD acrescenta desarquivar e cor. |
| Solução 2: carteira por cliente com a cobrar, cobrado, recebido | §4.2, FR-4, FR-5 | Refletido. |
| Solução 3: status de cobrança próprio, manual, independente da coluna (Backlog não reabre o dinheiro) | FR-4 (consequência sobre mover entre colunas), §4.3 intro, SM-C1 | Refletido. |
| Solução 3: marcação de "horas" cobradas | §4.3, FR-8, §6 | Parcial: ver Lacuna 3 (unidade vira a Tarefa inteira). |
| Solução 4: horas sem cliente como alerta, não R$ 0 | FR-7 | Refletido. PRD restringe a Tarefas faturáveis (`[ASSUMPTION]`, brief não restringe). |
| Solução 5: valor cobrado imutável ao mudar taxa | FR-2, FR-9, SM-4, NFR-2 | Refletido. |
| Diferencial: sem moat técnico; foco, dinheiro junto do registro de horas, sem integração, substitui planilha | PRD §1 (parágrafo "O ganho é de foco") | Refletido. |
| Diferencial: sem backend mantém o produto "simples e privado", ao custo de limites | NFR-1, §6 | Parcial: custo (limites) está em §6; o valor "privado" não é dito como razão (ver Lacuna 5). |
| Persona: freelancer por hora, vários clientes, solo, sem equipe financeira | §2, §2.2 | Refletido. |
| Necessidade emocional: sentir que o trabalho feito virou dinheiro garantido, sem depender de lembrar sozinho | §1 (último parágrafo), §2.1 emocional, §8.2 `[NOTE FOR PM]` | Refletido como texto; sem FR/métrica que a sustente (ver Lacuna 2). |
| [ASSUMPTION] um navegador, um dispositivo | §2.2, §11 | Refletido. |
| [ASSUMPTION] registro manual de cobrança e pagamento; validar (pergunta 3 do intent) | §10 Q6, §4.3 | Refletido. |
| Critério: cadastrar, editar, arquivar clientes pela UI | FR-1 a FR-3 | Refletido. |
| Critério: ver a cobrar/cobrado/recebido por cliente em vez de número único | FR-4, FR-5 | Refletido. |
| Critério: marcar cobrado e depois recebido altera totais sem depender da coluna | FR-4, FR-8, FR-10 | Refletido. |
| Critério: horas sem cliente visíveis, não R$ 0 | FR-7 | Refletido. |
| Critério: mudar taxa não altera cobrado | FR-9, SM-4 | Refletido. |
| Critério: arquivar preserva histórico financeiro | FR-3, FR-12, SM-4, UJ-5 | Refletido. |
| Critérios sem metas numéricas | §9 intro, §10 Q7 | Refletido. |
| Escopo dentro (cadastro, totais, marcação manual, alerta, valor congelado) | §8.1 | Refletido; PRD adiciona desfazer, consulta, migração (FR-11 a FR-15). |
| Escopo fora: nota fiscal, e-mail, multi-moeda, integração bancária, sync, unidade não-hora, fatura formal | §7, §2.2 | Refletido. |
| Escopo fora: período, vencimento, atrasado (dependem de `timeEntries` por sessão) | §7, §6 | Refletido. |
| Restrição: persistência só via `saveState`/`loadState`; estado só por action; default em `getDefaultState` | NFR-1; addendum §1, §3 | Refletido (detalhe técnico no addendum). |
| Restrição: `timeSpent` exclui timer em andamento; a cobrar abaixo da realidade; sinalizar na UI | FR-6, §6, UJ-2, FR-8, addendum §4 | Refletido. |
| Restrição: `DELETE_CLIENT` orfana o dinheiro; arquivar substitui | FR-3 (fora de escopo), §8.2, addendum §3 | Refletido. |
| [ASSUMPTION] marcar cobrado exige registro com valor congelado (horas e taxa); desenho fica para o PRD | FR-8, FR-9, glossário (Cobrança, Item de cobrança), addendum §2 | Refletido. |
| Pergunta 1: como definir "cobrado" (registrada, Done, aprovada); v1 manual | §10 Q4, §4.3 intro, SM-C1 | Refletido. |
| Pergunta 2: ciclo varia por cliente; v1 ignora, conjunto escolhido pelo freelancer | §10 Q5 | Parcial: ver Lacuna 3 (escolha é por Tarefa, não por conjunto de horas). |
| Pergunta 3: aceita registrar pagamento à mão | §10 Q6 | Refletido. |
| Pergunta 4: exportar/importar provável requisito; "decidir antes do PRD" | §10 Q1, §6, §8.2 | Refletido como pergunta aberta, não decidida (ver Lacuna 1). |
| Visão: 2ª aposta, fechamento do mês congelando taxas e horas; texto de cobrança para WhatsApp/e-mail | §7 (fora de escopo), §6 | Refletido como fora de escopo. |
| Visão: depois previsão e risco, concentração de receita, vencimento por prazo | §7 | Refletido. |
| Visão: "deixa de ser cronômetro com kanban e vira o lugar onde sabe quanto lhe devem e quem deve" | §1, §4.2 ("resposta para quanto me devem e quem deve") | Refletido na essência; a frase aspiracional de produto não aparece. |
| Memlog: direção = primeira aposta do intent, caminho rápido, headless | PRD §0 (inputs, "parte do brief") | Metadado de processo; sem impacto no PRD. |
| Memlog: cobrado/recebido manuais; export/import provável requisito; timer fora do a cobrar com aviso | §10 Q1, FR-6, §4.3 | Refletido. |
| Brief `status: draft` | PRD §0: "brief aprovado no gate 1" | Contradição menor de registro (ver Lacuna 4). |
| Moeda R$ (brief usa R$ no texto) | §10 Q2, FR-4 | Refletido como pergunta aberta (UI atual usa `$`). |

## Contradições

Nenhuma contradição de conteúdo entre brief e PRD. Há uma divergência de registro (Lacuna 4) e um estreitamento declarado (Lacuna 3).

## Lacunas (priorizadas)

1. **Exportar/importar continua indecidido (§10 Q1, §6, §8.2).** O brief mandava decidir antes do PRD, porque com dinheiro no app a perda de localStorage é o maior risco. O PRD carrega a pergunta de forma honesta e a marca como bloqueio, mas o escopo do MVP não fecha. Não é item perdido; é decisão pendente que precisa de resposta do PM antes dos épicos.
2. **Necessidade emocional "sem depender de lembrar sozinho" sem sustentação mensurável (§1, §2.1, §9).** O PRD cita a necessidade, mas nenhum FR ou métrica a cobre. A Carteira é passiva: nada sinaliza há quanto tempo um valor está "a cobrar", nem ajuda a não esquecer. Idade e vencimento ficaram fora de escopo por dependerem de sessões, então a necessidade fica atendida só por consulta manual. Sugestão: registrar isso como limite consciente em §6 ou acrescentar um SM observável (ex.: ao abrir a Carteira, saber o que ainda não foi cobrado sem recorrer a outra fonte; SM-3 cobre o ciclo, não o esquecimento).
3. **Unidade de cobrança estreitada de "conjunto de horas" para "Tarefa inteira" (§4.3, FR-8, §6).** O brief (pergunta 2) assumiu "marcação por conjunto de horas escolhido pelo freelancer". O PRD só permite escolher Tarefas e cobra todo o tempo não cobrado delas. A razão (sem `timeEntries`) está declarada em §6 e é coerente com o brief, mas a divergência de redação sobre "horas" não é sinalizada como mudança frente ao brief. Vale uma frase no §4.3 ou §10 Q5.
4. **PRD §0 afirma "brief aprovado no gate 1", mas o brief está `status: draft`.** Registro de processo; verificar se a aprovação existe e atualizar o status do brief ou ajustar o texto.
5. **Valor "privado" do sem-backend não aparece como razão (NFR-1).** O brief justifica ficar sem backend por manter o produto "simples e privado". O PRD só diz "sem backend, sem chamada de rede". Baixa prioridade; pode ser uma linha em NFR-1 ou §1.
6. **Frase de visão ("deixa de ser um cronômetro com kanban") não reaproveitada.** Essência presente em §1; sem impacto funcional. Opcional.
