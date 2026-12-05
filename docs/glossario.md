# Glossário

**Status:** Em revisão · **Última atualização:** 05/12/2026

Termos oficiais do Dental Hub. Os mesmos nomes valem na documentação, nas regras de negócio, no código do domínio e na interface. Termos parecidos **não** são sinônimos: cada um representa uma coisa diferente, salvo quando o glossário disser o contrário.

**Como usar**

- No código do domínio, use o termo em português, sem acento, em PascalCase para tipos (`Agendamento`, `PlanoDeTratamento`) e camelCase para atributos (`dataHoraInicio`).
- Um termo novo entra aqui no mesmo pull request da spec que o introduz.
- **Situação:** *Definido* = vem de documento aprovado ou de spec e não tem conflito; *Proposta* = definição sugerida, aguardando confirmação do responsável pelo produto.

---

## Clínica e acesso

| Termo | Definição | Não confundir com | Situação |
|---|---|---|---|
| Clínica | A organização que usa o sistema. No MVP há uma só, mas todo dado pertence a uma clínica ([ADR-006](ADR.md#adr-006--identificador-da-clínica-em-todos-os-dados)) | Unidade (filial; fora do MVP) | Definido |
| Usuário | Pessoa com login no sistema | Paciente, Profissional | Definido |
| Perfil | Conjunto de permissões atribuído a um usuário (ex.: recepção) | Profissional | Definido; lista de perfis em [modelo-de-permissoes.md](security/modelo-de-permissoes.md) |
| Registro de auditoria | Registro imutável de quem fez o quê, quando, sobre qual dado | Histórico | Definido |
| Histórico | Sequência de mudanças de um dado (ex.: estados de um agendamento), visível para a equipe | Registro de auditoria | Definido |

## Pessoas

| Termo | Definição | Não confundir com | Situação |
|---|---|---|---|
| Paciente | Pessoa atendida pela clínica, com cadastro próprio | Usuário, Responsável | Definido |
| Cadastro rápido | Cadastro de paciente só com nome e celular, feito na agenda, para completar depois | — | Definido (spec 001) |
| Responsável | Pessoa que responde por um paciente menor ou incapaz. Tem contatos próprios, separados dos do paciente | Paciente | Definido |
| Profissional | Pessoa que presta atendimento ou serviço na clínica. Gênero que inclui o dentista e outros profissionais (ex.: auxiliar, técnico) | Usuário, Perfil | **Proposta** |
| Dentista | Profissional de odontologia que atende pacientes, tem agenda própria e registra prontuário | Profissional (termo mais amplo) | Definido |

## Agenda

| Termo | Definição | Não confundir com | Situação |
|---|---|---|---|
| Agendamento | Reserva de um horário na agenda para um paciente, com dentista, cadeira, horário, duração e estado. É a entidade da agenda | Consulta | **Proposta** |
| Consulta | O atendimento do paciente que o agendamento prevê. Na interface, "Marcar consulta" cria um agendamento | Agendamento | **Proposta** |
| Estado do agendamento | Marcado, Confirmado, Chegou, Em atendimento, Atendido, Faltou, Cancelado ou Remarcado. Transições na [spec 001](specifications/agenda/001-agenda/spec.md#h3--mudar-o-estado-de-uma-consulta-p1) | — | Definido (spec 001, rascunho) |
| Estado ativo | Marcado, Confirmado, Chegou ou Em atendimento. Só agendamentos ativos ocupam o horário | Estado final | Definido (spec 001, rascunho) |
| Encaixe | Agendamento feito, com autorização, num horário já ocupado ou no fim do expediente, identificado como tal | Agendamento comum | Definido (spec 001, rascunho) |
| Remarcação | Mudança de um agendamento para outro horário. O original fica no estado Remarcado, ligado ao novo | Cancelamento | Definido (spec 001, rascunho) |
| Cadeira | Posto de atendimento (cadeira odontológica) que um agendamento ocupa | Consultório (sala) | Definido |
| Expediente | Dias e horários de atendimento da clínica e de cada dentista | Bloqueio | Definido |
| Bloqueio | Período sem atendimento de uma clínica, dentista ou cadeira, com motivo | Expediente | Definido |
| Lista de espera | Pacientes que querem um horário mais cedo, com preferências | Retorno | Definido (spec 001, rascunho) |
| Retorno | Indicação de que o paciente deve voltar até uma data, para a recepção agendar | Agendamento | Definido (spec 001, rascunho) |

## Clínico

| Termo | Definição | Não confundir com | Situação |
|---|---|---|---|
| Procedimento | Ato odontológico do catálogo da clínica (ex.: restauração), com duração padrão e preço | Tratamento | Definido |
| Tabela de preços | Preço de cada procedimento na clínica | Orçamento | Definido |
| Prontuário | Conjunto dos registros clínicos de um paciente. Só acrescenta; nunca apaga nem altera | Ficha do paciente (tela com dados cadastrais e linha do tempo) | Definido |
| Anamnese | Questionário de saúde do paciente. No MVP, formulário fixo | Evolução clínica | Definido |
| Odontograma | Representação dos dentes (permanentes e decíduos) e faces, com estado inicial e procedimentos planejados e realizados | Periodontograma (fora do MVP) | Definido |
| Face do dente | Vestibular (V), Lingual/Palatina (L/P), Mesial (M), Distal (D), Oclusal/Incisal (O/I) | — | Definido |
| Evolução clínica | Registro datado do que foi feito numa consulta. Correção é um novo registro que referencia o anterior | Anamnese | Definido |
| Plano de tratamento | Conjunto de procedimentos planejados para um paciente, a partir do odontograma | Orçamento, Tratamento | Definido |
| Tratamento | Execução do plano de tratamento ao longo das consultas | Plano de tratamento, Procedimento | **Proposta** |

## Financeiro

| Termo | Definição | Não confundir com | Situação |
|---|---|---|---|
| Orçamento | Proposta de valores do plano de tratamento, com tabela de preços, desconto e parcelamento. Pode ser aprovado parcialmente | Plano de tratamento | Definido |
| Conta a receber | Valor que o paciente deve à clínica, gerado a partir do orçamento aprovado | Recebimento | Definido |
| Recebimento | Entrada de dinheiro registrada (Pix, cartão ou dinheiro) que quita total ou parcialmente uma conta a receber | Conta a receber | Definido |
| Conta a pagar | Despesa da clínica a pagar | — | Definido |
| Caixa do dia | Resumo das entradas e saídas do dia | — | Definido |
| Atendimento particular | Atendimento pago pelo próprio paciente. Único tipo no MVP | Convênio odontológico | Definido |
| Convênio odontológico | Plano odontológico que paga ou autoriza procedimentos do paciente. **Fora do MVP** | Atendimento particular | Definido |

## Pendências

- [ ] Confirmar a distinção entre **Agendamento** e **Consulta** (a spec 001 usa os dois como sinônimos no texto).
- [ ] Confirmar o termo **Profissional** como gênero e quais outros profissionais existem na clínica piloto.
- [ ] Confirmar a definição de **Tratamento**.
