# Roadmap

**Status:** Em revisão · **Última atualização:** 05/12/2026

Ordem de evolução do Dental Hub e o estado real de cada item. Não há datas de calendário: a duração das fases é uma **estimativa** do doc do MVP (cerca de 13 semanas com uma pessoa em tempo integral e o Claude) e será revista conforme o progresso real.

**Legenda de status:** Não iniciado · Em especificação · Spec aprovada · Em desenvolvimento · Concluído

Atualize este arquivo no mesmo pull request que muda o status de um item.

---

## Fases do MVP

Cada fase começa pelas specs das suas funcionalidades e só fecha quando os critérios de aceitação passam. Os **portões** são condições para seguir para a fase seguinte.

| Fase | Conteúdo | Estimativa | Status |
|---|---|---|---|
| 1. Specs e protótipo | Documentação base, specs da agenda e dos pacientes, protótipo das telas principais testado com 2 ou 3 pessoas da clínica piloto | Semanas 1 e 2 | Em andamento |
| 2. Base, agenda e pacientes | Login, clínica e perfis, cadastros, ficha e busca de pacientes; agenda completa | Semanas 3 a 7 | Não iniciado |
| **Portão 1** | A recepção da clínica piloto marca consultas sozinha, sem ajuda | — | — |
| 3. Prontuário e orçamento | Odontograma, evolução clínica, receita e atestado; plano de tratamento e orçamento a partir do odontograma | Semanas 8 a 10 | Não iniciado |
| 4. Financeiro e relatórios | A receber, recebimentos, caixa do dia, contas a pagar; relatórios de agenda, faltas, orçamentos e recebimentos | Semanas 11 e 12 | Não iniciado |
| **Portão 2** | A clínica aprovou o sistema com dados fictícios | — | — |
| 5. Piloto | Passar agenda e pacientes do caderno para o sistema; uso real assistido; correções | Semana 13 em diante | Não iniciado |

## Itens do MVP

Prioridade: **P1** = indispensável para a fase; **P2** = importante; **P3** = desejável no MVP.

| Item | Fase | Prioridade | Depende de | Status |
|---|---|---|---|---|
| Documentação base e padrões | 1 | P1 | — | Em revisão (PR #1) |
| [Spec 001 · Agenda](specifications/agenda/001-agenda/spec.md) | 1 | P1 | Specs de Cadastros, Pacientes e Acesso | Em especificação (6 dúvidas abertas) |
| Spec · Pacientes | 1 | P1 | — | Não iniciado |
| Spec · Cadastros (dentistas, cadeiras, procedimentos, expediente) | 1 | P1 | Decisão sobre o módulo ([specifications/README.md](specifications/README.md#módulos)) | Não iniciado |
| Spec · Acesso (login, perfis, auditoria) | 1 | P1 | Perfis definitivos ([modelo-de-permissoes.md](security/modelo-de-permissoes.md)) | Não iniciado |
| Protótipo das telas Início, Agenda, Ficha e Odontograma | 1 | P1 | Identidade visual ([design-system.md](standards/design-system.md#pendências)) | Não iniciado |
| ADRs pendentes: framework da API, autenticação, hospedagem, organização do repositório | 2 | P1 | Plano da spec 001 | Não iniciado |
| Implementação: base (login, clínica, perfis, auditoria) | 2 | P1 | Spec de Acesso aprovada; ADR-008 a ADR-011 | Não iniciado |
| Implementação: cadastros e pacientes | 2 | P1 | Specs aprovadas | Não iniciado |
| Implementação: agenda (H1 a H5) | 2 | P1 | Spec 001 aprovada; cadastros e pacientes | Não iniciado |
| Implementação: agenda (H6 a H8) | 2 | P2 | H1 a H5 | Não iniciado |
| Implementação: agenda (H9 a H11) | 2 | P3 | H1 a H5 | Não iniciado |
| Tela Início do dia | 2 | P1 | Agenda | Não iniciado |
| Spec e implementação: prontuário e odontograma | 3 | P1 | Pacientes | Não iniciado |
| Spec e implementação: plano de tratamento e orçamento | 3 | P1 | Odontograma; tabela de preços | Não iniciado |
| Spec e implementação: financeiro | 4 | P1 | Orçamento | Não iniciado |
| Spec e implementação: relatórios | 4 | P2 | Agenda, orçamento, financeiro | Não iniciado |
| Revisão de segurança por desenvolvedor (login, permissões, dados de pacientes) | Antes da fase 5 | P1 | Base implementada | Não iniciado |

## Depois do MVP

Ideias registradas, sem spec nem compromisso. Entram no MVP só com spec aprovada e mudança em [visao.md](visao.md#escopo-do-mvp).

| Ideia | Origem |
|---|---|
| Automações de WhatsApp (confirmação e lembretes) — primeira fase depois do MVP | Doc do MVP |
| Agendamento online pelo paciente | Doc do MVP |
| Convênios e faturamento TISS | Doc do MVP |
| Anamnese configurável; assinatura do paciente no tablet | Doc do MVP |
| Periodontograma; assinatura digital ICP-Brasil (NGS2); odontograma 3D | Doc do MVP |
| Várias propostas de orçamento; aceite por link | Doc do MVP |
| Conciliação bancária; repasse e comissão; NFS-e; cobrança automática | Doc do MVP |
| Painéis personalizados; exportação para contabilidade | Doc do MVP |
| Várias unidades; SSO; uso por outras clínicas | Doc do MVP |
| Aplicativo do paciente; estoque; laboratório de prótese | Doc do MVP |
