<!--
Template de especificação do Dental Hub.
Copie para docs/specifications/<módulo>/NNN-nome-curto/spec.md e apague estes comentários.
Regras:
- Diga o quê e por quê. Nada de tecnologia (framework, tabela, endpoint): isso vai no plan.md.
- Use os termos do glossário (docs/glossario.md).
- O que não estiver definido vira [PRECISA ESCLARECER] na seção 18. Não invente requisitos.
- Uma seção que não se aplica fica com "Não se aplica." e o motivo em uma linha. Não apague seções.
-->

# SPEC-NNN · Nome da funcionalidade

## 1. Identificação

| Campo | Valor |
|---|---|
| ID | SPEC-NNN |
| Módulo | Agenda · Pacientes · Profissionais · Prontuário · Financeiro |
| Autor | |
| Criada em | DD/MM/AAAA |
| Aprovada em / por | — |
| Specs relacionadas | SPEC-NNN (o que esta spec usa ou afeta) |

## 2. Status

**Rascunho** · Em revisão · Aprovada · Em implementação · Implementada · Obsoleta

<!-- Mantenha só o status atual em negrito. Ver docs/specifications/README.md. -->

## 3. Objetivo

<!-- Uma ou duas frases: que resultado a clínica obtém com esta funcionalidade. -->

## 4. Contexto

<!-- Como a clínica faz isso hoje, qual o problema, por que agora. Cite a fonte (visão, roadmap, conversa com a clínica). -->

## 5. Escopo

**Inclui**

-

**Não inclui**

-

## 6. Atores envolvidos

| Ator (perfil) | O que faz nesta funcionalidade |
|---|---|
| | |

<!-- Perfis conforme docs/security/modelo-de-permissoes.md. -->

## 7. Requisitos funcionais

| ID | Requisito | Prioridade |
|---|---|---|
| RF-001 | O sistema deve… | P1 |

<!-- P1 = indispensável · P2 = importante · P3 = desejável. Um requisito por linha, verificável. -->

## 8. Requisitos não funcionais

| ID | Requisito | Como medir |
|---|---|---|
| RNF-001 | | |

<!-- Desempenho, usabilidade (ex.: cliques), acessibilidade, disponibilidade, concorrência. -->

## 9. Regras de negócio

| ID | Regra | Onde vive |
|---|---|---|
| RN-001 | | Domínio |

<!-- Regras que valem independentemente da tela. "Onde vive" = Domínio ou Caso de uso, nunca Tela. -->

## 10. Fluxos principais

### FP-01 · Nome do fluxo

1. O ator…
2. O sistema…

## 11. Fluxos alternativos

### FA-01 · Nome (a partir de FP-01, passo N)

1.

## 12. Critérios de aceitação

| ID | Dado | Quando | Então | Requisitos |
|---|---|---|---|---|
| CA-001 | | | | RF-001 |

<!-- Cada critério vira pelo menos um teste automatizado. -->

## 13. Validações

| Campo ou entrada | Regra | Mensagem ao usuário |
|---|---|---|
| | | |

<!-- Validado na fronteira (API) e, quando for invariante, também no domínio. -->

## 14. Tratamento de erros

| Situação | Comportamento do sistema | O que o usuário vê |
|---|---|---|
| | | |

<!-- Mensagens dizem o que fazer. Nenhuma ação fica pela metade. -->

## 15. Segurança e permissões

| Ação | Perfis permitidos | Auditoria |
|---|---|---|
| | | Sim/Não |

**Dados pessoais ou sensíveis envolvidos:**

<!-- Que dados aparecem, para quem, e o que nunca pode ir para log. Ver docs/security/. -->

## 16. Dependências

| Depende de | Tipo | Situação |
|---|---|---|
| | Spec · Cadastro · Decisão (ADR) · Validação com a clínica | |

## 17. Cenários de teste

| ID | Cenário | Tipo | Critérios cobertos |
|---|---|---|---|
| CT-001 | | Unidade · Integração · Interface | CA-001 |

<!-- Inclua casos de borda: concorrência, perda de conexão, dados incompletos, limites de horário. Só dados fictícios. -->

## 18. Dúvidas em aberto

| ID | Dúvida | Proposta | Resposta |
|---|---|---|---|
| D1 | [PRECISA ESCLARECER] | | |

<!-- A spec só é aprovada quando todas as dúvidas tiverem resposta. -->

## 19. Rastreabilidade

| Critério | Testes | Tarefas |
|---|---|---|
| CA-001 | | |

<!-- Preenchido durante a implementação. -->

## 20. Histórico de alterações

| Data | Versão | Alteração | Autor |
|---|---|---|---|
| DD/MM/AAAA | 0.1 | Criação | |
