# Review de polish: PRD FreelanceFlow, carteira por cliente

Lentes: structure, depois prose (a prose recebeu os achados da structure e pula trechos marcados CUT). Alvos: `prd.md` (4354 palavras) e `addendum.md` (734 palavras). Nenhum arquivo foi editado.

Leitura de propósito: este PRD existe para que PM, UX, arquitetura e quem quebra épicos tenham uma especificação testável e sem ambiguidade da carteira por cliente. Modelo de estrutura: Strategic/Context (pyramid) para o PRD, com Glossário em estilo Reference; Explanation para o addendum.

Verificações mecânicas feitas: nenhum travessão (em dash) nem emoji nos dois arquivos; 17 tags `[ASSUMPTION]` inline, todas presentes no índice §11 (17 entradas); FR-1 a FR-15, NFR-1 a NFR-6, UJ-1 a UJ-5 e perguntas 1 a 9 estão em sequência sem lacunas.

Contagem: structure 20 achados (ST-1 a ST-20; PRD 17, addendum 3); prose 32 achados (PR-1 a PR-32; sufixos a, b, c agrupam o mesmo padrão em vários locais; PRD 27, addendum 5). Total 52.

Convenção das linhas: `ANTIGO -> NOVO`. Onde o NOVO é uma instrução, ela vem em itálico.

---

## Lente 1: structure

Meta de tamanho: 5 a 8 páginas. O PRD tem 4354 palavras, o que equivale a cerca de 8 a 9 páginas (estimativa a 500 palavras por página com títulos e listas). Os cortes abaixo somam cerca de 294 palavras no PRD (6,8%), levando a cerca de 4060, e cerca de 42 no addendum. A meta fica no limite superior; para folga, ver ST-17.

| ID | Pass | Local | Original | Revisado | Mudança |
|---|---|---|---|---|---|
| ST-1 | structure | §1, §2.3 (usam termos antes de §3) | §1 e §2.3 usam Cliente, Tarefa, Cobrança, A cobrar antes do Glossário | CONDENSE: acrescentar ao fim do §0 a frase "Termos do Glossário (§3) aparecem com inicial maiúscula, inclusive nas jornadas." | Quem lê de cima para baixo encontra os termos antes da definição; a frase dá a chave sem reordenar e renumerar o documento (+17 palavras) |
| ST-2 | structure | §0 (132 palavras) | Parágrafo único com seis funções (escopo, público, origem, vocabulário, FRs, tags, addendum) | CONDENSE: ver PR-14 para o texto | Cortar o raciocínio sobre o status do brief e a explicação de numeração (-37 palavras) |
| ST-3 | structure | §2.3 UJ-2, "Limite da v1" | `**Limite da v1:** se uma Tarefa vem acumulando tempo desde o mês anterior, todo o tempo não cobrado dela entra junto; o app não separa por mês (ver §6).` | CONDENSE: `**Limite da v1:** a Cobrança leva todo o tempo não cobrado da Tarefa, sem separar por mês (ver §6).` | A mesma restrição aparece em UJ-2, §4.3 (descrição) e §6; manter a versão completa em §6 e §4.3 (-17 palavras) |
| ST-4 | structure | §4.3 Descrição (102 palavras) | `Isso estreita o que o brief previa ("conjunto de horas escolhido pelo freelancer"): o freelancer escolhe as Tarefas, não horas soltas dentro de uma Tarefa.` e a repetição de que a unidade é a Tarefa | CONDENSE: manter a regra e a nota sobre o brief em uma frase; remover a segunda explicação da unidade, que já está em §6 | Três locais dizem a mesma coisa; a descrição só precisa da regra e do desvio do brief (-35 palavras) |
| ST-5 | structure | FR-1, último bullet | `O Cliente criado continua existindo após recarregar a página.` | MERGE em FR-15 (já cobre "Cliente" e "recarregar a página") | Duplicata exata de FR-15 (-12 palavras) |
| ST-6 | structure | FR-2, terceiro bullet | `Após mudar a taxa, o valor de toda Cobrança existente do Cliente, cobrada ou recebida, permanece idêntico ao anterior (ver FR-9).` | MERGE em FR-9, primeiro bullet, que já diz "Mudar a taxa do Cliente ... não altera ... nenhum Item de cobrança existente" | Mesma consequência em dois FRs, com risco de divergir (-22 palavras). Se o time preferir manter um teste no FR de edição, deixar só "ver FR-9" |
| ST-7 | structure | FR-3, bloco "Fora de escopo" (35 palavras) | `Apagar Cliente pela interface. O caminho existente de apagar, que solta as Tarefas do Cliente e deixa o dinheiro sem dono, não deve ser exposto.` | CUT | Já dito na descrição de §4.1 e no §8.2; o detalhe técnico do caminho existente está no addendum §1 e §3 (-35 palavras) |
| ST-8 | structure | FR-7, bloco "Notas" (60 palavras) | `[NOTE FOR PM] A necessidade de fundo ... Ver pergunta 9.` | MERGE na pergunta 9 de §10 (que já traz a mesma limitação) e, se desejado, uma linha em §6 | O texto repete a pergunta 9 quase palavra por palavra; uma nota de PM dentro de um FR atrasa a leitura da consequência testável (-60 palavras) |
| ST-9 | structure | FR-10 (título e segundo `[ASSUMPTION]`) | Título "Marcar Cobrança como recebida"; o desfazer do recebimento só existe como bullet de suposição, mas FR-11 e NFR-2 dependem dele ("antes é preciso desfazer o recebimento (FR-10)") | MOVE: retitular `FR-10: Marcar e desmarcar Cobrança como recebida` e transformar o bullet em consequência testável: "`[ASSUMPTION]` O freelancer pode desmarcar uma Cobrança recebida, que volta a cobrada; Cobrado e Recebido voltam aos valores anteriores à marcação." | Um comportamento que outro FR exige está escondido numa suposição; o título e a consequência precisam refletir o que o FR entrega. O conteúdo de produto é o mesmo; a tag permanece e a entrada do índice continua válida |
| ST-10 | structure | FR-13, descrição | `O valor de "receita" acumulada que cartão e detalhe mostram hoje deixa de existir, para não competir com a Carteira.` | MOVE para Consequências: "O valor de receita acumulada deixa de ser exibido no cartão e no detalhe da Tarefa." | FR-5 faz isso como consequência testável; FR-13 deixa o teste na descrição, fora da lista que o QA lê |
| ST-11 | structure | §7 e §8.2 (83 + 63 palavras) | Duas listas de "fora": §7 (explícito) e §8.2 (fora do MVP) | MERGE §8.2 em §7, mantendo a numeração de §8 como "8. Escopo do MVP" apenas com 8.1; levar para §7 os itens que só estão em §8.2: recebimento parcial (pergunta 3), edição de Cobrança, exportar e importar (com a nota de PM) | Dois lugares para consultar o que não entra; §8.2 repete FR-3 e §10 (-50 palavras). Se preferir manter a simetria Dentro/Fora, condensar §8.2 para três linhas |
| ST-12 | structure | §4.4 Descrição | `Realiza todas as jornadas para usuários existentes.` | CONDENSE: `Sustenta todas as jornadas para quem já usa o app.` ou cortar a frase | Nenhuma UJ cobre o usuário existente, então "realiza" não é rastreável; a frase não acrescenta nada (-8 palavras) |
| ST-13 | structure | FR-6 (título e primeira linha) | O FR não declara jornada; o caso de borda está só em UJ-2 e no FR-8 | CONDENSE: acrescentar ao fim da primeira linha `Realiza o caso de borda de UJ-2.` | Rastreabilidade: FR-6 é o único FR de Carteira sem vínculo a uma jornada |
| ST-14 | structure | FR-14 e §10 pergunta 8 | `todos os Clientes passam a ativos` e pergunta 8 sobre os dois Clientes de exemplo | QUESTION: acrescentar a FR-14 `(ver §10, pergunta 8)` | A pergunta 8 não é referenciada em nenhum outro lugar; é a única sem âncora |
| ST-15 | structure | §5 NFR-2 (parágrafo de 94 palavras) | Parágrafo único com quatro regras | CONDENSE (forma): quebrar em lista: "Criar, receber, desfazer recebimento e desfazer Cobrança só movem valor entre A cobrar, Cobrado e Recebido." / "A soma dos três valores de um Cliente só muda quando muda o tempo não cobrado das suas Tarefas faturáveis (tempo novo, troca de Cliente, faturável ligado ou desligado, Tarefa apagada) ou a Taxa efetiva desse tempo." / "Para toda Tarefa, Tempo cobrado nunca passa do Tempo registrado." / "Essas regras devem ser cobertas por testes automatizados." | É o requisito mais crítico do produto e o mais difícil de escanear; sem mudança de palavras, só de forma |
| ST-16 | structure | §9 | SM-1 a SM-4 validam FR-1, 3, 4, 5, 7, 8, 9, 10 e NFR-2; FR-6, 11, 12, 13, 14 e 15 não aparecem em nenhuma métrica | QUESTION: confirmar que está certo deixar de fora, ou estender a lista "Valida" (SM-4 poderia incluir FR-14; SM-3 poderia incluir FR-12) | Metade dos FRs sem métrica associada; para um exemplo de aula basta registrar a decisão |
| ST-17 | structure | PRD inteiro (meta de tamanho) | 4354 palavras | Com ST-2 a ST-12 aceitos: cerca de 4060 palavras (cerca de 8,1 páginas a 500 palavras por página) | Meta de 5 a 8 páginas atendida só no limite. Folga adicional opcional: condensar a introdução de §9 e o texto da pergunta 2 e da pergunta 8 em §10 (cerca de -40 palavras). Trade-off: nenhum corte sacrifica a legibilidade dos FRs |
| ST-18 | structure | addendum §1 (4o bullet) e §3 (último bullet) | Duas menções a `DELETE_CLIENT`: o comportamento atual (§1) e a recomendação (§3) | MERGE: manter só o bullet de §3, abrindo com "`DELETE_CLIENT` hoje remove o Cliente e zera `clientId` das Tarefas; continua no reducer, mas não é exposto na UI. Recomendação: recusar Cliente com Tarefas ou Cobranças, porque o comportamento atual orfana o dinheiro." | Um assunto em um só lugar (-30 palavras) |
| ST-19 | structure | addendum §4, bullet "Componentes" | `Novos componentes shadcn via CLI (components.json), não à mão.` | QUESTION: mover para `AGENTS.md` (já listado como input do PRD) ou cortar | É convenção de projeto, não condiciona o desenho da carteira (-12 palavras) |
| ST-20 | structure | prd.md §0 e addendum | §0 promete `Detalhe técnico (modelo de dados, actions, migração)`; o addendum não tem seção de migração (só o bullet de `loadState` em §1) | CONDENSE o §0: "(modelo de dados, actions e carga de dados antigos)" ou acrescentar ao addendum uma seção curta sobre normalização na carga | A promessa do índice não bate com o conteúdo do addendum |

PRESERVE (parecem cortáveis, mas servem à leitura): §8.1 "Dentro" (mapa de escopo com os FRs), §1 terceiro parágrafo ("O ganho é de foco"), as jornadas UJ-1 a UJ-5 (curtas e ancoram os FRs) e o índice §11 (exigido pelas regras do documento).

Resumo da lente structure: 20 achados (ST-17 e ST-20 tratam de meta de tamanho e de coerência com o addendum; ST-14 e ST-16 são perguntas ao autor).

---

## Lente 2: prose

Estilo preservado: tom técnico e direto, frases curtas, vocabulário de produto em português do Brasil, "freelancer" e "app" como estrangeirismos aceitos, JTBD em primeira pessoa (§2.1), consequências em lista. Não foram tocados frontmatter nem blocos de código. Trechos CUT/MERGE da lente structure (ST-3 a ST-8) foram pulados.

### PRD: consistência com o Glossário

| ID | Local | Problema | Antigo | Novo |
|---|---|---|---|---|
| PR-1 | §0, §1, §2.3 (UJ-2, UJ-3) | Os três estados do dinheiro aparecem em minúscula, mas o Glossário os define como A cobrar, Cobrado e Recebido | §0: `quanto está a cobrar, cobrado e recebido` | `quanto está A cobrar, Cobrado e Recebido` |
| PR-1b | §1, parágrafo 2 | idem | `**a cobrar** (trabalho feito que ninguém pediu para pagar), **cobrado** (pedido de pagamento feito, aguardando) e **recebido**` | `**A cobrar** (trabalho feito que ninguém pediu para pagar), **Cobrado** (pedido de pagamento feito, aguardando) e **Recebido**` |
| PR-1c | UJ-2 | idem | `"Agência Norte: a cobrar 3.480"` e `O valor sai de "a cobrar" e vai para "cobrado".` | `"Agência Norte: A cobrar 3.480"` e `O valor sai de "A cobrar" e vai para "Cobrado".` |
| PR-1d | UJ-3 | idem | `O valor sai de "cobrado" e vai para "recebido".` | `O valor sai de "Cobrado" e vai para "Recebido".` |
| PR-1e | UJ-4 | idem | `passam a contar como "a cobrar" daquele cliente` | `passam a contar como "A cobrar" daquele Cliente` |
| PR-2 | FR-2, segundo bullet | Uso errado de Taxa efetiva: o Glossário define Taxa efetiva como a taxa resultante (da Tarefa, senão do Cliente); a taxa própria é outra coisa | `das Tarefas do Cliente sem Taxa efetiva própria passa a usar a taxa nova` | `das Tarefas do Cliente sem taxa própria passa a usar a taxa nova` |
| PR-3 | UJ-2; FR-6 (descrição e bullets 1 e 2); FR-8 bullet 5; FR-13 último bullet; addendum §4 | "tempo em andamento" é sinônimo de "tempo do Timer ativo" (SM-C2 já usa "tempo do Timer ativo") | FR-6: `quando há tempo em andamento que ainda não entra em A cobrar` | `quando há tempo do Timer ativo que ainda não entra em A cobrar` (idem nos outros locais: `o tempo em andamento` -> `o tempo do Timer ativo`) |
| PR-3b | FR-6, bullet 1 | idem | `não inclui o tempo em andamento` | `não inclui o tempo do Timer ativo` |
| PR-4 | UJ-1, UJ-2, FR-6 | "timer" em minúscula como termo livre, ao lado de Timer ativo | UJ-2: `se o timer de uma dessas tarefas estiver rodando` | `se houver Timer ativo em uma dessas Tarefas` |
| PR-4b | UJ-1 | idem | `cria a tarefa vinculada a esse cliente e liga o timer` | `cria a Tarefa vinculada a esse Cliente e inicia o timer` (manter "timer" só como ação; o estado é Timer ativo) |
| PR-5 | §1 parágrafo 1; UJ-1; UJ-2; UJ-4 | "horas" no lugar de Tempo registrado e Horas sem cliente | §1: `esconde horas sem cliente como se valessem zero` | `esconde Horas sem cliente como se valessem zero` |
| PR-5b | UJ-4 | idem | `duas tarefas faturáveis com horas registradas e sem cliente` | `duas Tarefas faturáveis com Tempo registrado e sem Cliente (Horas sem cliente)` |
| PR-5c | UJ-2 | idem | `vê as tarefas com horas ainda não cobradas` | `vê as Tarefas com tempo ainda não cobrado` |
| PR-6 | §1, UJ-1 a UJ-5 | Termos do Glossário em minúscula (cliente, tarefa, cobrança, carteira) em trechos que descrevem o produto | §1: `a carteira responde em uma tela quanto lhe devem e quem deve` | `a Carteira responde em uma tela quanto lhe devem e quem deve` |
| PR-6b | §1 | idem | `O freelancer passa a cadastrar os próprios clientes` | `O freelancer passa a cadastrar os próprios Clientes` |
| PR-6c | UJ-1 | idem | `O cliente aparece na carteira com tudo zerado até a primeira parada do timer.` | `O Cliente aparece na Carteira com A cobrar, Cobrado e Recebido em zero até o primeiro registro de Tempo registrado.` |
| PR-6d | UJ-2 | idem | `confirma a cobrança` ... `Ela envia o pedido de pagamento por fora do app.` | `confirma a Cobrança` ... (manter o resto) |
| PR-6e | UJ-5 | idem | `Ele some da lista de clientes para tarefas novas, mas suas cobranças e recebimentos continuam consultáveis na carteira.` | `Ele deixa de aparecer como opção para Tarefas novas, mas suas Cobranças continuam consultáveis na Carteira.` |
| PR-7 | FR-13, primeira linha e segundo bullet | "tempo A cobrar" mistura um estado de dinheiro com tempo | `quanto do seu tempo já foi cobrado e quanto está A cobrar` | `quanto do seu tempo já foi cobrado (Tempo cobrado) e quanto resta por cobrar` |
| PR-7b | FR-13, segundo bullet | idem | `Tempo cobrado + tempo A cobrar = Tempo registrado.` | `Tempo cobrado + tempo ainda não cobrado = Tempo registrado.` |
| PR-7c | FR-13, primeiro bullet | idem | `exibe Tempo cobrado e tempo A cobrar, com os respectivos valores` | `exibe Tempo cobrado e tempo ainda não cobrado, com os respectivos valores` |
| PR-8 | FR-12, terceiro bullet | "Cobranças cobradas" soa repetitivo e ambíguo | `A soma dos totais das Cobranças cobradas é igual ao Cobrado do Cliente; a das recebidas, ao Recebido.` | `A soma dos totais das Cobranças com status cobrada é igual ao Cobrado do Cliente; a das com status recebida, ao Recebido.` |
| PR-9 | §6 bullet 1; §10 pergunta 4 e 6 | "recebimentos", "pagamento" e "cobrado" em minúscula competem com Cobrança recebida e Cobrado | §6: `apaga Cobranças e recebimentos sem volta` | `apaga Cobranças, inclusive as recebidas, sem volta` |
| PR-9b | §10 pergunta 4 | idem | `Como o freelancer define "cobrado"?` | `Como o freelancer define "Cobrado"?` |
| PR-9c | §10 pergunta 6 | idem | `O freelancer aceita registrar pagamento à mão?` | `O freelancer aceita marcar Cobranças como recebidas à mão?` |
| PR-10 | §1 parágrafo 1; FR-14 bullet 2; §7 último item | "receita" não é termo do Glossário; aparece como valor legado e como categoria futura | §1: `calculada como tempo vezes taxa e somada para sempre` | `calculada como Tempo registrado vezes Taxa efetiva e somada para sempre` |
| PR-10b | FR-14, bullet 2 | idem | `é igual à receita que a versão anterior mostrava` | `é igual à receita (Tempo registrado vezes Taxa efetiva) que a versão anterior mostrava` |
| PR-10c | §7 | idem | `Previsão, risco e concentração de receita por cliente.` | `Previsão, risco e concentração do Recebido por Cliente.` |

### PRD: clareza, tags e referências

| ID | Local | Problema | Antigo | Novo |
|---|---|---|---|---|
| PR-11 | §4.2 Descrição | A frase de estados disjuntos aparece duas vezes, a segunda com a tag | `Os três estados são disjuntos: cada valor está em exatamente um deles. `[ASSUMPTION]` Estados disjuntos, de modo que o dinheiro passa de A cobrar para Cobrado e depois para Recebido.` | `` `[ASSUMPTION]` Os três estados são disjuntos: cada valor está em exatamente um deles, e o dinheiro passa de A cobrar para Cobrado e depois para Recebido.`` (índice §11 permanece válido) |
| PR-12 | FR-2, quarto bullet | Tag no meio da frase, ao contrário dos outros bullets | `Após mudar o nome, Cobranças antigas passam a exibir o nome novo `[ASSUMPTION]`: o nome não é congelado, só tempo e taxa.` | `` `[ASSUMPTION]` Após mudar o nome, Cobranças antigas passam a exibir o nome novo: o nome não é congelado, só tempo e taxa.`` |
| PR-12b | FR-9, segundo bullet | Tag no fim e mistura regra testável com suposição | `...não altera nem remove Cobranças existentes que a incluem; o Item de cobrança continua exibindo o título da Tarefa como era no momento da cobrança `[ASSUMPTION]`.` | Dois bullets: `Trocar o Cliente da Tarefa, desmarcá-la como faturável ou apagá-la não altera nem remove Cobranças existentes que a incluem.` e `` `[ASSUMPTION]` O Item de cobrança continua exibindo o título da Tarefa como era no momento da Cobrança.`` |
| PR-13 | §2.2 bullet 4; NFR-3; NFR-6 | Tag seguida de fragmento ou de minúscula, inconsistente com as demais | §2.2: `` `[ASSUMPTION]` Uso em um único navegador de um único computador (herdado do brief).`` | `` `[ASSUMPTION]` O uso acontece em um único navegador de um único computador (herdado do brief).`` |
| PR-13b | NFR-3 | idem | `` `[ASSUMPTION]` o valor de cada Item de cobrança é arredondado`` | `` `[ASSUMPTION]` O valor de cada Item de cobrança é arredondado`` |
| PR-13c | NFR-6 | idem | `` `[ASSUMPTION]` a Carteira abre e atualiza`` | `` `[ASSUMPTION]` A Carteira abre e atualiza`` |
| PR-14 | §0 | Frase com três ideias, aposto desajeitado e passiva pesada | `Serve ao PM, a quem for desenhar UX e arquitetura, e a quem for quebrar o trabalho em épicos e histórias. Parte do brief aprovado no gate 1 (`briefs/brief-freelanceflow-bmad-2026-11-23/brief.md`; o frontmatter do brief ainda marca `status: draft`) e do intent do brainstorm de 2026-11-23, sem repetir o raciocínio de lá.` | `Serve ao PM e a quem for desenhar UX e arquitetura ou quebrar o trabalho em épicos e histórias. Parte do brief aprovado no gate 1 (`briefs/brief-freelanceflow-bmad-2026-11-23/brief.md`, cujo frontmatter ainda marca `status: draft`) e do intent do brainstorm de 2026-11-23, sem repetir o raciocínio deles.` |
| PR-14b | §0 | "numeradas de forma global" e "Toda inferência sem confirmação" | `com requisitos funcionais (FR) numerados de forma global e consequências testáveis` | `com requisitos funcionais (FR) numerados globalmente, cada um com consequências testáveis` |
| PR-14c | §0 | Promessa do addendum não bate com o conteúdo (ver ST-20) | `(modelo de dados, actions, migração)` | `(modelo de dados, actions e carga de dados antigos)` |
| PR-15 | §3, primeira linha | "Leitores e workflows seguintes" é vago | `Leitores e workflows seguintes devem usar estes termos exatamente.` | `Este documento e os artefatos derivados (arquitetura, épicos, histórias) usam estes termos exatamente, sem sinônimos.` |
| PR-16 | FR-4 último bullet; FR-10 bullet 3; §9 intro; UJ-2 | Referências a §10 sem número da pergunta | FR-4: `(símbolo em aberto, ver §10)` | `(símbolo em aberto, ver §10, pergunta 2)` |
| PR-16b | FR-10 | idem | `não há recebimento parcial na v1 (ver §10)` | `não há recebimento parcial na v1 (ver §10, pergunta 3)` |
| PR-16c | §9, primeira linha | idem | `metas numéricas ficam em aberto (pergunta 7)` | `metas numéricas ficam em aberto (ver §10, pergunta 7)` |
| PR-16d | §8.2 | idem | `a v1 trata pagamento como total (pergunta 3)` | `a v1 trata o recebimento como total (ver §10, pergunta 3)` |
| PR-17 | FR-15, bullet | Lista sem separação clara dos dois grupos de ações | `Após criar, editar, arquivar Cliente, criar, receber ou desfazer Cobrança e recarregar a página, a Carteira mostra os mesmos valores de antes do recarregamento.` | `Após criar, editar ou arquivar um Cliente, ou criar, receber ou desfazer uma Cobrança, e depois recarregar a página, a Carteira mostra os mesmos valores de antes do recarregamento.` |
| PR-18 | §4.3 Descrição | "Tempo registrado" usado para o tempo acrescentado depois, o que contradiz o Glossário (total acumulado) | `Tempo registrado depois disso volta a ficar A cobrar.` | `O tempo acrescentado depois disso volta a ficar A cobrar.` |
| PR-18b | §4.3 Descrição | "cobrado" entre aspas em minúscula | `o que define "cobrado" é a ação do freelancer` | `o que define "Cobrado" é a ação do freelancer` |
| PR-19 | UJ-3, última frase | "não deve mais nada" não é verificável com os termos do Glossário | `A carteira mostra que a agência não deve mais nada.` | `A Carteira mostra A cobrar e Cobrado em zero para "Agência Norte".` |
| PR-20 | FR-6, bullet 2 | "tempo acumulado" é ambíguo (Tempo registrado ou tempo do timer encerrado) | `o A cobrar do Cliente aumenta pelo tempo acumulado vezes a Taxa efetiva` | `o A cobrar do Cliente aumenta pelo tempo do timer encerrado vezes a Taxa efetiva` |
| PR-21 | FR-8, bullet 5 | Tempo registrado "até agora" e "tempo em andamento" no mesmo trecho | `o app avisa que só o Tempo registrado até agora entra; o tempo em andamento fica A cobrar quando o timer parar` | `o app avisa que só o Tempo registrado entra; o tempo do Timer ativo fica A cobrar quando o timer parar` |
| PR-22 | FR-11, primeiro bullet | "volta a ser A cobrar" | `o tempo dos seus Itens volta a ser A cobrar` | `o tempo dos seus Itens volta a contar como A cobrar` |
| PR-23 | §1, parágrafo 3 | Registro coloquial ("passa a viver") destoa do resto | `O dinheiro passa a viver junto do registro de horas, no mesmo app` | `O dinheiro passa a ficar junto do registro de tempo, no mesmo app` |
| PR-24 | §8.2 nota de PM | Frase ambígua ("Item com peso emocional") | `Item com peso emocional e de risco alto: se a decisão for "requisito", entra antes dos épicos como nova funcionalidade.` | `Este item tem risco alto e peso emocional para o usuário: se a decisão for "requisito", entra como nova funcionalidade antes da quebra em épicos.` |
| PR-25 | §3, Tarefa faturável | Definição circular | `Tarefa marcada como faturável. Só Tarefas faturáveis geram dinheiro na Carteira.` | `Tarefa que o freelancer marcou como faturável. Só Tarefas faturáveis geram dinheiro na Carteira.` |
| PR-26 | FR-4 (Backlog) e SM-C1 (Done) | Nomes de coluna soltos, sem a palavra "coluna" | FR-4: `inclusive de volta ao Backlog`; SM-C1: `cobrar ao mover para Done` | `inclusive de volta à coluna Backlog`; `cobrar ao mover para a coluna Done` |
| PR-27 | §11, rótulos | Formato misto: `§2.2:` e `§4.1 FR-1:` | `§4.2: A cobrar, Cobrado e Recebido são estados disjuntos.` | `§4.2 (descrição): A cobrar, Cobrado e Recebido são estados disjuntos.` e `§2.2: ...` -> `§2.2 (público): ...` |

### Addendum

| ID | Local | Problema | Antigo | Novo |
|---|---|---|---|---|
| PR-28 | Addendum, abertura | Falta o mapa entre termos do Glossário e nomes de código; o texto alterna `Charge`, "cobrança", "tarefa" e `toCharge` (que é A cobrar, não Cobrança) | `Nada aqui é requisito: é ponto de partida para `bmad-architecture` e para as histórias.` | Acrescentar: `Termos do PRD e nomes de código: Cobrança = Charge; Item de cobrança = ChargeItem; A cobrar = toCharge; Tempo cobrado = chargedSeconds. O texto usa os termos do Glossário do PRD, com inicial maiúscula.` |
| PR-29 | Addendum §4, 1o e 2o bullets; §1 bullet 4 | "timer ativo" e "tempo em andamento" em vez de Timer ativo | `**Tarefa com timer ativo no momento da cobrança:** `timeSpent` já exclui o tempo em andamento` | `**Tarefa com Timer ativo no momento da Cobrança:** `timeSpent` já exclui o tempo do Timer ativo` |
| PR-30 | Addendum §4, bullet 2 | Termos do Glossário em minúscula e entre aspas | `**Tarefa trocada de cliente depois de cobrada:** a Charge continua do cliente antigo; `unbilledSeconds` passa ao cliente novo. Consistente com a regra "Tempo cobrado é por tarefa".` | `**Tarefa trocada de Cliente depois de cobrada:** a Cobrança continua do Cliente antigo; `unbilledSeconds` passa ao Cliente novo. Consistente com a regra "Tempo cobrado é por Tarefa".` |
| PR-31 | Addendum §4, bullet 3 | Mesmo problema de termos | `a regra "tempo cobrado da tarefa = soma dos itens" se mantém` | `a regra "Tempo cobrado da Tarefa = soma dos Itens de cobrança" se mantém` |
| PR-32 | Addendum §1, bullets 3 e 5 | Anglicismo e construção estranha | `O teste é por valor verdadeiro (`if (task.hourlyRate)`)` e `START_TIMER (que comita o timer anterior)` | `O teste usa valor verdadeiro (`if (task.hourlyRate)`)` e `START_TIMER (que consolida o timer anterior)` |

---

## Resumo

- structure: 20 achados. Cortes propostos: cerca de 294 palavras no PRD (6,8%) e cerca de 42 no addendum; PRD vai de 4354 para cerca de 4060 palavras. Meta de 5 a 8 páginas atendida no limite (estimativa).
- prose: 32 achados (agrupados por padrão, com vários locais por achado onde aplicável). Os de maior impacto são PR-2 (Taxa efetiva própria), PR-1 e PR-6 (estados e termos em minúscula), PR-3 e PR-4 (tempo em andamento e timer), PR-11 e PR-12 (tags de suposição).
- Compensações de compreensão: nenhuma das propostas corta jornadas, exemplos nem consequências testáveis; ST-8 e ST-11 removem repetição, não informação.
