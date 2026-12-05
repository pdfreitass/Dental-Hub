# Dental Hub

Sistema de gestão para clínicas odontológicas: agenda, pacientes, prontuário com odontograma, plano de tratamento, orçamento e financeiro, com foco em ser bonito e fácil de usar.

O primeiro MVP atende uma clínica piloto, só com atendimento particular e sem automações.

## Como o projeto é desenvolvido

O Dental Hub segue **SDD (Spec-Driven Development)**: nenhuma funcionalidade é implementada sem uma spec aprovada.

1. [`docs/constitution.md`](docs/constitution.md): as regras que valem para todo o projeto (arquitetura, Clean Code, SOLID, LGPD, usabilidade).
2. `specs/NNN-nome/spec.md`: o quê e por quê de cada funcionalidade, sem tecnologia.
3. `specs/NNN-nome/plan.md`: como implementar (modelo de dados, casos de uso, API, telas).
4. `specs/NNN-nome/tasks.md`: tarefas pequenas e ordenadas, cada uma com o seu teste.

## Specs

| # | Funcionalidade | Status |
|---|---|---|
| 001 | [Agenda](specs/001-agenda/spec.md) | Rascunho, aguardando aprovação |

## Stack

TypeScript de ponta a ponta: Next.js, Tailwind CSS e shadcn/ui no front-end; API em Node.js; PostgreSQL com Prisma. Detalhes em [Restrições técnicas](docs/constitution.md#restrições-técnicas).
