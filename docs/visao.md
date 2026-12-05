# Visão do produto

**Status:** Em revisão · **Última atualização:** 05/12/2026 · **Origem:** documento do MVP (decisões de 05/12/2026) e constituição do projeto (PR #1)

---

## O que é o Dental Hub

O Dental Hub é uma plataforma web de gestão para clínicas odontológicas. Começa como um sistema de **controle interno** de uma clínica piloto, priorizando **agenda e pacientes**, e evolui para prontuário, orçamento e financeiro.

O nome "Dental Hub" é o nome de trabalho do projeto; o nome comercial ainda está em aberto (ver [Pendências](#pendências)).

## Problema

A clínica piloto marca consultas pelo WhatsApp e anota os pacientes num caderno. Com isso:

- a recepção não vê num relance quem vem hoje, em que estado está cada consulta e onde há horário livre;
- conflitos de horário e remarcações dependem da memória de quem atende;
- não há histórico de quem marcou, mudou ou cancelou uma consulta;
- os dados dos pacientes ficam espalhados, sem controle de acesso.

Se o sistema der mais trabalho do que o caderno, a equipe volta para o caderno. Esse é o maior risco do produto.

## Público-alvo

| Quem | Papel no produto |
|---|---|
| Clínica piloto | Uma clínica odontológica, só com atendimento particular. É o único cliente do MVP |
| Recepção | Usuária principal: marca, remarca, acompanha a agenda e cadastra pacientes |
| Dentistas | Consultam a agenda, registram atendimento, prontuário e plano de tratamento |
| Dono da clínica | Configura a clínica, acompanha agenda, orçamentos e financeiro |
| Financeiro | Registra recebimentos e acompanha o caixa |

Os perfis de acesso definitivos ainda estão em validação (ver [modelo de permissões](security/modelo-de-permissoes.md)).

## Objetivos do produto

1. Substituir o caderno e o WhatsApp como agenda da clínica piloto.
2. Concentrar os dados de cada paciente num só lugar, com histórico e controle de acesso.
3. Ser tão fácil de usar que uma recepcionista nova marque uma consulta sozinha no primeiro dia, sem treino.
4. Cumprir a LGPD e as regras de guarda de prontuário desde o início.
5. Ter uma base técnica que permita, no futuro, atender outras clínicas sem reescrever o sistema.

## Proposta de valor

Um sistema de gestão **bonito, rápido e muito fácil de usar**, feito para a rotina real da recepção e do consultório: a recepção age num relance, o dentista registra depressa entre um paciente e outro, e tudo fica registrado com quem fez e quando.

## Princípios do produto

Estas regras valem para todas as funcionalidades. Os detalhes de cada uma estão nos documentos indicados.

| Princípio | O que significa | Detalhes |
|---|---|---|
| A pessoa decide | O sistema nunca cancela, remarca, cobra ou envia mensagens sozinho. Ele sugere; a pessoa decide, e fica registrado quem decidiu | [seguranca-e-lgpd.md](security/seguranca-e-lgpd.md#auditoria-e-histórico) |
| Histórico preservado | O prontuário nunca apaga nem altera um registro; correções são novos registros. Mudanças de estado relevantes guardam quem fez e quando | [seguranca-e-lgpd.md](security/seguranca-e-lgpd.md#auditoria-e-histórico) |
| Fácil antes de tudo | Uma recepcionista nova marca uma consulta sozinha no primeiro dia | [design-system.md](standards/design-system.md) |
| Spec antes do código | Nada é implementado sem especificação aprovada | [specifications/README.md](specifications/README.md) |
| Privacidade desde o início | Dados de saúde são sensíveis; acesso por perfil, auditoria, dados no Brasil | [seguranca-e-lgpd.md](security/seguranca-e-lgpd.md) |
| Escopo controlado | Só entra no MVP o que está na tabela de escopo abaixo; ideias novas vão para "Depois do MVP" no [Roadmap](Roadmap.md) | Esta página |

## Escopo do MVP

Agenda e pacientes são o coração do MVP e entram completos. Os outros módulos entram no essencial para o controle interno da clínica.

| Módulo | Entra no MVP | Fica para depois |
|---|---|---|
| Agenda | Visão dia, semana e mês por dentista e por cadeira; arrastar para remarcar; encaixe; bloqueios, férias e feriados; estados (marcado, confirmado, chegou, em atendimento, atendido, faltou, cancelado, remarcado) mudados pela recepção; lista de espera; retornos a agendar; busca do próximo horário livre; botão que abre a conversa do paciente no WhatsApp com a mensagem pronta, com envio feito pela recepção (pendente de confirmação, ver [integrações](architecture/integracoes.md)) | Agendamento online pelo paciente; confirmação e lembretes por WhatsApp |
| Pacientes | Cadastro com CPF, contatos e responsável (para menores); anamnese em formulário fixo; anexos (radiografias, fotos, PDFs); linha do tempo com consultas, tratamentos e pagamentos; etiquetas e observações; busca por nome, CPF ou telefone | Anamnese configurável; assinatura do paciente no tablet |
| Prontuário e odontograma | Odontograma permanente e decíduo, por dente e face (V, L/P, M, D, O/I); estado inicial e procedimentos planejados e realizados; evolução clínica datada, que só acrescenta; receituário e atestado em PDF | Periodontograma; assinatura digital ICP-Brasil (NGS2); odontograma 3D |
| Plano de tratamento e orçamento | Procedimentos do odontograma viram orçamento com a tabela de preços da clínica; desconto; parcelamento; aprovação parcial | Várias propostas lado a lado; aceite pelo paciente por link |
| Financeiro | Contas a receber vindas do orçamento; recebimentos (Pix, cartão, dinheiro); caixa do dia; contas a pagar simples; relatório por período e por dentista | Conciliação bancária; repasse e comissão; emissão de NFS-e; cobrança automática |
| Relatórios | Agendamentos, faltas e cancelamentos por período e por dentista; pacientes novos; orçamentos aprovados e pendentes; retornos em atraso | Painéis personalizados; exportação para contabilidade |
| Acesso | Perfis por função; registro de quem viu e mudou o quê | Várias unidades da mesma clínica; SSO |

### Telas principais

| Tela | Quem usa | O que resolve |
|---|---|---|
| Início do dia | Recepção, dono | Quem vem hoje e em que estado, quem chegou, retornos a ligar, orçamentos pendentes, caixa do dia |
| Agenda | Recepção, dentista | Colunas por dentista ou cadeira, arrastar para remarcar, estados com cor e nome, nova consulta em até 3 cliques |
| Pacientes | Recepção | Lista com busca instantânea, filtros e etiquetas |
| Ficha do paciente | Todos | Dados, anamnese, anexos e linha do tempo |
| Odontograma | Dentista | Clicar no dente e na face, escolher o procedimento, marcar planejado ou realizado |
| Evolução clínica | Dentista | Texto datado com modelos rápidos, receita e atestado em PDF |
| Plano e orçamento | Dentista, recepção | Orçamento a partir do odontograma, parcelas, aprovação e impressão |
| Financeiro | Financeiro, dono | A receber, recebido, a pagar, caixa e relatórios |
| Cadastros | Dono | Dentistas, cadeiras, horários, procedimentos e preços |
| Configurações da clínica | Dono | Usuários e perfis, dados da clínica e logotipo |

## Fora do MVP

Não entram no MVP, mesmo que pareçam simples: convênios e faturamento TISS; automações e mensagens automáticas por WhatsApp, SMS ou e-mail; aplicativo do paciente; agendamento online; nota fiscal; estoque; laboratório de prótese; comissão de dentistas; uso por outras clínicas (planos, cobrança, cadastro de clínicas).

As automações de WhatsApp são a primeira fase prevista depois do MVP (ver [Roadmap](Roadmap.md)).

## Diferenciais

- **Facilidade de uso como requisito**, medida no piloto (ex.: marcar uma consulta em até 3 cliques e menos de 30 segundos).
- **Estados explícitos**, com cor, nome e ícone, e histórico de cada mudança.
- **O sistema não age sozinho**: nada é cancelado, remarcado ou cobrado sem uma pessoa decidir.
- **Prontuário que só acrescenta**, coerente com a Resolução CFO 91/2009.
- **Pronto para crescer**: cada tabela já leva o identificador da clínica ([ADR-006](ADR.md#adr-006--identificador-da-clínica-em-todos-os-dados)).

## Contexto: o que a operação de referência ensinou

O doc do MVP usou a experiência de operação da Climeq (clínica médica multidisciplinar, não odontológica) como referência. O código dela é referência, não base: é um painel preso a outro sistema, e o Dental Hub tem agenda e prontuário próprios.

| Aprendizado | O que muda no Dental Hub |
|---|---|
| A recepção usa o sistema em momentos curtos e precisa perceber o estado em segundos | Tela Início do dia com o essencial e uma ação por clique |
| O estado do agendamento "vivia nas cores" | Estados explícitos com cor e nome, e histórico de cada mudança |
| Licenças, férias, feriados e dias especiais mudam a agenda | Bloqueios por dentista, cadeira e clínica, com motivo e período |
| Cada profissional tem a sua duração de consulta e faz encaixes | Duração padrão por dentista e por procedimento; encaixe identificado |
| O mesmo celular serve a vários pacientes da família; números antigos sem o 9 | Responsável e contatos separados do paciente; validação de telefone |
| Regra de ouro: o sistema nunca cancela nem remarca sozinho | Princípio "A pessoa decide" |
| WhatsApp oficial com modelos aprovados reduziu faltas | Fica para a fase seguinte, com o cadastro já preparado (celular, consentimento de contato) |

## Pendências

- [ ] Nome comercial do produto.
- [ ] Identidade visual: cores e logotipo (ver [design-system.md](standards/design-system.md#pendências)).
- [ ] Perfis de acesso definitivos (ver [modelo-de-permissoes.md](security/modelo-de-permissoes.md)).
- [ ] Confirmar o botão "Abrir no WhatsApp" no MVP (ver [integracoes.md](architecture/integracoes.md)).
