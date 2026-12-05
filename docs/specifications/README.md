# Especificações (SDD)

**Status:** Em revisão · **Última atualização:** 05/12/2026

Esta pasta é o núcleo do desenvolvimento do Dental Hub. Toda funcionalidade relevante tem uma especificação aprovada **antes** de ser implementada ([ADR-001](../ADR.md#adr-001--sdd-como-metodologia-de-desenvolvimento)). A spec diz **o quê** e **por quê**; o plano diz **como**; as tarefas dividem o plano; os testes provam a spec.

---

## Índice de especificações

| ID | Funcionalidade | Módulo | Status |
|---|---|---|---|
| [SPEC-001](agenda/001-agenda/spec.md) | Agenda | Agenda | Rascunho · 6 dúvidas abertas |

Atualize esta tabela no mesmo pull request que cria uma spec ou muda o seu status.

## O fluxo SDD

1. **Especificar** (`spec.md`, a partir do [\_template.md](_template.md)): objetivo, atores, requisitos, regras, fluxos, critérios de aceitação e dúvidas. Sem tecnologia.
2. **Esclarecer:** cada dúvida marcada como `[PRECISA ESCLARECER]` é respondida pelo responsável pelo produto e a resposta fica registrada na própria spec.
3. **Aprovar:** o responsável pelo produto aprova a spec (ver [Aprovação](#como-aprovar-requisitos)).
4. **Planejar** (`plan.md`, opcional): modelo de dados, casos de uso, contratos da API, telas, decisões técnicas e a verificação contra os padrões.
5. **Dividir em tarefas** (`tasks.md`, opcional): lista pequena e ordenada, cada tarefa com o requisito que atende e o teste que a comprova.
6. **Implementar:** tarefa a tarefa, em branch própria, com pull request que cita a spec.
7. **Validar:** o pull request só é aprovado se cumprir a [Definição de pronto](#definição-de-pronto).

Nenhuma etapa pula a anterior. Ninguém, pessoa ou IA, inventa requisitos, dados ou integrações: o que não está definido vira `[PRECISA ESCLARECER]`.

## Como criar uma especificação

1. Confirme que a funcionalidade está no escopo do MVP ([visao.md](../visao.md#escopo-do-mvp)) ou no [Roadmap](../Roadmap.md). Se não estiver, a mudança de escopo vem primeiro.
2. Escolha o módulo (ver [Módulos](#módulos)) e o próximo número livre na tabela de índice. A numeração é **global**, não por módulo.
3. Crie a pasta `docs/specifications/<módulo>/NNN-nome-curto/` e copie o [\_template.md](_template.md) para `spec.md`.
4. Preencha a spec com status **Rascunho**. Use os termos do [glossário](../glossario.md); um termo novo entra no glossário no mesmo pull request.
5. Abra um pull request só com a spec e marque o status como **Em revisão**.

### Arquivos de uma especificação

| Arquivo | Obrigatório | Quando criar | Conteúdo |
|---|---|---|---|
| `spec.md` | Sim | Sempre | O quê e por quê |
| `plan.md` | Não | Quando a implementação envolve decisões técnicas, mais de uma camada ou mais de um módulo | Como implementar, com verificação contra arquitetura, padrões e segurança |
| `tasks.md` | Não | Quando a implementação tem mais de algumas tarefas | Tarefas ordenadas, cada uma com requisito e teste |
| `data-model.md` | Não | Quando a spec cria ou muda várias entidades | Entidades, atributos e restrições desta funcionalidade; o consolidado fica em [modelo-de-dados.md](../architecture/modelo-de-dados.md) |

Não crie um arquivo opcional vazio "para preencher depois".

## Módulos

| Pasta | Módulo | Abrange |
|---|---|---|
| [pacientes/](pacientes/README.md) | Pacientes | Cadastro, responsável, anamnese, anexos, linha do tempo, busca |
| [agenda/](agenda/README.md) | Agenda | Agendamentos, estados, bloqueios, encaixe, lista de espera, retornos |
| [profissionais/](profissionais/README.md) | Profissionais | Dentistas e outros profissionais, expediente |
| [prontuario/](prontuario/README.md) | Prontuário | Odontograma, evolução clínica, receituário, atestado, plano de tratamento |
| [financeiro/](financeiro/README.md) | Financeiro | Orçamento, contas a receber, recebimentos, caixa, contas a pagar |

**Proposta, aguardando confirmação:** a spec 001 depende de specs de **Cadastros** (cadeiras, procedimentos, tabela de preços) e de **Acesso** (login, perfis, auditoria), e o MVP inclui **Relatórios** e a tela **Início do dia**. Esses assuntos não têm módulo ainda. A proposta é criar `cadastros/`, `acesso/` e `relatorios/` quando a primeira spec de cada um for escrita, e tratar o Início do dia como spec do módulo `agenda/`. Uma pasta de módulo só é criada junto com a sua primeira spec ou com o README do escopo aprovado.

## Como aprovar requisitos

- Quem aprova: o **responsável pelo produto**.
- Uma spec só pode ser aprovada quando não tem nenhum `[PRECISA ESCLARECER]` sem resposta e todos os critérios de aceitação são verificáveis.
- A aprovação é registrada na própria spec: status **Aprovada**, data e quem aprovou, no cabeçalho e no histórico de alterações.
- Requisitos que dependem de validação com a clínica piloto (ex.: telas) ficam marcados até a validação.

### Status de uma especificação

| Status | Significado | Pode implementar? |
|---|---|---|
| Rascunho | Em escrita ou com dúvidas abertas | Não |
| Em revisão | Completa, aguardando aprovação | Não |
| Aprovada | Requisitos validados | Sim |
| Em implementação | Tarefas em andamento | Sim |
| Implementada | Entregue e validada pela Definição de pronto | — |
| Obsoleta | Substituída; aponta para a substituta | Não |

## Como atualizar uma especificação

- Uma mudança de comportamento começa pela spec, nunca pelo código.
- Em spec **Aprovada** ou posterior, toda mudança é registrada no histórico de alterações da spec, com data, o que mudou e por quê, e volta a precisar de aprovação.
- Requisitos não são renumerados: um requisito removido fica marcado como **Removido** com o motivo, para não quebrar a rastreabilidade.
- Se a mudança afeta outro módulo, a spec do outro módulo é atualizada no mesmo pull request.

## Rastreabilidade

Cada requisito tem um identificador estável e aparece em toda a cadeia:

| Elemento | Identificador | Exemplo |
|---|---|---|
| Especificação | `SPEC-NNN` | `SPEC-001` |
| Requisito funcional | `RF-NNN` | `SPEC-001/RF-004` |
| Requisito não funcional | `RNF-NNN` | `SPEC-001/RNF-002` |
| Regra de negócio | `RN-NNN` | `SPEC-001/RN-003` |
| Critério de aceitação | `CA-NNN` | `SPEC-001/CA-012` |
| Tarefa | `T-NNN` em `tasks.md` | `T-007 → RF-004, CA-012` |
| Teste | Identificador no nome ou na descrição do teste | `CA-012: impede dois agendamentos sobrepostos do mesmo dentista` |
| Pull request | Spec e requisitos no título ou na descrição | `feat(agenda): bloqueios [SPEC-001 RF-013, RF-014]` |

A seção "Rastreabilidade" de cada spec liga cada critério de aceitação aos seus testes quando a implementação acontece. Convenções de nomes dos testes em [padroes-de-testes.md](../standards/padroes-de-testes.md#nomenclatura).

> A spec 001 foi escrita antes deste padrão: usa histórias H1 a H11 com critérios numerados (ex.: `H2.6`) e requisitos `RF-001` a `RF-024`. Ela será ajustada ao [\_template.md](_template.md) durante o esclarecimento das dúvidas, sem mudar requisitos. Até lá, use `SPEC-001/H2.6` como identificador dos critérios.

## Definição de pronto

Uma funcionalidade só está pronta quando:

- [ ] Todos os critérios de aceitação da spec têm teste automatizado e os testes passam.
- [ ] Lint, formatação e verificação de tipos passam.
- [ ] As permissões são verificadas no back-end e cobertas por teste.
- [ ] Operações importantes geram registro de auditoria.
- [ ] Nenhum dado sensível aparece em logs.
- [ ] As telas foram conferidas contra o [design system](../standards/design-system.md) (teclado, contraste, estados com nome, desfazer).
- [ ] A spec, o [Roadmap](../Roadmap.md) e os demais documentos afetados refletem o que foi entregue.
