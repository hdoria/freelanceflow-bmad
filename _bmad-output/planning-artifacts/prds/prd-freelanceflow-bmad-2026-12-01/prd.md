---
title: "PRD: FreelanceFlow, carteira por cliente"
status: final
created: 2026-12-01
updated: 2026-12-01
inputs:
  - _bmad-output/planning-artifacts/briefs/brief-freelanceflow-bmad-2026-11-23/brief.md
  - _bmad-output/planning-artifacts/briefs/brief-freelanceflow-bmad-2026-11-23/.memlog.md
  - _bmad-output/brainstorming/brainstorm-dinheiro-e-clientes-2026-11-23/brainstorm-intent.md
  - AGENTS.md
---

# PRD: FreelanceFlow, carteira por cliente

*Título de trabalho, a confirmar.*

## 0. Propósito do documento

Este PRD descreve a primeira aposta de dinheiro do FreelanceFlow: cadastro de clientes na interface e uma carteira que mostra, por cliente, quanto está a cobrar, cobrado e recebido. Serve ao PM, a quem for desenhar UX e arquitetura, e a quem for quebrar o trabalho em épicos e histórias. Parte do brief aprovado no gate 1 (`briefs/brief-freelanceflow-bmad-2026-11-23/brief.md`; o frontmatter do brief ainda marca `status: draft`) e do intent do brainstorm de 2026-11-23, sem repetir o raciocínio de lá. O vocabulário está fixado no Glossário (§3) e deve ser usado sem sinônimos. As funcionalidades estão em §4, com requisitos funcionais (FR) numerados de forma global e consequências testáveis. Toda inferência sem confirmação está marcada `[ASSUMPTION]` e listada em §11. Detalhe técnico (modelo de dados, actions, carga de dados antigos) fica em `addendum.md`, na mesma pasta.

## 1. Visão

O FreelanceFlow é um kanban de tarefas e tempo para freelancers, que roda no navegador e guarda tudo em localStorage. Hoje ele registra horas e mostra uma receita única, calculada como tempo vezes taxa e somada para sempre. Esse número nunca diminui quando o cliente paga, mistura o que foi trabalhado com o que já virou dinheiro e esconde horas sem cliente como se valessem zero.

Esta versão separa o dinheiro em três estados, por cliente: **a cobrar** (trabalho feito que ninguém pediu para pagar), **cobrado** (pedido de pagamento feito, aguardando) e **recebido**. O freelancer passa a cadastrar os próprios clientes, marca à mão o que cobrou e o que recebeu, e a carteira responde em uma tela quanto lhe devem e quem deve. Valores cobrados ficam congelados: mudar a taxa depois não reescreve o passado.

O ganho é de foco, não de tecnologia. O dinheiro passa a viver junto do registro de horas, no mesmo app, e substitui a planilha paralela. A necessidade de fundo, segundo o brief, é sentir que o trabalho feito virou dinheiro garantido sem depender de lembrar sozinho.

## 2. Usuário-alvo

Um único papel: o freelancer que cobra por hora e atende vários clientes ao mesmo tempo, sozinho, sem equipe financeira.

### 2.1 Jobs To Be Done

- **Funcional:** saber, a qualquer momento, quanto tenho a receber e de quem, sem montar planilha.
- **Funcional:** registrar que cobrei um cliente e, depois, que ele pagou, sem perder o vínculo com as horas que geraram a cobrança.
- **Funcional:** cadastrar e manter meus clientes e taxas no próprio app.
- **Emocional:** sentir que o trabalho feito virou dinheiro garantido e que nada ficou esquecido.
- **Contextual:** cobrar no calendário do cliente (fechamento, nota fiscal) sem precisar lembrar de cabeça o que ainda não foi cobrado.

### 2.2 Fora do público (v1)

- Equipes e agências com mais de uma pessoa registrando horas.
- Quem cobra por projeto fechado, por palavra ou por qualquer unidade que não seja hora.
- Quem precisa emitir nota fiscal ou fatura formal pelo app.
- Quem usa o app em mais de um navegador ou dispositivo e espera ver os mesmos dados. `[ASSUMPTION]` Uso em um único navegador de um único computador (herdado do brief).

### 2.3 Jornadas principais

Produto de operador único; as jornadas ficam curtas.

- **UJ-1. Ana cadastra o cliente novo antes da primeira tarefa.** Ana, designer freelancer, fechou com uma agência e quer registrar horas para ela. Abre a área de clientes, cria "Agência Norte" com taxa de 120 por hora, cria a tarefa vinculada a esse cliente e liga o timer. O cliente aparece na carteira com tudo zerado até a primeira parada do timer.
- **UJ-2. Ana cobra o mês da agência.** No dia de fechamento da agência, Ana abre a Carteira e vê "Agência Norte: A cobrar 3.480". Entra no Cliente, vê as Tarefas com tempo ainda não cobrado, seleciona todas e confirma a Cobrança. O valor sai de A cobrar e vai para Cobrado. Ela envia o pedido de pagamento por fora do app. **Caso de borda:** se o timer de uma dessas tarefas estiver rodando, o app avisa que o tempo do Timer ativo não entra nesta Cobrança. **Limite da v1:** a Cobrança leva todo o tempo não cobrado da Tarefa, sem separar por mês (ver §6).
- **UJ-3. Ana registra o pagamento.** Dez dias depois, o dinheiro cai na conta. Ana abre a Cobrança daquele mês e marca como recebida. O valor sai de Cobrado e vai para Recebido. A Carteira mostra que a agência não deve mais nada.
- **UJ-4. Ana encontra horas sem dono.** Na carteira, Ana vê um alerta: duas tarefas faturáveis com horas registradas e sem cliente. Abre cada uma, vincula ao cliente certo, e as horas passam a contar como "a cobrar" daquele cliente.
- **UJ-5. Ana encerra um cliente sem perder o histórico.** O contrato com a TechStart acabou. Ana arquiva o cliente. Ele some da lista de clientes para tarefas novas, mas suas cobranças e recebimentos continuam consultáveis na carteira.

## 3. Glossário

Leitores e workflows seguintes devem usar estes termos exatamente.

- **Cliente:** pessoa ou empresa para quem o freelancer trabalha. Tem nome, taxa por hora e cor. Um Cliente tem zero ou mais Tarefas e zero ou mais Cobranças. Estado: ativo ou arquivado.
- **Cliente arquivado:** Cliente que não aparece para seleção em Tarefas novas, mas mantém Tarefas, Cobranças e totais na Carteira.
- **Tarefa:** cartão do quadro kanban. Pertence a no máximo um Cliente. Acumula Tempo registrado.
- **Tarefa faturável:** Tarefa marcada como faturável. Só Tarefas faturáveis geram dinheiro na Carteira.
- **Taxa efetiva:** taxa por hora usada para valorizar o tempo de uma Tarefa: a taxa própria da Tarefa, se definida e maior que zero; senão, a taxa do Cliente.
- **Tempo registrado:** total de tempo que a Tarefa acumulou com o timer parado. Não inclui o Timer ativo.
- **Timer ativo:** cronômetro rodando em uma Tarefa. Seu tempo só entra no Tempo registrado quando o timer para.
- **Tempo cobrado:** soma do tempo de uma Tarefa já incluído em Cobranças.
- **A cobrar:** estado do dinheiro de trabalho feito e ainda não incluído em Cobrança. Por Tarefa: (Tempo registrado menos Tempo cobrado) vezes a Taxa efetiva atual.
- **Cobrança:** registro, criado pelo freelancer, de que ele pediu pagamento a um Cliente por um conjunto de Tarefas. Pertence a exatamente um Cliente. Contém um ou mais Itens de cobrança. Status: cobrada ou recebida.
- **Item de cobrança:** linha de uma Cobrança: uma Tarefa, o tempo cobrado dela naquele momento e a Taxa efetiva daquele momento, congelados. Valor = tempo vezes taxa.
- **Cobrado:** estado do dinheiro em Cobranças com status cobrada (pedido feito, pagamento não registrado).
- **Recebido:** estado do dinheiro em Cobranças com status recebida.
- **Carteira:** visão que mostra, por Cliente e no total, os valores A cobrar, Cobrado e Recebido.
- **Horas sem cliente:** Tempo registrado em Tarefas faturáveis sem Cliente vinculado.

## 4. Funcionalidades

### 4.1 Cadastro de clientes

**Descrição:** o freelancer cria, edita, arquiva e desarquiva Clientes pela interface. O cadastro mínimo é nome e taxa por hora. Apagar Cliente não é oferecido na interface: arquivar substitui esse caminho e preserva o histórico financeiro. Realiza UJ-1 e UJ-5.

#### FR-1: Criar Cliente

O freelancer pode criar um Cliente informando nome e taxa por hora. Realiza UJ-1.

**Consequências (testáveis):**
- Com nome não vazio (após remover espaços nas pontas) e taxa numérica maior ou igual a zero, o Cliente é criado como ativo e aparece na lista de Clientes, na seleção de Cliente da Tarefa e na Carteira com os três valores em zero.
- Nome vazio ou taxa ausente, negativa ou não numérica impedem a criação e mostram a causa junto ao campo.
- `[ASSUMPTION]` A cor do Cliente é atribuída automaticamente; o freelancer pode trocá-la ao editar.
- `[ASSUMPTION]` Nomes repetidos são permitidos; o app não bloqueia duplicidade.
- `[ASSUMPTION]` Taxa zero é válida e significa trabalho sem cobrança: as Tarefas desse Cliente sem taxa própria geram A cobrar zero e não entram no alerta de FR-7.
- O Cliente criado continua existindo após recarregar a página.

#### FR-2: Editar Cliente

O freelancer pode alterar nome, taxa por hora e cor de um Cliente, ativo ou arquivado.

**Consequências (testáveis):**
- As mesmas validações de FR-1 valem na edição.
- Após mudar a taxa, o valor A cobrar das Tarefas do Cliente sem taxa própria passa a usar a taxa nova.
- Mudar a taxa não altera nenhuma Cobrança existente (consequência testada em FR-9).
- `[ASSUMPTION]` Após mudar o nome, Cobranças antigas passam a exibir o nome novo: o nome não é congelado, só tempo e taxa.

#### FR-3: Arquivar e desarquivar Cliente

O freelancer pode arquivar um Cliente ativo e desarquivar um Cliente arquivado. Realiza UJ-5.

**Consequências (testáveis):**
- Cliente arquivado não aparece como opção ao criar Tarefa nem ao trocar o Cliente de uma Tarefa.
- Tarefas que já pertenciam ao Cliente arquivado mantêm o vínculo e continuam acumulando Tempo registrado normalmente.
- Na Carteira, o Cliente arquivado continua com seus valores A cobrar, Cobrado e Recebido, identificado como arquivado, e entra nos totais gerais.
- `[ASSUMPTION]` A Carteira oferece filtro para esconder Clientes arquivados sem nada A cobrar nem Cobrado.
- Arquivar não altera nenhuma Tarefa nem Cobrança. Desarquivar devolve o Cliente às opções de seleção.

**Fora de escopo:**
- Apagar Cliente pela interface. O caminho existente de apagar, que solta as Tarefas do Cliente e deixa o dinheiro sem dono, não deve ser exposto.

### 4.2 Carteira

**Descrição:** visão dedicada, acessível a partir do cabeçalho, que lista cada Cliente com seus valores A cobrar, Cobrado e Recebido, mais os totais gerais. É a resposta para "quanto me devem e quem deve". `[ASSUMPTION]` Os três estados são disjuntos: cada valor está em exatamente um deles, e o dinheiro passa de A cobrar para Cobrado e depois para Recebido. Realiza UJ-2, UJ-3 e UJ-4.

#### FR-4: Ver totais por Cliente

O freelancer pode ver, para cada Cliente, os valores A cobrar, Cobrado e Recebido.

**Consequências (testáveis):**
- A cobrar de um Cliente = soma, nas suas Tarefas faturáveis, de (Tempo registrado menos Tempo cobrado) vezes a Taxa efetiva atual.
- Cobrado de um Cliente = soma dos Itens de cobrança das suas Cobranças com status cobrada.
- Recebido de um Cliente = soma dos Itens de cobrança das suas Cobranças com status recebida.
- Tarefa não faturável não soma em nenhum dos três valores.
- Mover uma Tarefa entre colunas do quadro, inclusive de volta ao Backlog, não altera nenhum dos três valores.
- Valores monetários são exibidos com duas casas decimais na moeda única do app (símbolo em aberto, ver §10).

#### FR-5: Ver totais gerais

O freelancer pode ver a soma de A cobrar, Cobrado e Recebido de todos os Clientes.

**Consequências (testáveis):**
- Cada total geral é igual à soma do respectivo valor de todos os Clientes, ativos e arquivados.
- O número único de "receita total" exibido hoje no cabeçalho deixa de existir. `[ASSUMPTION]` Em seu lugar, o cabeçalho mostra os três totais gerais ou um atalho para a Carteira; a forma é decisão de UX.

#### FR-6: Aviso de Timer ativo

O freelancer é avisado quando há tempo do Timer ativo, que ainda não entra em A cobrar.

**Consequências (testáveis):**
- Com o Timer ativo em uma Tarefa faturável, a Carteira exibe, no Cliente dessa Tarefa, um aviso de que o valor A cobrar não inclui o tempo do Timer ativo.
- Ao parar o timer, ou ao iniciar o timer em outra Tarefa (o que encerra o anterior), o aviso some e o A cobrar do Cliente aumenta pelo tempo acumulado vezes a Taxa efetiva.
- Apagar a Tarefa com Timer ativo descarta o tempo do Timer ativo, como já acontece hoje; o aviso some sem alterar o A cobrar.
- Sem Timer ativo, nenhum aviso aparece.

#### FR-7: Alerta de Horas sem cliente

O freelancer vê as Horas sem cliente como alerta, nunca como valor zero. Realiza UJ-4.

**Consequências (testáveis):**
- Se existe ao menos uma Tarefa faturável sem Cliente e com Tempo registrado maior que zero, a Carteira exibe um alerta com a quantidade dessas Tarefas e o tempo total delas.
- O alerta permite chegar a cada uma dessas Tarefas para vincular um Cliente.
- Ao vincular um Cliente, a Tarefa sai do alerta e seu tempo não cobrado passa a contar em A cobrar desse Cliente.
- Horas sem cliente não aparecem como valor monetário em nenhum total, nem mesmo como zero.
- `[ASSUMPTION]` Tarefas não faturáveis sem Cliente não disparam o alerta.

**Notas:**
- `[NOTE FOR PM]` A necessidade de fundo ("não depender de lembrar sozinho") não tem FR próprio: a Carteira mostra quanto está A cobrar, mas não há quanto tempo está parado. Destacar A cobrar antigo depende de datas de trabalho, que só chegam com a gravação de sessões de tempo (segunda aposta). Ver pergunta 9.

### 4.3 Cobranças

**Descrição:** o freelancer registra à mão que cobrou um Cliente e, depois, que recebeu. Não há regra automática: o que define "cobrado" é a ação do freelancer, não a coluna da Tarefa nem a data. Como o app não guarda sessões individuais de tempo, a unidade de cobrança é a Tarefa: ao cobrar, todo o tempo ainda não cobrado da Tarefa entra na Cobrança. Tempo registrado depois disso volta a ficar A cobrar. Isso estreita o que o brief previa ("conjunto de horas escolhido pelo freelancer"): o freelancer escolhe as Tarefas, não horas soltas dentro de uma Tarefa. Realiza UJ-2 e UJ-3.

#### FR-8: Criar Cobrança

O freelancer pode criar uma Cobrança para um Cliente escolhendo uma ou mais Tarefas desse Cliente com valor A cobrar maior que zero. Realiza UJ-2.

**Consequências (testáveis):**
- A seleção oferece só Tarefas faturáveis do Cliente com Tempo registrado maior que o Tempo cobrado, mostrando tempo e valor A cobrar de cada uma.
- Antes de confirmar, o freelancer vê o total da Cobrança.
- Ao confirmar, a Cobrança é criada com status cobrada, data de criação e um Item de cobrança por Tarefa, com o tempo não cobrado e a Taxa efetiva daquele momento.
- Após confirmar, o A cobrar do Cliente diminui e o Cobrado aumenta exatamente pelo total da Cobrança; o Recebido não muda.
- Se uma Tarefa selecionada tem Timer ativo, o app avisa que só o Tempo registrado até agora entra; o tempo do Timer ativo fica A cobrar quando o timer parar.
- Não é possível criar Cobrança vazia nem misturar Tarefas de Clientes diferentes.
- `[ASSUMPTION]` Cobrança pode ser criada para Cliente arquivado.

#### FR-9: Valor congelado

O valor de uma Cobrança não muda depois de criada.

**Consequências (testáveis):**
- Mudar a taxa do Cliente ou a taxa própria da Tarefa não altera o tempo, a taxa nem o valor de nenhum Item de cobrança existente.
- Trocar o Cliente da Tarefa, desmarcá-la como faturável ou apagá-la não altera nem remove Cobranças existentes que a incluem.
- `[ASSUMPTION]` O Item de cobrança continua exibindo o título da Tarefa como era no momento da Cobrança.
- Tempo registrado em uma Tarefa depois da Cobrança aparece como novo A cobrar, sem alterar a Cobrança anterior.

#### FR-10: Marcar e desmarcar Cobrança como recebida

O freelancer pode marcar uma Cobrança com status cobrada como recebida e desfazer essa marcação. Realiza UJ-3.

**Consequências (testáveis):**
- Ao marcar, o status passa a recebida e a data de recebimento é registrada.
- O Cobrado do Cliente diminui e o Recebido aumenta exatamente pelo total da Cobrança; o A cobrar não muda.
- `[ASSUMPTION]` A marcação vale para a Cobrança inteira; não há recebimento parcial na v1 (ver §10).
- Ao desfazer a marcação, a Cobrança volta a cobrada, a data de recebimento é apagada e o Recebido diminui e o Cobrado aumenta pelo total da Cobrança. `[ASSUMPTION]` Desfazer existe para corrigir engano.

#### FR-11: Desfazer Cobrança

O freelancer pode desfazer uma Cobrança com status cobrada. `[ASSUMPTION]` Necessário para corrigir cobrança feita por engano, já que não há edição de Cobrança.

**Consequências (testáveis):**
- Ao desfazer, a Cobrança deixa de existir e o tempo dos seus Itens volta a ser A cobrar nas Tarefas que ainda existem e são faturáveis, valorizado pela Taxa efetiva atual.
- O Cobrado do Cliente diminui pelo total da Cobrança.
- Cobrança com status recebida não pode ser desfeita; antes é preciso desfazer o recebimento (FR-10).
- O app pede confirmação antes de desfazer.

#### FR-12: Consultar Cobranças de um Cliente

O freelancer pode ver a lista de Cobranças de um Cliente, ativo ou arquivado.

**Consequências (testáveis):**
- Cada Cobrança mostra data de criação, status, total e, quando recebida, data de recebimento.
- Abrir uma Cobrança mostra seus Itens: título da Tarefa, tempo, taxa e valor.
- A soma dos totais das Cobranças cobradas é igual ao Cobrado do Cliente; a das recebidas, ao Recebido.

#### FR-13: Situação de cobrança na Tarefa

O freelancer pode ver, no cartão e no detalhe de uma Tarefa faturável, quanto do seu tempo já foi cobrado e quanto está A cobrar. O valor de "receita" acumulada que cartão e detalhe mostram hoje deixa de existir, para não competir com a Carteira.

**Consequências (testáveis):**
- O detalhe da Tarefa exibe Tempo cobrado e tempo A cobrar, com os respectivos valores.
- Tempo cobrado + tempo A cobrar = Tempo registrado.
- O valor em dinheiro do cartão da Tarefa é o A cobrar da Tarefa; depois de uma Cobrança que inclua todo o seu tempo, o cartão mostra zero A cobrar, não o total histórico.
- `[ASSUMPTION]` Com Timer ativo, o cartão continua mostrando o tempo do Timer ativo, mas o valor em dinheiro não inclui esse tempo, coerente com FR-6.
- Tarefa faturável sem Cliente e com tempo mostra no cartão um indicador de "sem cliente" no lugar de valor, coerente com FR-7.

### 4.4 Continuidade dos dados

**Descrição:** quem já usa o app tem tarefas, clientes de exemplo e tempo salvos no navegador. A versão nova precisa abrir esses dados sem perda e sem exigir ação. Realiza todas as jornadas para usuários existentes.

#### FR-14: Abrir dados da versão anterior

O app carrega dados salvos pela versão anterior sem perder Tarefas, Clientes nem Tempo registrado.

**Consequências (testáveis):**
- Dados salvos antes desta versão carregam sem erro; todos os Clientes passam a ativos e não há Cobranças.
- Logo após o carregamento, o A cobrar de cada Cliente é igual à receita que a versão anterior mostrava para as Tarefas faturáveis daquele Cliente.
- Tarefas faturáveis sem Cliente e com tempo aparecem no alerta de FR-7.

#### FR-15: Persistência

Clientes, estado de arquivamento e Cobranças sobrevivem a recarregar a página e a fechar e reabrir o navegador.

**Consequências (testáveis):**
- Após criar, editar, arquivar Cliente, criar, receber ou desfazer Cobrança e recarregar a página, a Carteira mostra os mesmos valores de antes do recarregamento.

## 5. Requisitos não funcionais transversais

- **NFR-1 Sem backend:** todos os dados continuam só no navegador, pelo mecanismo de persistência existente do app. Nenhuma chamada de rede para dados do usuário. A escolha mantém o produto simples e privado: os valores financeiros do freelancer não saem da máquina dele.
- **NFR-2 Conservação de valor:** criar, receber, desfazer recebimento e desfazer Cobrança só movem valor entre A cobrar, Cobrado e Recebido, sem criar nem perder dinheiro. A soma dos três valores de um Cliente só muda quando muda o tempo não cobrado das suas Tarefas faturáveis (tempo novo, troca de Cliente, faturável ligado ou desligado, Tarefa apagada) ou a Taxa efetiva desse tempo não cobrado. Para toda Tarefa, Tempo cobrado nunca passa do Tempo registrado. Essas regras devem ser cobertas por testes automatizados.
- **NFR-3 Arredondamento:** `[ASSUMPTION]` o valor de cada Item de cobrança é arredondado a duas casas no momento da cobrança e guardado assim; totais somam os valores guardados, sem novo cálculo.
- **NFR-4 Idiomas:** todo texto novo existe em português e inglês, como o restante do app.
- **NFR-5 Plataforma:** navegador de desktop. Layout para celular não é exigido nesta versão.
- **NFR-6 Responsividade percebida:** `[ASSUMPTION]` a Carteira abre e atualiza sem atraso perceptível para o volume de um freelancer solo (dezenas de Clientes, centenas de Tarefas). Sem meta numérica definida.

## 6. Restrições e riscos

- **Dados presos ao navegador.** Com dinheiro no app, limpar o navegador ou trocar de computador apaga Cobranças e recebimentos sem volta. Exportar e importar ainda não foi decidido (ver §10, pergunta 1). Até a decisão, este é o maior risco do produto.
- **A cobrar abaixo da realidade com Timer ativo.** Mitigado pelo aviso de FR-6, não resolvido.
- **Sem sessões de tempo.** A unidade de cobrança é a Tarefa inteira; não dá para cobrar "só as horas de novembro" de uma Tarefa longa. Como a cobrança segue o calendário do cliente (fechamento, nota fiscal), o freelancer com Tarefas longas precisa contornar isso, por exemplo quebrando o trabalho em Tarefas por período. Resolvido só com a gravação de sessões de tempo, prevista para a segunda aposta.

## 7. Fora de escopo (explícito)

- Nota fiscal, fatura formal, PDF de cobrança e envio de e-mail.
- Multi-moeda.
- Integração bancária ou conciliação automática de pagamentos.
- Sincronização entre dispositivos e qualquer backend.
- Cobrança por unidade que não seja hora.
- Período, vencimento e "atrasado" (dependem de gravar sessões de tempo).
- Fechamento do mês e texto de cobrança para WhatsApp ou e-mail (segunda aposta).
- Previsão, risco e concentração de receita por cliente.
- Regras automáticas de cobrança por coluna, data ou ciclo do Cliente.

## 8. Escopo do MVP

### 8.1 Dentro

- Criar, editar, arquivar e desarquivar Clientes (FR-1 a FR-3).
- Carteira com A cobrar, Cobrado e Recebido por Cliente e no total, aviso de Timer ativo e alerta de Horas sem cliente (FR-4 a FR-7).
- Criar, receber, desfazer e consultar Cobranças com valor congelado; situação de cobrança na Tarefa (FR-8 a FR-13).
- Abrir dados antigos sem perda e persistir tudo (FR-14, FR-15).

### 8.2 Fora do MVP

- Recebimento parcial de Cobrança: a v1 trata pagamento como total (pergunta 3).
- Edição de Cobrança: corrige-se desfazendo e criando de novo.
- Apagar Cliente pela interface: arquivar cobre o caso.
- Exportar e importar dados: pendente de decisão. `[NOTE FOR PM]` Item com peso emocional e de risco alto: se a decisão for "requisito", entra antes dos épicos como nova funcionalidade.

## 9. Métricas de sucesso

Produto de exemplo, sem telemetria e sem metas numéricas no brief. As métricas abaixo são observáveis em teste de aceitação ou em uso; metas numéricas ficam em aberto (pergunta 7).

**Primárias**
- **SM-1 Carteira confiável:** em um cenário de teste com vários Clientes, Cobranças e mudanças de taxa, os três valores de cada Cliente batem com o cálculo manual. Valida FR-4, FR-5, FR-8, FR-9, FR-10, NFR-2.
- **SM-2 Nada sem dono:** nenhuma Tarefa faturável com tempo fica fora da Carteira e fora do alerta. Valida FR-7.

**Secundárias**
- **SM-3 Ciclo completo sem sair do app:** o freelancer cadastra um Cliente, registra horas, cria Cobrança e marca como recebida sem planilha paralela. Valida FR-1, FR-8, FR-10.
- **SM-4 Histórico preservado:** arquivar um Cliente e mudar sua taxa não altera nenhum valor Cobrado nem Recebido. Valida FR-3, FR-9.

**Contramétricas (não otimizar)**
- **SM-C1 Passos para cobrar:** não reduzir passos de cobrança a ponto de cobrar sem o freelancer ver o total (por exemplo, cobrar ao mover para Done). Contrabalança SM-3.
- **SM-C2 Valor A cobrar exibido:** não incluir tempo do Timer ativo ou de Tarefas sem Cliente para o A cobrar parecer maior ou "mais atual". Contrabalança SM-1.

## 10. Perguntas em aberto

1. **Exportar e importar é requisito da v1?** O brief deixou para decidir antes do PRD e não decidiu. Bloqueia o fechamento de escopo dos épicos.
2. **Qual símbolo de moeda?** A interface atual exibe `$`; o brief fala em R$. A v1 mantém moeda única; falta decidir qual.
3. **Recebimento parcial acontece com frequência?** Se sim, FR-10 precisa de valor recebido por Cobrança.
4. **Como o freelancer define "cobrado"?** A v1 assume marcação manual (brief, pergunta 1); validar com usuários.
5. **O ciclo de cobrança varia por Cliente?** A v1 ignora e deixa a escolha de Tarefas com o freelancer (brief, pergunta 2).
6. **O freelancer aceita registrar pagamento à mão?** Premissa central do produto, ainda não validada (brief, pergunta 3).
7. **Há meta numérica de sucesso?** Nenhuma foi definida; para o exemplo de aula, critérios observáveis podem bastar.
8. **Os Clientes de exemplo continuam para usuários novos?** O app nasce com dois Clientes de exemplo; com cadastro real, talvez devam sair ou vir arquivados.
9. **Lembrar de cobrar precisa de sinal ativo já na v1?** A Carteira é passiva. Sem datas de trabalho não há "A cobrar há 30 dias"; decidir se a v1 aceita isso ou se puxa a gravação de sessões de tempo para antes.

## 11. Índice de suposições

- §2.2: uso em um único navegador de um único computador.
- §4.1 FR-1: cor do Cliente atribuída automaticamente.
- §4.1 FR-1: nomes de Cliente repetidos permitidos.
- §4.1 FR-1: taxa zero válida, significa trabalho sem cobrança.
- §4.1 FR-2: nome do Cliente não é congelado nas Cobranças.
- §4.1 FR-3: filtro para esconder Clientes arquivados sem saldo.
- §4.2: A cobrar, Cobrado e Recebido são estados disjuntos.
- §4.2 FR-5: cabeçalho troca a receita única pelos três totais ou atalho para a Carteira.
- §4.2 FR-7: Tarefas não faturáveis sem Cliente não disparam o alerta.
- §4.3 FR-8: Cobrança pode ser criada para Cliente arquivado.
- §4.3 FR-9: Item de cobrança guarda o título da Tarefa do momento da cobrança.
- §4.3 FR-10: recebimento vale para a Cobrança inteira.
- §4.3 FR-10: desfazer recebimento existe para corrigir engano.
- §4.3 FR-11: Cobrança com status cobrada pode ser desfeita.
- §4.3 FR-13: valor do cartão exclui o tempo do Timer ativo.
- §5 NFR-3: arredondamento a duas casas por Item, no momento da cobrança.
- §5 NFR-6: volume esperado de dezenas de Clientes e centenas de Tarefas.
