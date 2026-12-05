# Constituição do Dental Hub

**Versão:** 1.0.0 · **Ratificada em:** pendente de aprovação · **Última alteração:** 05/12/2026

Esta constituição reúne as regras que valem para todo o Dental Hub, em todas as funcionalidades e em todo o código. Specs, planos, tarefas e pull requests são conferidos contra ela. Quando uma spec ou um plano entrar em conflito com a constituição, vale a constituição, até que ela seja alterada pelo processo descrito em [Governança](#governança).

As palavras **DEVE** e **NÃO DEVE** indicam regras obrigatórias. **DEVERIA** indica uma recomendação forte, que só pode ser contrariada com justificativa escrita no plano.

---

## Propósito

O Dental Hub é um sistema de gestão para clínicas odontológicas. O MVP atende uma clínica piloto, só com atendimento particular, e cobre agenda, pacientes, prontuário com odontograma, plano de tratamento e orçamento, financeiro básico, relatórios e controle de acesso. Não há automações nem mensagens automáticas: a equipe faz tudo à mão, num sistema bonito e fácil de usar.

A prioridade não é entregar muitas funcionalidades depressa. A prioridade é um software confiável, organizado, seguro, bonito e fácil de usar, em que cada funcionalidade agregue valor real à rotina da clínica.

---

## Princípios

### I. Spec antes do código

- Nenhuma funcionalidade DEVE ser implementada sem uma spec aprovada pelo responsável do produto.
- A spec diz **o quê** e **por quê**, em português e sem tecnologia. O plano diz **como**. As tarefas dividem o plano em passos pequenos, cada um com o seu teste.
- Cada funcionalidade tem a sua pasta em `specs/NNN-nome/` com `spec.md`, `plan.md` e `tasks.md`.
- Dúvidas de requisito DEVEM ser marcadas na spec como `[PRECISA ESCLARECER]` e respondidas antes do plano. Ninguém, nem pessoa nem IA, DEVE inventar requisitos, dados ou integrações.
- Uma mudança de comportamento DEVE começar pela alteração da spec, não do código.

**Por quê:** a spec é a documentação viva do produto e a referência para saber se o código faz o que a clínica precisa.

### II. Arquitetura em camadas

O código DEVE separar quatro camadas, com dependências apontando sempre para dentro:

| Camada | Responsabilidade | Pode depender de |
|---|---|---|
| Domínio | Entidades, objetos de valor e regras da clínica (ex.: um agendamento não pode começar depois de terminar) | Nada externo |
| Aplicação | Casos de uso, um por ação (ex.: `MarcarConsulta`, `RemarcarConsulta`) e as interfaces (portas) de que eles precisam | Domínio |
| Infraestrutura | Banco de dados, armazenamento de arquivos, geração de PDF, autenticação | Aplicação e domínio, implementando as portas |
| Apresentação | Telas, rotas da API, validação de entrada, formatação de saída | Aplicação |

- O domínio NÃO DEVE importar framework, ORM, biblioteca de HTTP nem nada da interface.
- Regras de negócio DEVEM viver no domínio ou nos casos de uso. Telas e rotas da API NÃO DEVEM conter regra de negócio.
- Cada módulo (agenda, pacientes, prontuário, financeiro...) DEVERIA poder evoluir sem mexer nos outros. Um módulo conversa com outro por casos de uso ou interfaces, nunca lendo as tabelas do outro diretamente.

**Por quê:** as regras da clínica ficam testáveis sem banco nem tela, e trocar uma peça de infraestrutura não obriga a reescrever o produto.

### III. Clean Code e SOLID

- **Responsabilidade única:** um caso de uso por ação; nenhum "serviço gigante".
- **Aberto/fechado:** novos tipos (de procedimento, de bloqueio, de relatório) entram por configuração ou por uma classe nova, sem alterar as existentes.
- **Substituição de Liskov:** qualquer implementação de uma porta (PostgreSQL, memória nos testes) funciona no mesmo lugar.
- **Segregação de interfaces:** cada módulo conhece só o que precisa do outro. A agenda conhece o nome e o contato do paciente, não a ficha inteira.
- **Inversão de dependências:** casos de uso dependem de interfaces; banco, PDF e autenticação são ligados de fora.
- Nomes do domínio DEVEM estar em português e iguais aos das specs (`Paciente`, `Agendamento`, `Dentista`, `Cadeira`). Termos técnicos de infraestrutura podem ficar em inglês.
- Funções e componentes DEVERIAM ser curtos e fazer uma coisa só. Comentários explicam o porquê, nunca o óbvio.
- DRY: uma regra de negócio existe em um único lugar. KISS: a solução mais simples que cumpre a spec.
- O código DEVE ser tipado de ponta a ponta (TypeScript em modo estrito, sem `any` sem justificativa).
- Lint e formatação automáticos DEVEM passar antes de qualquer merge.
- Soluções paliativas NÃO DEVEM ficar como definitivas. Se forem inevitáveis, DEVEM ter um item registrado para a solução definitiva.

### IV. Testes provam a spec

- Cada critério de aceitação de uma spec DEVE ter pelo menos um teste automatizado que o comprove.
- Regras de domínio e casos de uso DEVEM ter testes de unidade que rodam sem banco, sem rede e sem tela.
- Fluxos principais de tela DEVEM ter testes ponta a ponta.
- Um pull request NÃO DEVE ser aprovado com testes falhando, e testes NÃO DEVEM ser desligados para "passar".
- Testes e demonstrações DEVEM usar dados fictícios. Dados reais de pacientes NUNCA entram em testes, seeds, capturas de tela ou demonstrações.

### V. Privacidade e segurança desde o início (LGPD)

O sistema guarda dados pessoais e dados de saúde, que a LGPD classifica como sensíveis.

- Toda operação DEVE verificar a permissão do usuário **no back-end**. Esconder um botão na tela não é controle de acesso.
- O acesso DEVE seguir perfis (no MVP: dono, dentista, recepção e financeiro), e cada perfil vê só o que precisa.
- Toda tabela com dados da clínica DEVE ter o identificador da clínica, e toda consulta DEVE filtrar por ele, mesmo com uma clínica só no MVP.
- Operações importantes (criar, alterar, cancelar, ver prontuário, exportar) DEVEM gerar um registro de auditoria com quem, o quê e quando. O registro de auditoria NÃO DEVE ser apagado nem alterado pela aplicação.
- Logs NÃO DEVEM conter dados sensíveis: nada de CPF, telefone, conteúdo clínico, senhas ou tokens.
- Dados DEVEM ficar armazenados no Brasil, criptografados em trânsito e em repouso, com cópia de segurança diária.
- Senhas DEVEM ser guardadas com algoritmo de hash próprio para senhas. O perfil dono DEVE usar autenticação em dois fatores.
- Toda entrada DEVE ser validada na fronteira (API) e, de novo, nas regras do domínio quando for uma invariante.
- O titular DEVE poder obter a exportação dos seus dados e pedir a exclusão, respeitando o prazo legal de guarda do prontuário.
- Login, permissões e dados de pacientes DEVEM passar por revisão de segurança de um desenvolvedor antes do uso real.

### VI. Histórico preservado e decisões humanas

- O prontuário NUNCA apaga nem altera um registro: correções são novos registros que referenciam o anterior.
- Mudanças de estado relevantes (agendamento, orçamento, pagamento) DEVEM guardar histórico com quem fez e quando.
- O sistema NUNCA cancela, remarca, cobra ou envia mensagens sozinho. O sistema sugere; a pessoa decide, e fica registrado quem decidiu.
- Exclusões de dados operacionais DEVERIAM ser lógicas (cancelar, inativar), não físicas, exceto quando a LGPD exigir a exclusão.

**Por quê:** a Resolução CFO 91/2009 exige a guarda do prontuário, e a confiança da clínica depende de saber sempre o que aconteceu e quem fez.

### VII. Fácil de usar antes de tudo

A regra que decide: **uma recepcionista nova consegue marcar uma consulta sozinha no primeiro dia, sem treino.** Toda spec de tela DEVE ser conferida contra os itens abaixo.

| Princípio | Como se aplica |
|---|---|
| Poucos cliques | Marcar consulta em até 3 cliques; ações mais usadas sempre visíveis, nunca escondidas em menus |
| Uma tela, um trabalho | Cada tela responde a uma pergunta (quem vem hoje, o que falta neste dente, quanto entrou) |
| Busca em todo lugar | Ctrl+K encontra paciente, tela ou ação; a busca de pacientes responde enquanto se digita |
| Estados com cor **e** nome | Nunca só a cor: cada estado tem nome e ícone, para daltônicos e para impressão |
| Linguagem da clínica | Botões dizem a ação ("Marcar consulta", "Registrar pagamento"); mensagens de erro dizem o que fazer |
| Desfazer em vez de perguntar | Ações reversíveis mostram "Desfazer" por alguns segundos, em vez de janelas de confirmação. Confirmação só para o que não se desfaz |
| Feedback imediato | Toda ação mostra o resultado (sucesso, erro, carregando) em menos de 1 segundo |
| Visual | Base clara e limpa, uma cor principal da marca, tipografia legível (Inter), ícones Lucide, cantos arredondados, modo escuro. Sem excesso de cards, gradientes ou enfeites sem função |
| Acessibilidade | Contraste WCAG 2.1 AA, tudo funciona pelo teclado, texto a partir de 14 px, foco sempre visível |
| Responsivo | Pensado para o PC da recepção; agenda e ficha também funcionam no tablet do consultório e no celular do dono |
| Formulários curtos | Só o obrigatório aparece primeiro; o resto fica em "mais detalhes". Valores padrão inteligentes |

- Componentes visuais DEVEM vir de um conjunto único e consistente (design system do projeto). Um componente novo só entra se nenhum existente servir.
- As telas principais (Início, Agenda, Ficha do paciente, Odontograma) DEVEM ser prototipadas e testadas com pessoas da clínica piloto antes de programadas.

### VIII. Simplicidade e escopo controlado

- Só entra no MVP o que está na tabela de escopo do documento do MVP. Ideias novas vão para uma lista de "depois" até terem spec aprovada.
- Uma dependência nova (biblioteca, serviço) DEVE ter justificativa técnica escrita no plano: o que resolve, por que não fazer sem ela, e manutenção do projeto.
- Tecnologias decididas NÃO DEVEM ser trocadas sem alteração desta constituição.

---

## Restrições técnicas

Decididas em 05/12/2026:

| Camada | Escolha |
|---|---|
| Linguagem | TypeScript de ponta a ponta, modo estrito |
| Front-end | Next.js (React), Tailwind CSS, shadcn/ui, ícones Lucide |
| Back-end | API em Node.js com arquitetura em camadas |
| Banco | PostgreSQL com Prisma |
| Arquivos | Armazenamento compatível com S3, região São Paulo |
| Testes | Vitest (unidade e integração), Playwright (telas) |
| Hospedagem | No Brasil, com cópia de segurança diária |

Ainda a decidir, no plano da primeira funcionalidade (`specs/001-agenda/plan.md`), com justificativa:

- Framework da API: NestJS ou Fastify.
- Autenticação: Auth.js ou Supabase Auth.
- Hospedagem: Supabase (sa-east-1) ou VPS em São Paulo com Docker.
- Organização do repositório (monorepo e ferramentas de build).

---

## Fluxo de trabalho

1. **Spec** (`spec.md`): histórias de usuário, critérios de aceitação, requisitos e dúvidas. Aprovada pelo responsável do produto.
2. **Esclarecimento:** todas as marcas `[PRECISA ESCLARECER]` respondidas e registradas na própria spec.
3. **Plano** (`plan.md`): modelo de dados, casos de uso, contratos da API, telas e verificação contra esta constituição.
4. **Tarefas** (`tasks.md`): lista pequena e ordenada, cada tarefa com o seu teste.
5. **Implementação:** tarefa a tarefa, em branch própria, com pull request.
6. **Revisão:** o pull request só é aprovado se cumprir a [Definição de pronto](#definição-de-pronto).

### Definição de pronto

Uma funcionalidade só está pronta quando:

- [ ] Todos os critérios de aceitação da spec têm teste e os testes passam.
- [ ] Lint, formatação e verificação de tipos passam.
- [ ] As permissões estão verificadas no back-end e cobertas por teste.
- [ ] Operações importantes geram auditoria.
- [ ] Nenhum dado sensível aparece em logs.
- [ ] A tela foi conferida contra o Princípio VII (teclado, contraste, estados com nome, desfazer).
- [ ] A spec e a documentação refletem o que foi entregue.

---

## Governança

- Esta constituição está acima de qualquer outra prática do projeto.
- Alterações são feitas por pull request que diga o que muda, por quê e o impacto nas specs existentes, e precisam da aprovação do responsável do produto.
- A versão segue SemVer: **MAJOR** quando um princípio é removido ou redefinido; **MINOR** quando um princípio ou seção é acrescentado; **PATCH** para esclarecimentos de redação.
- Todo plano DEVE ter uma seção "Verificação da constituição" que confirme cada princípio ou justifique, por escrito, qualquer exceção.
