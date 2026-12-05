# Documentação do Dental Hub

Esta pasta é a **fonte de verdade** do Dental Hub. Ela diz o que estamos construindo, por quê, como o sistema se organiza, quais regras valem, o que já foi decidido e o que ainda falta decidir.

Se o código e a documentação discordarem, um dos dois está errado: corrija antes de seguir. Nenhuma funcionalidade é implementada sem uma especificação aprovada (ver [Especificações](specifications/README.md)).

---

## Organização

```
docs/
├── README.md               este índice
├── visao.md                o produto: problema, público, escopo do MVP, princípios
├── glossario.md            termos oficiais do domínio
├── Roadmap.md              fases, prioridades, dependências e status
├── ADR.md                  decisões de arquitetura e de tecnologia
├── licoes_aprendidas.md    aprendizados do desenvolvimento
├── specifications/         especificações por módulo (núcleo do SDD)
├── architecture/           arquitetura, modelo de dados, integrações
├── standards/              padrões de código, de testes e de interface
└── security/               segurança, LGPD e permissões
```

## Responsabilidade de cada documento

Cada assunto tem **um único dono**. Os outros documentos apontam para ele em vez de repetir o conteúdo.

| Documento | Responde a | Não contém |
|---|---|---|
| [visao.md](visao.md) | O que é o produto, para quem, o que entra no MVP, princípios do produto | Detalhes de requisitos, tecnologia |
| [glossario.md](glossario.md) | Qual o nome e o significado de cada conceito | Regras de negócio detalhadas |
| [Roadmap.md](Roadmap.md) | Em que ordem as coisas serão feitas e em que pé estão | Datas inventadas, requisitos |
| [ADR.md](ADR.md) | Por que cada decisão técnica relevante foi tomada | Escolhas pequenas de implementação |
| [licoes_aprendidas.md](licoes_aprendidas.md) | O que aprendemos e o que evitar | Decisões (vão para o ADR) |
| [specifications/](specifications/README.md) | O que cada funcionalidade faz, com critérios de aceitação | Como implementar (vai no `plan.md` da própria spec) |
| [architecture/arquitetura.md](architecture/arquitetura.md) | Como o código se organiza em camadas e módulos | Justificativa das escolhas (vai no ADR) |
| [architecture/modelo-de-dados.md](architecture/modelo-de-dados.md) | Entidades, atributos, relacionamentos e restrições | Regras de tela |
| [architecture/integracoes.md](architecture/integracoes.md) | Que sistemas externos usamos ou consideramos | Contratos inventados |
| [standards/padroes-de-codigo.md](standards/padroes-de-codigo.md) | Como escrever o código | Regras de teste e de interface |
| [standards/padroes-de-testes.md](standards/padroes-de-testes.md) | Como testar e quando algo está validado | — |
| [standards/design-system.md](standards/design-system.md) | Como a interface se parece e se comporta | — |
| [security/seguranca-e-lgpd.md](security/seguranca-e-lgpd.md) | Como protegemos dados e cumprimos a LGPD | Matriz de permissões |
| [security/modelo-de-permissoes.md](security/modelo-de-permissoes.md) | Que perfil pode fazer o quê | — |

## Como navegar

| Se você quer… | Comece por |
|---|---|
| Entender o produto pela primeira vez | [visao.md](visao.md), depois [Roadmap.md](Roadmap.md) |
| Implementar uma funcionalidade | A spec aprovada do módulo em [specifications/](specifications/README.md), depois [arquitetura.md](architecture/arquitetura.md) e os [padrões](standards/padroes-de-codigo.md) |
| Escrever uma nova especificação | [specifications/README.md](specifications/README.md) e [\_template.md](specifications/_template.md) |
| Saber por que algo foi decidido | [ADR.md](ADR.md) |
| Saber o que ainda está em aberto | A seção "Pendências" de cada documento e as ADRs com status **Proposta** |
| Desenhar uma tela | [design-system.md](standards/design-system.md) |
| Mexer com dados de pacientes ou acesso | [seguranca-e-lgpd.md](security/seguranca-e-lgpd.md) e [modelo-de-permissoes.md](security/modelo-de-permissoes.md) |

## Status dos documentos

Todo documento normativo traz, logo abaixo do título, o seu **status** e a **última atualização**.

| Status | Significado |
|---|---|
| Rascunho | Em elaboração; não pode orientar implementação |
| Em revisão | Completo, aguardando aprovação do responsável pelo produto |
| Aprovado | Vale como regra; mudanças só pelo processo abaixo |
| Obsoleto | Substituído; mantido só como histórico, com link para o substituto |

Itens ainda não decididos são marcados como **Pendente** ou listados na seção "Pendências" do documento. Nunca registre como decidido algo que não foi aprovado.

## Regras para atualizar a documentação

1. **Documentação antes do código.** Uma mudança de comportamento começa pela spec; uma mudança de arquitetura começa por uma ADR.
2. **Um assunto, um lugar.** Antes de escrever, veja a tabela de responsabilidades. Se o assunto já tem dono, atualize o dono e aponte para ele.
3. **Mesmo pull request.** Código e documentação que mudam juntos vão no mesmo pull request. Um pull request que muda comportamento sem atualizar a spec não é aprovado.
4. **Aprovação.** Mudanças em documentos com status **Aprovado** precisam da aprovação do responsável pelo produto, com o que muda, por quê e o impacto nas specs existentes descritos no pull request.
5. **Nada inventado.** Requisitos, dados, datas, integrações e permissões só entram quando definidos. O que falta vira pendência.
6. **Histórico preservado.** Não apague decisões: marque-as como substituídas. Não apague especificações implementadas: marque-as como obsoletas.
7. **Links relativos.** Links entre documentos usam caminhos relativos, para funcionarem no GitHub e no editor.
8. **Português do Brasil** em toda a documentação, nos nomes do domínio e nas mensagens da interface.

### Ordem de precedência

Quando dois documentos entrarem em conflito, vale, nesta ordem:

1. [security/seguranca-e-lgpd.md](security/seguranca-e-lgpd.md) (obrigações legais e de segurança);
2. [visao.md](visao.md) (princípios do produto e escopo) e as ADRs aceitas;
3. os [padrões](standards/padroes-de-codigo.md) e a [arquitetura](architecture/arquitetura.md);
4. a spec aprovada da funcionalidade;
5. o `plan.md` e o `tasks.md` da funcionalidade.

O conflito deve ser corrigido no documento de menor precedência, ou registrado como mudança no de maior precedência pelo processo acima.
