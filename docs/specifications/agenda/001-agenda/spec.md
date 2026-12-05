# SPEC-001 · Agenda

**Status:** rascunho, aguardando aprovação · **Criada em:** 05/12/2026 · **Módulo:** Agenda

Esta spec descreve **o quê** a agenda do Dental Hub precisa fazer e **por quê**. Ela não fala de tecnologia; o **como** fica no `plan.md`, escrito depois que esta spec for aprovada e as dúvidas da seção [Dúvidas em aberto](#dúvidas-em-aberto) forem respondidas.

---

## Contexto

Hoje a clínica piloto marca consultas pelo WhatsApp e anota os pacientes num caderno. A recepção precisa saber, num relance, quem vem hoje, em que estado está cada consulta e onde há horário livre. A agenda é o coração do MVP: se ela der mais trabalho do que o caderno, a equipe volta para o caderno.

**Objetivo:** a recepção marca, remarca e acompanha consultas mais depressa do que no caderno, sem erro de horário duplicado e sem perder o histórico.

**Regra de ouro ([princípio "A pessoa decide"](../../../visao.md#princípios-do-produto)):** o sistema nunca cancela nem remarca sozinho. Ele sugere; a pessoa decide, e fica registrado quem decidiu.

---

## Quem usa

| Perfil | O que faz na agenda |
|---|---|
| Recepção | Marca, remarca, cancela, muda estados, gerencia lista de espera e retornos |
| Dentista | Vê a própria agenda, marca "em atendimento" e "atendido", pede retorno |
| Dono | Tudo o que a recepção faz, mais configurar bloqueios da clínica |
| Financeiro | Só consulta a agenda |

---

## Histórias de usuário

As histórias estão em ordem de prioridade. Cada uma pode ser entregue e testada sozinha. **P1** é o mínimo para a agenda substituir o caderno.

### H1 · Ver a agenda do dia (P1)

Como recepcionista, quero abrir a agenda e ver de imediato as consultas de hoje, por dentista, com o estado de cada uma, para saber quem vem e o que fazer agora.

**Critérios de aceitação**

1. **Dado** que existem consultas hoje, **quando** a recepção abre a agenda, **então** vê o dia atual em colunas por dentista, com horário, nome do paciente, procedimento e estado de cada consulta.
2. **Dado** a agenda aberta, **quando** a recepção alterna para a visão por cadeira, **então** as colunas passam a ser as cadeiras, com as mesmas consultas.
3. **Dado** a agenda do dia, **quando** a recepção avança ou volta um dia, ou escolhe uma data no calendário, **então** a agenda mostra esse dia.
4. **Dado** um horário fora do expediente do dentista ou bloqueado, **então** ele aparece visualmente indisponível, com o motivo do bloqueio ao passar o mouse ou tocar.
5. **Dado** qualquer estado de consulta, **então** ele aparece com cor **e** nome **e** ícone, nunca só com cor.

### H2 · Marcar uma consulta (P1)

Como recepcionista, quero marcar uma consulta num horário livre em até 3 cliques, para atender o paciente ao telefone ou no balcão sem fazê-lo esperar.

**Critérios de aceitação**

1. **Dado** um horário livre na agenda, **quando** a recepção clica nele, **então** abre o formulário de nova consulta já preenchido com dentista, data, hora de início e duração padrão.
2. **Dado** o formulário aberto, **quando** a recepção digita parte do nome, CPF ou telefone, **então** a busca de pacientes mostra resultados enquanto ela digita.
3. **Dado** que o paciente não está cadastrado, **quando** a recepção escolhe "Cadastrar paciente", **então** pode cadastrá-lo ali mesmo só com nome e celular, sem sair da agenda, e completar o cadastro depois.
4. **Dado** um paciente e um procedimento escolhidos, **quando** a recepção confirma, **então** a consulta aparece na agenda no estado **Marcado**, e o total de cliques desde o horário livre até a confirmação é no máximo 3 para um paciente já cadastrado com o procedimento padrão.
5. **Dado** um procedimento com duração padrão, **quando** ele é escolhido, **então** a duração da consulta passa a ser a do procedimento, e a recepção pode ajustá-la.
6. **Dado** um horário que conflita com outra consulta do mesmo dentista, com a mesma cadeira ocupada, com um bloqueio ou com o fora do expediente, **quando** a recepção tenta confirmar, **então** o sistema não marca e explica o conflito em linguagem simples, sugerindo o próximo horário livre. A exceção é o encaixe (H6).
7. **Dado** um paciente que já tem consulta no mesmo horário com outro dentista, **quando** a recepção tenta marcar, **então** o sistema avisa e não deixa marcar.

### H3 · Mudar o estado de uma consulta (P1)

Como recepcionista, quero mudar o estado de uma consulta com um clique, para que toda a equipe saiba quem confirmou, quem chegou e quem faltou.

**Estados e transições permitidas**

| Estado | Significado | Pode ir para |
|---|---|---|
| Marcado | Consulta criada | Confirmado, Chegou, Faltou, Cancelado, Remarcado |
| Confirmado | Paciente confirmou que vem | Chegou, Faltou, Cancelado, Remarcado |
| Chegou | Paciente está na clínica | Em atendimento, Cancelado |
| Em atendimento | Paciente na cadeira | Atendido |
| Atendido | Consulta concluída | (final) |
| Faltou | Paciente não veio | (final) |
| Cancelado | Consulta não vai acontecer | (final) |
| Remarcado | Consulta movida para outro horário; aponta para a nova consulta | (final) |

**Critérios de aceitação**

1. **Dado** uma consulta, **quando** a recepção abre suas ações, **então** vê só os estados permitidos a partir do estado atual.
2. **Dado** uma mudança de estado, **quando** ela é feita, **então** aparece a opção "Desfazer" por alguns segundos, e desfazer volta ao estado anterior (a auditoria registra as duas ações).
3. **Dado** qualquer mudança de estado, **então** fica registrado no histórico da consulta quem mudou, de qual para qual estado e quando.
4. **Dado** uma consulta cancelada, **quando** a recepção cancela, **então** informa quem cancelou (paciente ou clínica) e, opcionalmente, o motivo. O horário volta a ficar livre.
5. **Dado** um dentista logado, **quando** ele abre a sua agenda, **então** pode mudar uma consulta para "Em atendimento" e "Atendido".
6. **Dado** um estado final, **então** ele não pode ser alterado, exceto pelo "Desfazer" logo após a ação. *(ver dúvida D4)*

### H4 · Remarcar uma consulta (P1)

Como recepcionista, quero remarcar uma consulta arrastando-a para outro horário ou escolhendo uma nova data, para atender pedidos de troca sem apagar e criar de novo.

**Critérios de aceitação**

1. **Dado** a agenda na visão dia ou semana, **quando** a recepção arrasta uma consulta para um horário livre, **então** a consulta é remarcada e aparece "Desfazer".
2. **Dado** uma consulta, **quando** a recepção escolhe "Remarcar" e uma nova data e hora, **então** o resultado é o mesmo do arrastar. Isso garante que a remarcação funcione sem mouse (teclado e tablet).
3. **Dado** uma remarcação, **então** a consulta original fica no estado **Remarcado**, ligada à nova consulta, e o histórico mostra de onde para onde foi, quem remarcou e quando.
4. **Dado** um destino com conflito, **então** valem as mesmas regras de H2, critério 6.
5. **Dado** uma remarcação para outro dentista, **então** o sistema permite, e o histórico registra a troca de dentista.

### H5 · Bloquear horários (P1)

Como dono da clínica, quero bloquear períodos da agenda de um dentista ou da clínica inteira (férias, feriados, licenças, cursos), para que ninguém marque consulta quando não há atendimento.

**Critérios de aceitação**

1. **Dado** o dono ou a recepção, **quando** cria um bloqueio, **então** informa o alcance (um dentista, uma cadeira ou a clínica toda), o período (data e hora de início e fim, ou dias inteiros) e o motivo.
2. **Dado** um período bloqueado, **então** não é possível marcar consulta nele, exceto como encaixe autorizado. *(ver dúvida D1)*
3. **Dado** um bloqueio criado sobre consultas já marcadas, **então** o sistema **não** cancela nem remarca nada: mostra a lista dessas consultas para a recepção resolver uma a uma.
4. **Dado** um bloqueio, **quando** é removido ou alterado, **então** o histórico registra quem fez e quando.

### H6 · Encaixar um paciente (P2)

Como recepcionista, quero encaixar um paciente num horário já ocupado ou no fim do período, para atender urgências sem desorganizar a agenda.

**Critérios de aceitação**

1. **Dado** um horário ocupado, **quando** a recepção escolhe "Encaixe", **então** pode marcar a consulta mesmo com conflito de horário do dentista, e a consulta fica identificada como **Encaixe** na agenda.
2. **Dado** um encaixe, **então** ele aparece lado a lado com a consulta que sobrepõe, sem esconder nenhuma das duas.
3. **Dado** um encaixe, **então** fica registrado quem autorizou.

### H7 · Encontrar o próximo horário livre (P2)

Como recepcionista, quero perguntar "quando há horário livre?" e receber as próximas opções, para responder ao paciente na hora.

**Critérios de aceitação**

1. **Dado** um procedimento (com sua duração) e, opcionalmente, um dentista, um período do dia (manhã ou tarde) e dias da semana, **quando** a recepção busca, **então** o sistema mostra os próximos horários livres em ordem de data, respeitando expediente, bloqueios, consultas e cadeiras.
2. **Dado** uma opção da lista, **quando** a recepção clica nela, **então** abre o formulário de nova consulta já preenchido (H2).

### H8 · Ver semana e mês (P2)

Como recepcionista ou dono, quero ver a semana e o mês, para planejar e ver a ocupação.

**Critérios de aceitação**

1. **Dado** a visão semana, **então** ela mostra os dias da semana de um dentista (ou de todos, filtrável), com as consultas e os bloqueios.
2. **Dado** a visão mês, **então** ela mostra, para cada dia, quantas consultas há e se o dia está bloqueado, e um clique no dia abre a visão dia.
3. **Dado** qualquer visão, **então** é possível filtrar por dentista, cadeira e estado.

### H9 · Lista de espera (P3)

Como recepcionista, quero guardar pacientes que querem um horário mais cedo, para chamá-los quando surgir uma vaga.

**Critérios de aceitação**

1. **Dado** um paciente, **quando** a recepção o coloca na lista de espera, **então** registra procedimento, dentista preferido (opcional), períodos de preferência e observação.
2. **Dado** um cancelamento ou falta que libera horário, **então** a agenda mostra, junto do horário livre, os pacientes da lista de espera compatíveis. O sistema só sugere; não avisa o paciente nem marca sozinho.
3. **Dado** um paciente da lista de espera marcado, **então** ele sai da lista, com registro de quando e por quem.

### H10 · Retornos a agendar (P3)

Como dentista, quero indicar que o paciente precisa voltar em determinado prazo, para que a recepção ligue e marque o retorno na hora certa.

**Critérios de aceitação**

1. **Dado** uma consulta atendida, **quando** o dentista ou a recepção indica um retorno, **então** registra o prazo (ex.: 7 dias, 6 meses) ou uma data, o motivo e o dentista.
2. **Dado** retornos com data próxima ou vencida, **então** a recepção vê uma lista "Retornos a agendar", ordenada pela data, com o telefone do paciente.
3. **Dado** um retorno da lista, **quando** a recepção marca a consulta a partir dele, **então** o retorno sai da lista como "agendado". A recepção também pode marcá-lo como "paciente não quis" ou "sem contato", com registro de quem fez.

### H11 · Abrir conversa no WhatsApp (P3)

Como recepcionista, quero abrir a conversa do paciente no WhatsApp com uma mensagem pronta sobre a consulta, para confirmar sem digitar tudo de novo.

**Critérios de aceitação**

1. **Dado** uma consulta de um paciente com celular, **quando** a recepção clica em "Abrir no WhatsApp", **então** abre o WhatsApp (web ou aplicativo) na conversa do paciente, com uma mensagem pronta contendo nome, data, hora e dentista. *(ver dúvida D6)*
2. **Dado** a mensagem aberta, **então** é a recepção quem decide enviar. O sistema não envia nada e não usa nenhuma integração com o WhatsApp.
3. **Dado** um paciente sem celular válido, **então** o botão aparece desativado, com a explicação.

---

## Requisitos funcionais

**Agendamento**

- **RF-001** Um agendamento tem: paciente, dentista, cadeira, procedimento (opcional), data, hora de início, duração, estado, observação (opcional) e a indicação de encaixe.
- **RF-002** A duração padrão vem do procedimento; se não houver procedimento, vem do dentista. A recepção pode ajustar.
- **RF-003** Um agendamento não pode terminar antes de começar nem atravessar a meia-noite.
- **RF-004** Fora do encaixe, o mesmo dentista não pode ter dois agendamentos ativos sobrepostos.
- **RF-005** Fora do encaixe, a mesma cadeira não pode ter dois agendamentos ativos sobrepostos.
- **RF-006** O mesmo paciente não pode ter dois agendamentos ativos sobrepostos.
- **RF-007** Estados "ativos" são Marcado, Confirmado, Chegou e Em atendimento. Agendamentos em estado final liberam o horário para novos agendamentos, mas continuam visíveis na agenda.
- **RF-008** Só as transições de estado da tabela de H3 são permitidas, e a regra fica no domínio, não na tela.
- **RF-009** Toda criação, mudança de estado, remarcação e cancelamento grava histórico: quem, quando, valor anterior e novo.
- **RF-010** Não existe exclusão de agendamento. Um agendamento marcado por engano é cancelado com o motivo "marcado por engano".
- **RF-011** Marcar consulta em data passada só é permitido para registrar um atendimento que já aconteceu, e fica identificado como registro retroativo. *(ver dúvida D4)*

**Expediente e bloqueios**

- **RF-012** A clínica tem um expediente semanal (dias e horários de funcionamento). Cada dentista tem o próprio expediente semanal, dentro do da clínica.
- **RF-013** Um bloqueio tem alcance (clínica, dentista ou cadeira), início, fim e motivo.
- **RF-014** Criar ou alterar bloqueio nunca altera agendamentos existentes; lista os afetados para a recepção decidir.

**Agenda (visualização)**

- **RF-015** Visões dia, semana e mês; colunas por dentista ou por cadeira; filtros por dentista, cadeira e estado.
- **RF-016** A grade usa intervalos de 15 minutos. *(ver dúvida D2)*
- **RF-017** Remarcação por arrastar e também por formulário (acessível pelo teclado).
- **RF-018** Busca do próximo horário livre por procedimento, dentista, período do dia e dias da semana.
- **RF-019** Uma mudança feita por um usuário aparece para os outros usuários da agenda sem que precisem recarregar a página, em até 10 segundos.

**Listas auxiliares**

- **RF-020** Lista de espera com paciente, procedimento, dentista preferido, períodos de preferência, observação e situação.
- **RF-021** Retornos com paciente, dentista, data prevista, motivo e situação (pendente, agendado, paciente não quis, sem contato).

**Acesso e auditoria**

- **RF-022** As permissões por perfil seguem a tabela [Quem usa](#quem-usa) e são verificadas no back-end.
- **RF-023** O dentista vê a agenda de todos os dentistas, mas só pode mudar o estado das próprias consultas. *(ver dúvida D3)*
- **RF-024** A agenda mostra do paciente só nome, telefone e etiquetas. Dados clínicos não aparecem na agenda.

---

## Entidades principais

| Entidade | O que representa |
|---|---|
| Agendamento | Uma consulta marcada: paciente, dentista, cadeira, procedimento, horário, duração, estado, encaixe |
| Histórico do agendamento | Cada mudança de um agendamento: quem, quando, o que mudou |
| Expediente | Dias e horários de atendimento da clínica e de cada dentista |
| Bloqueio | Período sem atendimento de uma clínica, dentista ou cadeira, com motivo |
| Item da lista de espera | Paciente à espera de um horário, com preferências |
| Retorno | Indicação de que o paciente deve voltar até uma data |

Entidades de outros módulos que a agenda **usa, mas não gerencia**: Paciente (spec de Pacientes), Dentista, Cadeira e Procedimento (spec de Cadastros), Usuário e Perfil (spec de Acesso).

---

## Casos de borda

- Duas recepcionistas tentam marcar o mesmo horário ao mesmo tempo: só uma consegue; a outra recebe a explicação e a sugestão do próximo horário livre.
- Arrastar uma consulta e soltar fora da grade ou num horário inválido: a consulta volta ao lugar, com uma mensagem curta.
- Dentista inativado com consultas futuras: o sistema não cancela nada e mostra as consultas para a recepção resolver.
- Consulta que começa dentro do expediente e termina depois do fim: não é permitida, exceto como encaixe.
- Paciente com cadastro rápido (só nome e celular): pode ser agendado normalmente; a ficha mostra que o cadastro está incompleto.
- Mudança de horário de verão ou fuso: todos os horários seguem o fuso da clínica (America/Sao_Paulo).
- Perda de conexão durante uma ação: a ação não fica pela metade, e o usuário vê que não foi concluída.

---

## Critérios de sucesso

Medidos no piloto, com a recepção da clínica:

- **CS-01** Uma recepcionista que nunca usou o sistema marca uma consulta sozinha, sem ajuda, na primeira tentativa.
- **CS-02** Marcar uma consulta para paciente já cadastrado leva menos de 30 segundos e no máximo 3 cliques a partir do horário livre.
- **CS-03** Encontrar o próximo horário livre para um procedimento leva menos de 10 segundos.
- **CS-04** Zero conflitos de horário não intencionais (fora de encaixe) durante o piloto.
- **CS-05** Para qualquer consulta, é possível responder "quem marcou, quem mudou e quando" a partir do histórico.
- **CS-06** Ao fim da primeira semana de uso assistido, a clínica deixa de usar o caderno para agendar.

---

## Premissas

Assumidas para escrever esta spec. Se alguma estiver errada, a spec muda antes do plano.

- A clínica atende só particular no MVP; a agenda não trata convênios.
- Os cadastros de dentistas, cadeiras, procedimentos (com duração padrão) e expediente são feitos numa spec própria de Cadastros, que precisa existir antes ou junto da implementação da agenda.
- Todo agendamento usa uma cadeira. Se a clínica tiver só uma cadeira por dentista, a cadeira pode ser preenchida automaticamente.
- O fuso horário é America/Sao_Paulo.
- A agenda é usada sobretudo no PC da recepção; tablet e celular precisam funcionar para consulta e mudança de estado, e remarcar no celular pode ser só pelo formulário.
- Não há agendamento online pelo paciente nem confirmação automática no MVP.

---

## Dúvidas em aberto

Precisam de resposta antes do plano. Cada uma tem uma proposta; se a proposta servir, basta confirmar.

| # | Dúvida | Proposta |
|---|---|---|
| **D1** | Encaixe pode ser feito num período **bloqueado** (férias, feriado) ou só em horário ocupado e no fim do expediente? | Só em horário ocupado e no fim do expediente. Bloqueio é bloqueio. |
| **D2** | Qual o intervalo da grade da agenda? A clínica usa horários de 15, 20 ou 30 minutos? | 15 minutos, com duração livre por procedimento. |
| **D3** | O dentista vê a agenda de todos ou só a própria? Pode marcar consultas ou só a recepção? | Vê a de todos, muda o estado só das próprias e não marca consultas. |
| **D4** | Depois do "Desfazer", quem pode corrigir um estado final errado (ex.: marcou "Faltou" e o paciente chegou)? | Recepção e dono podem corrigir até o fim do dia seguinte, com motivo obrigatório e registro no histórico. |
| **D5** | Feriados nacionais entram sozinhos na agenda ou a clínica cadastra cada um? | O sistema sugere os feriados nacionais do ano e a clínica confirma quais vale; municipais e pontos facultativos são cadastrados à mão. |
| **D6** | Qual o texto da mensagem pronta do WhatsApp? | "Olá, {primeiro nome}! Aqui é da {clínica}. Sua consulta com {dentista} está marcada para {dia da semana}, {data}, às {hora}. Podemos confirmar?" |

---

## Fora do escopo desta spec

- Agendamento online pelo paciente.
- Confirmação, lembrete ou qualquer envio automático por WhatsApp, SMS ou e-mail.
- Convênios e autorização de procedimentos.
- Várias unidades da mesma clínica.
- Tela "Início do dia" (terá spec própria e usará os dados desta).
- Relatórios de faltas e cancelamentos (spec de Relatórios).
- Cadastro completo de paciente (spec de Pacientes).
