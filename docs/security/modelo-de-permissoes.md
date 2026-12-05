# Modelo de permissões

**Status:** Proposta, aguardando validação · **Última atualização:** 05/12/2026

Quais perfis existem e o que cada um pode fazer. **Nenhuma permissão aqui é definitiva**: a matriz reúne o que o escopo do MVP e a SPEC-001 já preveem e marca como pendente o que ainda não foi definido. As regras gerais (verificação no back-end, auditoria) estão em [seguranca-e-lgpd.md](seguranca-e-lgpd.md#autorização-e-controle-de-acesso).

---

## Perfis

Há duas listas de perfis em discussão:

| Escopo aprovado do MVP (05/12/2026) | Lista do pedido de reestruturação da documentação |
|---|---|
| Dono | Administrador |
| — | Gestor |
| Recepção | Recepcionista |
| Dentista | Dentista |
| Financeiro | — |
| — | Outros profissionais |

Este documento usa a lista do **escopo aprovado** até a decisão. Questões a responder:

- [ ] "Administrador" e "Dono" são o mesmo perfil?
- [ ] Existe um perfil "Gestor" diferente do dono? O que ele faz?
- [ ] "Financeiro" é um perfil próprio ou uma permissão do gestor?
- [ ] Quem são os "outros profissionais" (auxiliar, técnico, outros) e o que acessam?
- [ ] Um usuário pode ter mais de um perfil?

## Princípios

- Menor privilégio: cada perfil tem só o que precisa para o seu trabalho.
- Dados clínicos só para quem atende o paciente e para quem a clínica autorizar.
- Toda permissão é verificada no back-end e coberta por teste.
- Mudanças de perfil e de permissão geram registro de auditoria.

## Matriz proposta

Legenda: **Sim** = permitido · **Não** = não permitido · **Pendente** = ainda não definido · **Própria** = só nos próprios registros.

### Agenda (SPEC-001, rascunho)

| Ação | Dono | Recepção | Dentista | Financeiro |
|---|---|---|---|---|
| Ver a agenda de todos os dentistas | Sim | Sim | Sim (dúvida D3) | Sim |
| Marcar, remarcar e cancelar consultas | Sim | Sim | Não (dúvida D3) | Não |
| Mudar estados (confirmado, chegou, faltou, cancelado) | Sim | Sim | Pendente | Não |
| Mudar para "Em atendimento" e "Atendido" | Sim | Sim | Própria | Não |
| Encaixe | Sim | Sim | Não | Não |
| Criar e alterar bloqueios | Sim | Sim | Não | Não |
| Lista de espera | Sim | Sim | Não | Não |
| Indicar retorno | Sim | Sim | Sim | Não |
| Corrigir estado final depois do "Desfazer" | Pendente (dúvida D4) | Pendente (dúvida D4) | Não | Não |

### Demais módulos (sem spec)

Baseado na tabela de telas do MVP ([visao.md](../visao.md#telas-principais)). Tudo pendente de especificação.

| Área | Dono | Recepção | Dentista | Financeiro |
|---|---|---|---|---|
| Início do dia | Sim | Sim | Pendente | Pendente |
| Cadastro e busca de pacientes | Pendente | Sim | Pendente | Pendente |
| Ficha do paciente (dados e linha do tempo) | Sim | Sim | Sim | Sim |
| Anamnese, odontograma e evolução clínica | Pendente | Pendente | Sim | Pendente |
| Plano de tratamento e orçamento | Pendente | Sim | Sim | Pendente |
| Financeiro (receber, pagar, caixa) | Sim | Pendente | Pendente | Sim |
| Relatórios | Pendente | Pendente | Pendente | Pendente |
| Cadastros (dentistas, cadeiras, horários, procedimentos, preços) | Sim | Não | Não | Não |
| Configurações (usuários, perfis, dados da clínica) | Sim | Não | Não | Não |

## Como esta matriz se torna definitiva

1. O responsável pelo produto responde as questões da seção [Perfis](#perfis).
2. A spec de Acesso define perfis, login e auditoria e aprova a matriz.
3. Cada spec de módulo traz, na seção "Segurança e permissões", as permissões das suas ações; esta matriz é atualizada no mesmo pull request.
