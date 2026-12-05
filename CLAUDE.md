# Dental Hub · Instruções para o Claude

Guia de consulta rápida. As regras completas estão em [`docs/`](docs/README.md); em caso de dúvida, o documento em `docs/` vence este arquivo.

## O produto

Plataforma web de gestão para clínicas odontológicas. O MVP atende **uma clínica piloto**, só com **atendimento particular**, e prioriza **agenda e pacientes**; prontuário, orçamento, financeiro e relatórios entram no essencial. **Sem automações** nem mensagens automáticas. Detalhes: [visao.md](docs/visao.md).

## Estado atual

- **Não há código ainda.** Não há `src/`, `package.json`, banco nem testes.
- Stack **decidida, não implementada**: TypeScript estrito, Next.js + Tailwind CSS + shadcn/ui + Lucide, API em Node.js, PostgreSQL + Prisma, Vitest + Playwright, arquivos em S3 no Brasil ([ADR.md](docs/ADR.md)).
- **Em aberto** (ADRs com status Proposta): framework da API, autenticação, hospedagem, organização do repositório. Não escolha nenhum sem propor e registrar a ADR.
- Specs: [índice](docs/specifications/README.md#índice-de-especificações). SPEC-001 (Agenda) está em rascunho, com 6 dúvidas abertas.

## Antes de qualquer implementação

1. Leia a spec **aprovada** da funcionalidade. Sem spec aprovada, não implemente: proponha ou atualize a spec.
2. Consulte [arquitetura.md](docs/architecture/arquitetura.md), os [padrões](docs/standards/) e as regras de [segurança](docs/security/seguranca-e-lgpd.md).
3. Analise o código existente do módulo e siga os padrões já estabelecidos.
4. Se houver decisão relevante (arquitetura, dependência, mudança estrutural), explique o problema e proponha a solução **antes** de mudar. Registre a decisão no [ADR](docs/ADR.md).
5. Implemente, rode os testes e atualize a documentação no mesmo pull request.

## Metodologia (SDD)

Spec (o quê e por quê) → esclarecimento → aprovação → `plan.md` (como) → `tasks.md` → implementação → validação pela [Definição de pronto](docs/specifications/README.md#definição-de-pronto).

- Specs em `docs/specifications/<módulo>/NNN-nome/spec.md`, a partir do [\_template.md](docs/specifications/_template.md).
- Dúvida de requisito vira `[PRECISA ESCLARECER]` na spec. **Nunca invente** requisitos, dados, datas, integrações ou permissões.
- Mudança de comportamento começa pela spec, nunca pelo código.
- Rastreabilidade: cite `SPEC-NNN` e os requisitos em tarefas, testes e pull requests.

## Arquitetura

Quatro camadas por módulo, dependências apontando para dentro: **domínio** (regras, sem dependências externas) ← **aplicação** (um caso de uso por ação, portas) ← **infraestrutura** e **apresentação**.

- Regra de negócio nunca em telas ou rotas.
- Um módulo não lê as tabelas de outro.
- Toda tabela tem o identificador da clínica, e toda consulta filtra por ele.

## Código

- Clean Code, SOLID, DRY e KISS: [padroes-de-codigo.md](docs/standards/padroes-de-codigo.md).
- Nomes do domínio em português, iguais ao [glossário](docs/glossario.md) (`Paciente`, `Agendamento`, `MarcarConsulta`).
- TypeScript estrito; `any` só com justificativa.
- Erros de regra com tipo próprio e mensagem que diz o que fazer; nada de `catch` vazio.
- Dependência nova só com justificativa no `plan.md`; de impacto amplo, com ADR.

## Testes

- Cada critério de aceitação tem pelo menos um teste; regras de domínio e casos de uso têm teste de unidade sem banco, rede ou tela.
- Nunca aprove com teste falhando nem desligue teste para passar.
- **Só dados fictícios.** Dados reais de pacientes nunca entram em testes, seeds, capturas ou demonstrações.
- Detalhes: [padroes-de-testes.md](docs/standards/padroes-de-testes.md).

## Segurança e LGPD

- Permissões verificadas **no back-end**, sempre ([modelo-de-permissoes.md](docs/security/modelo-de-permissoes.md), ainda em proposta).
- Operações importantes geram auditoria (quem, o quê, quando).
- Logs nunca contêm CPF, telefone, conteúdo clínico, senhas ou tokens.
- Prontuário nunca apaga nem altera: correções são novos registros.
- O sistema nunca cancela, remarca, cobra ou envia mensagens sozinho.
- Detalhes: [seguranca-e-lgpd.md](docs/security/seguranca-e-lgpd.md).

## Interface

A regra que decide: uma recepcionista nova marca uma consulta sozinha no primeiro dia. Estados com cor **e** nome, "Desfazer" em vez de confirmação, tudo pelo teclado, WCAG 2.1 AA. Detalhes: [design-system.md](docs/standards/design-system.md).

## Documentação

- Mapa e regras de atualização: [docs/README.md](docs/README.md). Um assunto, um documento; os demais apontam para ele.
- Ao concluir algo: atualize a spec, o [Roadmap](docs/Roadmap.md), o [ADR](docs/ADR.md) se houve decisão, e as [lições aprendidas](docs/licoes_aprendidas.md) se houve aprendizado.
- Toda a documentação, os nomes do domínio e as mensagens da interface em português do Brasil.
