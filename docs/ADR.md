# Registro de decisões de arquitetura (ADR)

**Última atualização:** 05/12/2026

Decisões técnicas relevantes do Dental Hub: o que foi decidido, por quê e o que muda. Escolhas pequenas de implementação (nome de uma função, uma biblioteca de ícones trocada por outra equivalente) não entram aqui.

## Como registrar

- Uma nova decisão recebe o próximo número (`ADR-NNN`) e começa como **Proposta**.
- Só passa a **Aceita** com aprovação do responsável pelo produto, registrada com a data.
- Uma decisão aceita não é editada para mudar de ideia: escreva uma nova ADR e marque a antiga como **Substituída por ADR-NNN**.
- Uma dependência nova (biblioteca ou serviço) de impacto amplo pede ADR; uma dependência pontual pede justificativa no `plan.md` da spec ([padroes-de-codigo.md](standards/padroes-de-codigo.md#dependências)).
- Quando não houver registro das alternativas avaliadas, escreva isso; não as invente depois.

**Status possíveis:** Proposta · Aceita · Rejeitada · Substituída

## Índice

| ID | Título | Status | Data |
|---|---|---|---|
| [ADR-001](#adr-001--sdd-como-metodologia-de-desenvolvimento) | SDD como metodologia de desenvolvimento | Aceita | 05/12/2026 |
| [ADR-002](#adr-002--arquitetura-em-camadas) | Arquitetura em camadas | Aceita | 05/12/2026 |
| [ADR-003](#adr-003--stack-typescript-nextjs-nodejs-e-postgresql) | Stack: TypeScript, Next.js, Node.js e PostgreSQL | Aceita | 05/12/2026 |
| [ADR-004](#adr-004--vitest-e-playwright-para-testes) | Vitest e Playwright para testes | Aceita | 05/12/2026 |
| [ADR-005](#adr-005--dados-no-brasil-e-arquivos-fora-do-banco) | Dados no Brasil e arquivos fora do banco | Aceita | 05/12/2026 |
| [ADR-006](#adr-006--identificador-da-clínica-em-todos-os-dados) | Identificador da clínica em todos os dados | Aceita | 05/12/2026 |
| [ADR-007](#adr-007--estrutura-da-documentação) | Estrutura da documentação | Aceita | 05/12/2026 |
| [ADR-008](#adr-008--framework-da-api) | Framework da API | Proposta | — |
| [ADR-009](#adr-009--autenticação) | Autenticação | Proposta | — |
| [ADR-010](#adr-010--hospedagem) | Hospedagem | Proposta | — |
| [ADR-011](#adr-011--organização-do-repositório) | Organização do repositório | Proposta | — |

---

## ADR-001 · SDD como metodologia de desenvolvimento

- **Status:** Aceita · 05/12/2026
- **Contexto:** o produto é desenvolvido pelo responsável pelo produto com ajuda do Claude, com revisão de segurança de um desenvolvedor. A clínica piloto precisa de um sistema que faça exatamente o que a rotina pede.
- **Problema:** sem uma referência escrita e aprovada, requisitos são inventados durante a implementação e não há como saber se o código faz o que a clínica precisa.
- **Alternativas consideradas:** não registradas no momento da decisão.
- **Decisão:** adotar SDD (Specification-Driven Development), inspirado no [GitHub Spec Kit](https://github.github.com/spec-kit/): toda funcionalidade relevante tem uma spec aprovada antes do código; a spec diz o quê e por quê; o plano diz como; as tarefas dividem o plano; os testes provam a spec.
- **Justificativa:** a spec vira documentação viva, orienta o Claude sem ambiguidade e permite conferir cada critério de aceitação com um teste.
- **Consequências:** mais tempo antes do código em cada funcionalidade; dúvidas são resolvidas antes do plano. O fluxo está em [specifications/README.md](specifications/README.md).

## ADR-002 · Arquitetura em camadas

- **Status:** Aceita · 05/12/2026
- **Contexto:** o sistema tem regras de negócio ricas (conflitos de horário, transições de estado, prontuário que só acrescenta) e precisa ser testável e evoluir por módulos.
- **Problema:** regras espalhadas em telas, rotas e consultas ao banco ficam duplicadas, difíceis de testar e presas à tecnologia.
- **Alternativas consideradas:** não registradas no momento da decisão.
- **Decisão:** separar o código em quatro camadas (domínio, aplicação, infraestrutura, apresentação), com dependências apontando para o domínio, e organizar por módulos de negócio. Detalhes em [arquitetura.md](architecture/arquitetura.md).
- **Justificativa:** as regras da clínica ficam testáveis sem banco nem tela; trocar uma peça de infraestrutura não obriga a reescrever o produto; aplica os princípios SOLID.
- **Consequências:** mais arquivos e interfaces do que um CRUD direto; exige disciplina para não pôr regra de negócio em telas e rotas.

## ADR-003 · Stack: TypeScript, Next.js, Node.js e PostgreSQL

- **Status:** Aceita · 05/12/2026 (implementação ainda não iniciada)
- **Contexto:** a agenda com arrastar e o odontograma clicável são telas muito interativas; o sistema guarda dados relacionais (pacientes, agendamentos, orçamentos) e de saúde.
- **Problema:** escolher uma stack única, tipada e com bom ecossistema de componentes acessíveis.
- **Alternativas consideradas:** não registradas no momento da decisão.
- **Decisão:**

  | Camada | Escolha |
  |---|---|
  | Linguagem | TypeScript de ponta a ponta, modo estrito |
  | Front-end | Next.js (React), Tailwind CSS, shadcn/ui, ícones Lucide |
  | Odontograma | SVG próprio em React |
  | Back-end | API em Node.js (framework na [ADR-008](#adr-008--framework-da-api)) |
  | Banco | PostgreSQL com Prisma |
  | PDFs | Geração no servidor (receita, atestado, orçamento) |

- **Justificativa:** uma linguagem tipada em todo o sistema mantém as regras de negócio limpas e testáveis; Next.js e shadcn/ui oferecem componentes bonitos e acessíveis; cada dente e face em SVG é um elemento clicável que imprime bem; PDF no servidor imprime igual em qualquer computador.
- **Consequências:** trocar qualquer item desta tabela exige uma nova ADR.

## ADR-004 · Vitest e Playwright para testes

- **Status:** Aceita · 05/12/2026
- **Contexto:** cada critério de aceitação de uma spec precisa ser comprovado por teste automatizado.
- **Problema:** escolher ferramentas para testes de unidade, integração e interface no ecossistema TypeScript.
- **Alternativas consideradas:** não registradas no momento da decisão.
- **Decisão:** Vitest para testes de unidade e integração; Playwright para testes de interface ponta a ponta.
- **Justificativa:** ambos funcionam nativamente com TypeScript e cobrem as camadas descritas em [padroes-de-testes.md](standards/padroes-de-testes.md).
- **Consequências:** a estratégia de testes assume essas ferramentas.

## ADR-005 · Dados no Brasil e arquivos fora do banco

- **Status:** Aceita · 05/12/2026 (provedor definido na [ADR-010](#adr-010--hospedagem))
- **Contexto:** o sistema guarda dados de saúde, classificados como sensíveis pela LGPD, e anexos grandes (radiografias, fotos, PDFs).
- **Problema:** onde guardar dados e arquivos com segurança, desempenho e conformidade.
- **Alternativas consideradas:** não registradas no momento da decisão.
- **Decisão:** dados e arquivos hospedados no Brasil; arquivos em armazenamento compatível com S3 na região de São Paulo, acessados por link temporário; cópia de segurança diária.
- **Justificativa:** reduz o risco legal e mantém o banco leve.
- **Consequências:** o provedor escolhido precisa oferecer região no Brasil.

## ADR-006 · Identificador da clínica em todos os dados

- **Status:** Aceita · 05/12/2026
- **Contexto:** o MVP atende uma clínica só, mas a intenção é poder atender outras clínicas no futuro sem reescrever o sistema.
- **Problema:** adicionar separação por clínica depois exigiria migrar todas as tabelas e consultas.
- **Alternativas consideradas:** não registradas no momento da decisão.
- **Decisão:** toda tabela com dados da clínica tem o identificador da clínica, e toda consulta filtra por ele, mesmo com uma clínica só.
- **Justificativa:** custo baixo agora, migração cara depois; também reforça o isolamento de dados.
- **Consequências:** nada de planos, cobrança ou cadastro de clínicas no MVP; só a base de dados preparada.

## ADR-007 · Estrutura da documentação

- **Status:** Aceita · 05/12/2026
- **Contexto:** a primeira versão da documentação (PR #1) seguia o formato do Spec Kit: uma constituição (`docs/constitution.md`) com todas as regras e as specs em `specs/NNN-nome/`. Escopo, stack e decisões estavam num documento fora do repositório.
- **Problema:** fonte de verdade dividida, conteúdo duplicado entre constituição, README e documento do MVP, e nenhum lugar para decisões, glossário, roadmap ou permissões.
- **Alternativas consideradas:**
  1. manter a estrutura do Spec Kit com a constituição;
  2. adotar a estrutura de referência por assunto, mantendo a constituição como resumo normativo;
  3. adotar a estrutura de referência e distribuir a constituição pelos documentos de cada assunto.
- **Decisão:** alternativa 3. Specs em `docs/specifications/<módulo>/NNN-nome/`, com numeração global. A precedência entre documentos fica em [docs/README.md](README.md#ordem-de-precedência).
- **Justificativa:** cada assunto tem um único dono; a constituição repetiria o conteúdo dos documentos novos.
- **Consequências:** `docs/constitution.md` foi removido; cada regra dele foi levada para o documento responsável. O `CLAUDE.md` resume as regras e aponta para `docs/`.

## ADR-008 · Framework da API

- **Status:** Proposta
- **Contexto:** a API em Node.js precisa suportar a arquitetura em camadas e injeção de dependências.
- **Problema:** escolher o framework HTTP da API.
- **Alternativas consideradas:** NestJS; Fastify.
- **Decisão:** pendente. Será proposta no `plan.md` da spec 001, com justificativa.
- **Consequências:** a implementação da base (fase 2) depende desta decisão.

## ADR-009 · Autenticação

- **Status:** Proposta
- **Contexto:** login por perfil, por clínica, com autenticação em dois fatores para o dono ([seguranca-e-lgpd.md](security/seguranca-e-lgpd.md#autenticação)).
- **Problema:** escolher a solução de autenticação.
- **Alternativas consideradas:** Auth.js; Supabase Auth.
- **Decisão:** pendente. Será proposta no `plan.md` da spec 001 ou da spec de Acesso.
- **Consequências:** depende também da [ADR-010](#adr-010--hospedagem).

## ADR-010 · Hospedagem

- **Status:** Proposta
- **Contexto:** dados de saúde no Brasil, com cópia de segurança diária ([ADR-005](#adr-005--dados-no-brasil-e-arquivos-fora-do-banco)).
- **Problema:** escolher onde o sistema roda.
- **Alternativas consideradas:** Supabase (região sa-east-1); VPS em São Paulo com Docker.
- **Decisão:** pendente.
- **Consequências:** afeta a [ADR-009](#adr-009--autenticação) e o armazenamento de arquivos.

## ADR-011 · Organização do repositório

- **Status:** Proposta
- **Contexto:** front-end em Next.js e API em Node.js no mesmo produto.
- **Problema:** definir se o repositório será um monorepo e com quais ferramentas de build.
- **Alternativas consideradas:** ainda não levantadas.
- **Decisão:** pendente. Será proposta no `plan.md` da spec 001.
- **Consequências:** define a estrutura de `src/` e de pastas descrita em [arquitetura.md](architecture/arquitetura.md).
