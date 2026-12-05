# Modelo de dados

**Status:** Conceitual · **Última atualização:** 05/12/2026 · **Banco de dados:** não implementado

Ainda não existe banco de dados, esquema Prisma nem migração. Este documento registra o **modelo conceitual** que as especificações já definem, para orientar o plano da primeira funcionalidade. Nomes de tabelas, colunas e tipos serão definidos no `plan.md` (ou `data-model.md`) de cada spec e consolidados aqui quando forem implementados.

Regra de manutenção: quando uma migração for criada, este documento é atualizado no mesmo pull request. Ele nunca descreve como implementado algo que não está no banco.

---

## Regras gerais

| Regra | Origem |
|---|---|
| Toda entidade com dados da clínica tem o identificador da clínica, e toda consulta filtra por ele | [ADR-006](../ADR.md#adr-006--identificador-da-clínica-em-todos-os-dados) |
| Dados operacionais não são apagados: são cancelados ou inativados (exclusão lógica), salvo exigência da LGPD | [seguranca-e-lgpd.md](../security/seguranca-e-lgpd.md#auditoria-e-histórico) |
| Registros do prontuário nunca são alterados nem apagados; correções são novos registros que referenciam o anterior | [seguranca-e-lgpd.md](../security/seguranca-e-lgpd.md#prontuário) |
| Mudanças de estado relevantes (agendamento, orçamento, pagamento) guardam histórico: quem, quando, valor anterior e novo | [seguranca-e-lgpd.md](../security/seguranca-e-lgpd.md#auditoria-e-histórico) |
| Registros de auditoria não são alterados nem apagados pela aplicação | [seguranca-e-lgpd.md](../security/seguranca-e-lgpd.md#auditoria-e-histórico) |
| Horários seguem o fuso da clínica (America/Sao_Paulo) | [SPEC-001](../specifications/agenda/001-agenda/spec.md#premissas) |

## Entidades da agenda (SPEC-001, rascunho)

| Entidade | Atributos previstos | Relacionamentos |
|---|---|---|
| Agendamento | paciente, dentista, cadeira, procedimento (opcional), data, hora de início, duração, estado, observação (opcional), indicação de encaixe, indicação de registro retroativo, quem autorizou o encaixe | Pertence a Paciente, Dentista, Cadeira; Procedimento opcional; um agendamento Remarcado aponta para o novo agendamento |
| Histórico do agendamento | agendamento, quem, quando, valor anterior, valor novo, motivo (cancelamento) | Pertence a Agendamento |
| Expediente | dono (clínica ou dentista), dias da semana, horários | Pertence à Clínica ou a um Dentista |
| Bloqueio | alcance (clínica, dentista ou cadeira), início, fim, motivo | Pertence à Clínica, Dentista ou Cadeira |
| Item da lista de espera | paciente, procedimento, dentista preferido (opcional), períodos de preferência, observação, situação | Pertence a Paciente |
| Retorno | paciente, dentista, data prevista, motivo, situação (pendente, agendado, paciente não quis, sem contato) | Pertence a Paciente e Dentista |

### Restrições de integridade (SPEC-001)

| Restrição | Requisito |
|---|---|
| Um agendamento não termina antes de começar nem atravessa a meia-noite | RF-003 |
| Fora do encaixe, o mesmo dentista não tem dois agendamentos ativos sobrepostos | RF-004 |
| Fora do encaixe, a mesma cadeira não tem dois agendamentos ativos sobrepostos | RF-005 |
| O mesmo paciente não tem dois agendamentos ativos sobrepostos | RF-006 |
| Só as transições de estado permitidas são aceitas | RF-008 |
| Agendamento não é excluído; é cancelado com motivo | RF-010 |
| O expediente do dentista fica dentro do expediente da clínica | RF-012 |
| Duas marcações simultâneas no mesmo horário: só uma é gravada | Casos de borda |

## Entidades de outros módulos (sem spec)

Citadas pela SPEC-001 ou pelo escopo do MVP, mas ainda sem especificação. Atributos só quando já definidos.

| Entidade | O que se sabe | Spec que vai definir |
|---|---|---|
| Clínica | Expediente semanal; dados da clínica e logotipo | Acesso / Cadastros (pendente) |
| Usuário, Perfil | Perfis por clínica | Acesso (pendente) |
| Paciente | Nome, CPF, contatos, celular, etiquetas, observações; cadastro rápido só com nome e celular | Pacientes |
| Responsável | Contatos próprios, separados do paciente | Pacientes |
| Dentista | Expediente, duração padrão, situação (ativo ou inativo) | Profissionais |
| Cadeira | Usada por todo agendamento | Cadastros (pendente) |
| Procedimento | Duração padrão; preço na tabela de preços | Cadastros (pendente) |
| Registro de auditoria | Quem, o quê, quando, sobre qual dado | Acesso (pendente) |
| Odontograma, Evolução clínica, Anamnese, Anexo | Ver [glossário](../glossario.md#clínico) | Prontuário, Pacientes |
| Plano de tratamento, Orçamento, Conta a receber, Recebimento, Conta a pagar | Ver [glossário](../glossario.md#financeiro) | Prontuário, Financeiro |

## Pendências

- [ ] Esquema físico (tabelas, tipos, índices) no plano da SPEC-001.
- [ ] Mecanismo para garantir a restrição de concorrência (duas marcações simultâneas).
