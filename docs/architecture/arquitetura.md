# Arquitetura

**Status:** Em revisão · **Última atualização:** 05/12/2026 · **Implementação:** não iniciada

Este documento descreve a arquitetura **decidida** do Dental Hub ([ADR-002](../ADR.md#adr-002--arquitetura-em-camadas), [ADR-003](../ADR.md#adr-003--stack-typescript-nextjs-nodejs-e-postgresql)). Ainda não existe código: quando a implementação começar, este documento passa a descrever o que foi efetivamente construído e qualquer diferença vira ADR.

---

## Visão geral

O Dental Hub é uma aplicação web com front-end em Next.js e uma API em Node.js, ambos em TypeScript, sobre PostgreSQL. Arquivos (radiografias, fotos, PDFs) ficam em armazenamento compatível com S3 no Brasil.

```
Navegador (recepção, consultório, dono)
        │  HTTPS
        ▼
Front-end Next.js ──► API Node.js ──► PostgreSQL
                          │
                          ├──► Armazenamento de arquivos (S3, São Paulo)
                          └──► Geração de PDF (no servidor)
```

O código é organizado em **módulos de negócio** (agenda, pacientes, profissionais, prontuário, financeiro…) e, dentro de cada módulo, em **quatro camadas**.

## Camadas e responsabilidades

As dependências apontam sempre para dentro: apresentação e infraestrutura dependem da aplicação, que depende do domínio. O domínio não depende de nada externo.

| Camada | Responsabilidade | Exemplos | Pode depender de |
|---|---|---|---|
| Domínio | Entidades, objetos de valor e regras da clínica | `Agendamento`, `Horario`; "um agendamento não pode começar depois de terminar"; transições de estado | Nada externo |
| Aplicação | Casos de uso, um por ação, e as interfaces (portas) de que eles precisam | `MarcarConsulta`, `RemarcarConsulta`, `RepositorioDeAgendamentos` (interface) | Domínio |
| Infraestrutura | Implementação das portas: banco, arquivos, PDF, autenticação | Repositório em PostgreSQL com Prisma; repositório em memória para testes | Aplicação e domínio |
| Apresentação | Telas, rotas da API, validação de entrada, formatação de saída | Página da agenda; rota que chama `MarcarConsulta` | Aplicação |

### Regras obrigatórias

- O domínio **não** importa framework, ORM, biblioteca HTTP nem nada da interface.
- Regras de negócio vivem no domínio ou nos casos de uso. Telas e rotas **não** contêm regra de negócio.
- Um caso de uso por ação; nenhum "serviço gigante".
- Casos de uso dependem de interfaces; banco, PDF e autenticação são ligados de fora (inversão de dependências).
- Toda entrada é validada na fronteira (API) e, quando for uma invariante, de novo no domínio.
- Toda operação verifica a permissão do usuário no back-end ([seguranca-e-lgpd.md](../security/seguranca-e-lgpd.md#autorização-e-controle-de-acesso)).

## Fluxo de comunicação

Exemplo: a recepção marca uma consulta.

1. A tela da agenda envia o pedido à rota da API.
2. A rota (apresentação) autentica o usuário, valida o formato da entrada e chama o caso de uso `MarcarConsulta`.
3. O caso de uso (aplicação) verifica a permissão, carrega o necessário pelas portas e pede ao domínio para criar o agendamento.
4. O domínio aplica as regras (conflito de dentista, cadeira, paciente, expediente, bloqueio) e devolve o agendamento ou um erro de regra.
5. O caso de uso grava pela porta do repositório, registra histórico e auditoria, e devolve o resultado.
6. A rota formata a resposta; a tela mostra o resultado e a opção "Desfazer" quando couber.

## Modularização

- Cada módulo de negócio corresponde a uma pasta de [especificações](../specifications/README.md#módulos) e deve poder evoluir sem mexer nos outros.
- Um módulo conversa com outro **por casos de uso ou interfaces**, nunca lendo as tabelas do outro diretamente.
- Cada módulo conhece só o que precisa do outro (segregação de interfaces). Ex.: a agenda conhece o nome, o telefone e as etiquetas do paciente, não a ficha inteira.

## Dependências

| Item | Situação |
|---|---|
| TypeScript (estrito), Next.js, Tailwind CSS, shadcn/ui, Lucide, Node.js, PostgreSQL, Prisma | Decidido ([ADR-003](../ADR.md#adr-003--stack-typescript-nextjs-nodejs-e-postgresql)), não instalado |
| Vitest, Playwright | Decidido ([ADR-004](../ADR.md#adr-004--vitest-e-playwright-para-testes)), não instalado |
| Armazenamento S3 compatível em São Paulo | Decidido ([ADR-005](../ADR.md#adr-005--dados-no-brasil-e-arquivos-fora-do-banco)), provedor pendente |
| Framework da API | Pendente ([ADR-008](../ADR.md#adr-008--framework-da-api)) |
| Autenticação | Pendente ([ADR-009](../ADR.md#adr-009--autenticação)) |
| Hospedagem | Pendente ([ADR-010](../ADR.md#adr-010--hospedagem)) |

Uma dependência nova segue a regra de [padroes-de-codigo.md](../standards/padroes-de-codigo.md#dependências).

## Padrões arquiteturais

- **Arquitetura em camadas** (Clean Architecture / portas e adaptadores).
- **Caso de uso por ação** (Command), nomeado com verbo no infinitivo + objeto: `MarcarConsulta`, `RegistrarRecebimento`.
- **Repositório** como porta de persistência, com implementação em PostgreSQL e em memória (testes).
- **Objetos de valor** para conceitos com regra própria (ex.: CPF, telefone, intervalo de horário).
- **Histórico e auditoria** gravados pelo caso de uso, nunca pela tela.
- **Exclusão lógica** (cancelar, inativar) para dados operacionais, salvo quando a LGPD exigir exclusão física.

## Organização de pastas

Pendente: depende da [ADR-011](../ADR.md#adr-011--organização-do-repositório) (monorepo e ferramentas de build), a ser proposta no `plan.md` da SPEC-001. A organização deverá refletir os módulos e as camadas acima.

## Pendências

- [ ] ADR-008 a ADR-011.
- [ ] Mecanismo para atualizar a agenda entre usuários em até 10 segundos (SPEC-001, RF-019), a definir no plano.
