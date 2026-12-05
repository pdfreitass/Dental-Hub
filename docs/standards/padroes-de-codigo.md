# Padrões de código

**Status:** Em revisão · **Última atualização:** 05/12/2026

Como o código do Dental Hub é escrito. Vale para todo código, escrito por pessoas ou pelo Claude. As palavras **deve** e **não deve** indicam regras obrigatórias; **deveria** indica recomendação forte, que só pode ser contrariada com justificativa escrita no `plan.md`.

A organização em camadas e módulos está em [arquitetura.md](../architecture/arquitetura.md); este documento não a repete.

---

## Clean Code

- Nomes revelam a intenção; nada de abreviações obscuras (`ag`, `tmp2`).
- Funções e componentes deveriam ser curtos e fazer uma coisa só. Se o nome precisa de "e", provavelmente são duas.
- Comentários explicam o **porquê**, nunca o óbvio. Código comentado não é versionado.
- Sem números e textos mágicos: use constantes ou objetos de valor com nome.
- Lint e formatação automáticos devem passar antes de qualquer merge.

## SOLID

| Princípio | Como se aplica no Dental Hub |
|---|---|
| Responsabilidade única | Um caso de uso por ação (`MarcarConsulta`, `RegistrarRecebimento`); nenhum "serviço gigante" |
| Aberto/fechado | Novos tipos (de procedimento, de bloqueio, de relatório) entram por configuração ou por uma classe nova, sem alterar as existentes |
| Substituição de Liskov | Qualquer implementação de uma porta (PostgreSQL, memória nos testes) funciona no mesmo lugar |
| Segregação de interfaces | Cada módulo conhece só o que precisa do outro: a agenda conhece nome, telefone e etiquetas do paciente, não a ficha inteira |
| Inversão de dependências | Casos de uso dependem de interfaces; banco, PDF e autenticação são ligados de fora |

## DRY e KISS

- **DRY:** uma regra de negócio existe em um único lugar (domínio ou caso de uso). Validação de formato pode se repetir na tela por usabilidade, mas a regra vale no back-end.
- **KISS:** a solução mais simples que cumpre a spec. Nada de abstração "para o futuro" sem requisito que a peça.
- Soluções paliativas não devem ficar como definitivas. Se forem inevitáveis, registre um item no [Roadmap](../Roadmap.md) para a solução definitiva e cite-o no código.

## Nomenclatura

| Elemento | Regra | Exemplo |
|---|---|---|
| Conceitos do domínio | Português, iguais ao [glossário](../glossario.md) e às specs | `Paciente`, `Agendamento`, `Cadeira` |
| Tipos, classes, componentes | PascalCase, sem acento | `PlanoDeTratamento`, `AgendaDoDia` |
| Funções, variáveis, atributos | camelCase, sem acento | `dataHoraInicio`, `estaAtivo` |
| Casos de uso | Verbo no infinitivo + objeto | `RemarcarConsulta`, `CriarBloqueio` |
| Booleanos | Pergunta de sim/não | `ehEncaixe`, `temConflito` |
| Constantes | UPPER_SNAKE_CASE | `DURACAO_PADRAO_MINUTOS` |
| Termos técnicos de infraestrutura | Podem ficar em inglês | `PrismaRepositorioDeAgendamentos`, `httpClient` |
| Mensagens da interface | Português do Brasil, linguagem da clínica | "Marcar consulta" |

## Organização de arquivos

- Organizar por **módulo de negócio** e, dentro dele, por **camada** ([arquitetura.md](../architecture/arquitetura.md#modularização)). A estrutura de pastas exata depende da [ADR-011](../ADR.md#adr-011--organização-do-repositório).
- Um arquivo, uma responsabilidade principal. Arquivos muito longos são sinal de que algo deve ser dividido.
- Testes ficam junto do código que testam ou numa pasta espelhada, conforme o plano da primeira spec; a convenção escolhida vale para todo o projeto.

## Separação de responsabilidades

- Telas e rotas da API não contêm regra de negócio: chamam casos de uso.
- O domínio não conhece banco, HTTP, framework nem interface.
- Histórico e auditoria são gravados pelo caso de uso.
- Um módulo não lê as tabelas de outro; usa os casos de uso ou interfaces dele.

## Tipagem

- TypeScript em modo estrito em todo o projeto.
- `any` não deve ser usado sem justificativa em comentário. Prefira `unknown` com verificação.
- Dados de fora (requisição HTTP, arquivo, serviço externo) são validados e convertidos para tipos do domínio na fronteira.
- Estados e categorias fechadas são tipos fechados (união de literais ou enum), não texto livre.
- Conceitos com regra própria são objetos de valor (CPF, telefone, intervalo de horário), não `string` ou `number` soltos.

## Tratamento de erros e exceções

- Violação de regra de negócio é um **erro de domínio** com tipo próprio e mensagem compreensível (ex.: conflito de horário), nunca um erro genérico.
- Erros esperados (regra, validação, permissão) são tratados e devolvidos ao usuário com o que fazer. Erros inesperados são registrados no log, sem dados sensíveis, e o usuário vê uma mensagem genérica.
- Nunca engula um erro em silêncio (`catch` vazio).
- Uma operação não fica pela metade: o que muda junto é gravado numa transação.
- Mensagens de erro e logs nunca contêm dados sensíveis ([seguranca-e-lgpd.md](../security/seguranca-e-lgpd.md#logs)).

## Dependências

- Uma dependência nova (biblioteca ou serviço) precisa de justificativa escrita no `plan.md`: o que resolve, por que não fazer sem ela, e se o projeto é mantido.
- Dependências de impacto amplo (framework, banco, autenticação, hospedagem) precisam de ADR.
- Tecnologias decididas ([ADR-003](../ADR.md#adr-003--stack-typescript-nextjs-nodejs-e-postgresql)) não são trocadas sem nova ADR.

## Manutenibilidade

- Antes de implementar, leia a spec, o plano e o código existente do módulo, e siga os padrões já estabelecidos.
- Não altere uma funcionalidade existente sem avaliar o impacto nas specs e nos outros módulos.
- Mudanças estruturais (arquitetura, organização de pastas) são explicadas e propostas antes de feitas.
- Todo pull request é revisado; código e documentação mudam juntos.
- Login, permissões e dados de pacientes passam por revisão de segurança de um desenvolvedor antes do uso real.
